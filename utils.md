# Helpers (`stream-join/utils/`)

The helpers compose with [`select`](./select) to express common merge patterns. They live under `src/utils/` in the source layout and import as `stream-join/utils/<name>`.

All helpers operate on **item values** (not slot objects); the helper unwraps `slot.item` internally so the same comparator can be reused across helpers.

- [pickFirst](#pickfirst)
- [pickMin](#pickmin)
- [sortedInsert](#sortedinsert)
- [mergeSorted](#mergesorted)

## `pickFirst`

```js
const pickFirst = require('stream-join/utils/pick-first');
```

```js
const pickFirst = () => 0;
```

Constant-time picker. Pair with `sortedInsert` — when the buffer is maintained in sorted order, the slot to emit is always at index 0, so the picker is O(1) with zero comparisons.

### Example

See [`mergeSorted`](#mergesorted), which is `select + pickFirst + sortedInsert` glued together.

## `pickMin`

```js
const pickMin = require('stream-join/utils/pick-min');
```

```js
const pickMin = lessFn => items => {
  let min = 0;
  for (let i = 1; i < items.length; ++i) {
    if (lessFn(items[i].item, items[min].item)) min = i;
  }
  return min;
};
```

Linear-scan min picker. `lessFn(a, b)` returns `true` if `a` should come before `b`. The helper applies it to `slot.item` internally so the same comparator can drive `sortedInsert` if both are wired in.

O(items.length) per pick. Cache-friendly, branch-predictable, zero allocations. For typical numbers (N=2–20, windowSize=1–4), this is dozens of comparisons per emit — invisible compared to the I/O cost of an `await` on a Readable.

### Example

```js
import select from 'stream-join/select';
import pickMin from 'stream-join/utils/pick-min';

// Priority-queue merge: emit the smallest value available each round.
select([s1, s2, s3], {pick: pickMin((a, b) => a.priority < b.priority)});
```

## `sortedInsert`

```js
const sortedInsert = require('stream-join/utils/sorted-insert');
```

Returns an `insert` callback that maintains the slot buffer in sorted order. Uses [`nano-binary-search`](https://www.npmjs.com/package/nano-binary-search) to find the insertion point.

**Smart-replace optimization.** On post-pick refill, the helper detects when the new slot belongs at the same logical position as the just-removed one — in which case it does an in-place replace (one assignment) instead of two `splice` calls. This is the common case for sorted streams: a sorted stream's next item is usually "close to" the previous one in global key order, so the new slot's position often matches `lastPos`.

```js
import {Readable} from 'node:stream';
import select from 'stream-join/select';
import pickFirst from 'stream-join/utils/pick-first';
import sortedInsert from 'stream-join/utils/sorted-insert';

const less = (a, b) => a < b;

select([Readable.from([1, 4, 7]), Readable.from([2, 5, 8]), Readable.from([3, 6, 9])], {
  pick: pickFirst,
  insert: sortedInsert(less)
}).on('data', x => console.log(x));
// 1, 2, 3, 4, 5, 6, 7, 8, 9
```

### Note on `pickMin` + `sortedInsert`

**Don't pair them.** If the buffer is maintained in sorted order via `sortedInsert`, the smallest slot is always at index 0; `pickMin`'s linear scan rediscovers what sort already knows. Use [`pickFirst`](#pickfirst) instead — constant time, zero comparisons. The sortedInsert invariant carries correctness.

`pickMin` is the right partner when the buffer is **not** maintained sorted (e.g., with the default replace-in-place `insert`).

## `mergeSorted`

```js
const mergeSorted = require('stream-join/utils/merge-sorted');
```

Umbrella helper combining `select + pickFirst + sortedInsert(lessFn)`. The headline k-way-merge operation for sorted streams:

```js
const mergeSorted = (streams, lessFn, options) =>
  select(streams, {
    ...options,
    pick: pickFirst,
    insert: sortedInsert(lessFn)
  });
```

### Examples

#### K-way merge of sorted streams

```js
import mergeSorted from 'stream-join/utils/merge-sorted';
import {Readable} from 'node:stream';

mergeSorted(
  [Readable.from([1, 4, 7]), Readable.from([2, 5, 8]), Readable.from([3, 6, 9])],
  (a, b) => a < b
).on('data', x => console.log(x));
// 1, 2, 3, 4, 5, 6, 7, 8, 9
```

#### Mismatched stream lengths

```js
mergeSorted(
  [Readable.from([1, 10, 100]), Readable.from([2]), Readable.from([3, 30])],
  (a, b) => a < b
).on('data', x => console.log(x));
// 1, 2, 3, 10, 30, 100
```

#### Drift-tolerant merge

```js
// Stream 1's timestamps may be locally out of order by up to 3 positions;
// windowSize: 4 gives the picker enough lookahead to recover global order.
mergeSorted([s1, s2], (a, b) => a.timestamp < b.timestamp, {windowSize: 4});
```

## What's NOT in `stream-join/utils/`

The following sorted-stream operations are out of scope for `stream-join` — they require or preserve sortedness in ways that fit better in a dedicated package. They will live in `stream-sorting` (forthcoming):

- **`mergeJoin` / `joinBy`** — key-based SQL-style join of sorted streams. Pre-condition: inputs sorted by the join key.
- **`union`** — sorted merge with duplicate elimination across streams. Distinct from `mergeSorted` (which keeps duplicates).
- **`intersection`** — emit values present in all input streams.
- **`difference`** — emit values in stream 0 not present in stream 1..N-1.

`stream-join` itself stays scope-agnostic: it doesn't know what "sorted" means. The primitives and helpers here let `stream-sorting` build the above on top of `select` + `sortedInsert`.
