# `select(streams, options)`

Asymmetric N→1 selection. After a **parallel initial fill** of up to `windowSize` items per stream, the steady-state loop calls the user's `pick(items)` per round to choose ONE slot to emit. That slot's source stream is then refilled (via `insert`, default: replace in place) or removed (via `remove`, default: splice) if it has exhausted. Loops until every stream is exhausted or `pick` returns a stop signal.

Different from [`zip`](./zip): `zip` advances all N streams per round and combines the values; `select` advances ONE stream per round and emits one item. The typical use cases are k-way merge of sorted streams, priority-queue merge, and drift-tolerant merge.

## Signature

```ts
declare function select<const S extends readonly Readable[] = readonly Readable[]>(
  streams: S,
  options: select.SelectOptions<S>
): TypedReadable<select.SlotItemType<S>>;
```

## Slot shape

`pick`, `insert`, and `remove` all see a buffer of slot objects:

```ts
interface Slot<T> {
  item: T; // the value pulled from the source stream
  index: number; // position of the source stream in the streams array
}
```

`items` is **read-only by contract.** If a caller wants to transform values, they do it as a `chain()` step on the output — not by mutating slots inside callbacks.

## Parameters

### `streams`

Non-empty array of object-mode `Readable` streams. Throws `TypeError` on empty.

### `options.pick(items) => number` (required)

Returns the index in `items` of the slot to emit. The system then:

1. Emits `items[pos].item` downstream.
2. Pulls a new item from the source stream (`streams[items[pos].index]`).
3. If the stream is **not** exhausted: calls `insert(items, {item, index}, pos)`.
4. If the stream **is** exhausted: calls `remove(items, pos)`.
5. When `items.length === 0`, emits `end`.

**Stop signals.** If `pick` returns any of these, the merge ends immediately:

- `undefined`, `null`
- a number not in `[0, items.length)` — including negative, `NaN`, ±`Infinity`, non-integer

A single `Number.isInteger(pos) && pos >= 0 && pos < items.length` check at the call site covers all of these. The user gets early termination ("I've seen enough") for free, and accidental bad returns fail closed (end the stream) rather than crash.

### `options.insert(items, newSlot, lastPos?)` (optional)

Mutates `items` in place. Two contexts, two contracts:

- **Initial fill** (`lastPos === undefined`). The hook MAY grow `items` by 1 — typically a `push` (default) or a sorted splice (`sortedInsert`).
- **Post-pick refill** (`lastPos` defined). The hook MUST keep `items.length` unchanged. Default: replace at `lastPos`. `sortedInsert` splices out at `lastPos` and in at the new sorted position (net length: zero).

Default:

```js
const defaultInsert = (items, newSlot, lastPos) => {
  if (lastPos === undefined) items.push(newSlot);
  else items[lastPos] = newSlot;
};
```

### `options.remove(items, lastPos)` (optional)

Called when the source stream of `items[lastPos]` has just exhausted; the hook MUST decrease `items.length` by 1.

Default:

```js
const defaultRemove = (items, lastPos) => items.splice(lastPos, 1);
```

### `options.windowSize` (optional, default 1)

Per-stream buffer depth. Must be a positive integer. For most use cases the default (1) is right. Larger values tolerate local disorder in input streams — the picker sees up to `N × windowSize` candidates per round and can recover global ordering even when individual streams have local jitter.

## Return value

An object-mode `Readable` that emits one value per round (`items[pos].item` for the slot `pick` returned). Output element type is the union of the input streams' value types — `TypedReadable<T>` for homogeneous input, the union for heterogeneous, `unknown` for untyped `Readable[]`.

The output ends when every input stream has ended (`items.length` reaches 0) or `pick` returns a stop signal. If any input stream emits `'error'`, the output emits `'error'` with the original error value and is destroyed.

## Lifecycle

### Initial fill

Parallel across streams, sequential within each stream:

```js
await Promise.all(
  streams.map(async (s, streamIndex) => {
    for (let i = 0; i < windowSize; ++i) {
      const r = await pullers[streamIndex].next();
      if (r.done) {
        exhausted[streamIndex] = true;
        return;
      }
      insert(items, {item: r.value, index: streamIndex}, undefined);
    }
  })
);
```

Total wait is the slowest stream's `windowSize` pulls, not the sum across all streams.

### Steady state

```js
while (items.length > 0) {
  const pos = pick(items);
  if (!Number.isInteger(pos) || pos < 0 || pos >= items.length) return;
  const slot = items[pos];
  yield slot.item;
  if (exhausted[slot.index]) {
    remove(items, pos);
    continue;
  }
  const r = await pullers[slot.index].next();
  if (r.done) {
    exhausted[slot.index] = true;
    remove(items, pos);
  } else {
    insert(items, {item: r.value, index: slot.index}, pos);
  }
}
```

### Steady-state size

`items.length` starts at up to `N × windowSize` after initial fill. As streams exhaust, `remove` shrinks it. Memory usage in the late game is bounded by `liveStreams × windowSize`, not `N × windowSize`.

## Examples

### Priority-queue merge with default insert

```js
import select from 'stream-join/select.js';
import pickMin from 'stream-join/utils/pick-min.js';

// Emit smallest value first across all streams. Default insert replaces at lastPos,
// so the array doesn't stay sorted — pickMin's linear scan is what does the work.
select([s1, s2, s3], {pick: pickMin((a, b) => a < b)}).on('data', x => console.log(x));
```

### K-way merge of sorted streams (recommended pattern)

```js
import select from 'stream-join/select.js';
import pickFirst from 'stream-join/utils/pick-first.js';
import sortedInsert from 'stream-join/utils/sorted-insert.js';

const less = (a, b) => a < b;
select([sortedS1, sortedS2, sortedS3], {pick: pickFirst, insert: sortedInsert(less)});
```

Or use the one-line umbrella:

```js
import mergeSorted from 'stream-join/utils/merge-sorted.js';
mergeSorted([sortedS1, sortedS2, sortedS3], (a, b) => a < b);
```

### Drift-tolerant merge

```js
mergeSorted([s1, s2], (a, b) => a < b, {windowSize: 4});
// Tolerates up to ~4 items of local disorder per stream.
```

### Early termination

```js
let emitted = 0;
select([s1, s2], {
  pick: items => {
    if (++emitted > 100) return -1; // stop after 100 emissions
    return pickMin((a, b) => a < b)(items);
  }
});
```

### Custom remove hook (e.g., for external bookkeeping)

```js
const counts = {};
select([s1, s2, s3], {
  pick: pickMin((a, b) => a < b),
  remove(items, lastPos) {
    counts[items[lastPos].index] = (counts[items[lastPos].index] || 0) + 1;
    items.splice(lastPos, 1);
  }
});
```

## Composition with `stream-chain`

`select()` returns a plain `Readable`, so it slots naturally into a `stream-chain` pipeline:

```js
import chain from 'stream-chain';
import mergeSorted from 'stream-join/utils/merge-sorted.js';

chain([
  mergeSorted([sortedS1, sortedS2], (a, b) => a.timestamp < b.timestamp),
  event => enrich(event),
  writeStream
]);
```
