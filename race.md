# `race(streams[, options])`

N→1 emit-as-ready. All N input streams have a pull in flight at any moment; `Promise.race` selects whichever resolves first. Emit that value, restart the pull on that stream, loop. No buffering across rounds. Natural fit for merging live event streams where the output shouldn't be bounded by the slowest source.

Different from [`zip`](./zip) (waits for all N per round) and [`select`](./select) (waits for an initial fill, then picks from a buffer): `race` emits as soon as ANY stream has data.

## Signature

```ts
declare function race<const S extends readonly Readable[] = readonly Readable[]>(
  streams: S,
  options?: race.RaceOptions
): TypedReadable<race.RaceItemType<S>>;
```

## Parameters

### `streams`

Non-empty array of object-mode `Readable` streams. Throws `TypeError` on empty.

### `options`

Optional. Passed through to the underlying `Readable` (see [Node's `ReadableOptions`](https://nodejs.org/api/stream.html#new-streamreadableoptions)); `objectMode` is always `true`.

## Return value

An object-mode `Readable` that emits values from the input streams in the order they resolve. Output element type is the union of the input streams' value types.

The output ends when every input stream has ended. If any input stream errors, the output emits `'error'` with the original error and is destroyed.

## Order semantics

**Output order is non-deterministic.** It depends on how the input streams' `'data'` events interleave in the event loop. For inputs that emit at predictable cadences (e.g., one per setTimeout), faster streams' values appear first; for inputs that all emit synchronously (e.g., `Readable.from([...])`), the order reflects the order Node's stream machinery schedules them, which is generally stream-creation order but is not contractually guaranteed.

If you need a specific order, you want [`select`](./select) (with a comparator-based `pick`), not `race`.

## Examples

### Merging live event streams

```js
import race from 'stream-join/race.js';

race([logStreamA, logStreamB, logStreamC]).on('data', event => process(event));
// Whichever stream produces an event first gets that event emitted first.
// A slow logStreamA doesn't block fast logStreamB.
```

### All values appear (eventually)

```js
import race from 'stream-join/race.js';
import {Readable} from 'node:stream';

const a = Readable.from(['a1', 'a2', 'a3']);
const b = Readable.from(['b1', 'b2']);

const out = [];
race([a, b])
  .on('data', x => out.push(x))
  .on('end', () => {
    // out contains all 5 values; order is event-loop-dependent
    console.log(out);
  });
```

### Heterogeneous value types

```js
race([numericStream, stringStream, objectStream]).on('data', value => {
  // value: number | string | { ... }
});
```

## Comparison with `select` (windowSize=1, pickMin)

| Concern                 | `race`                           | `select` (windowSize=1, pickMin)      |
| ----------------------- | -------------------------------- | ------------------------------------- |
| First emit              | As soon as ANY stream has data   | After ALL N streams have their first  |
| Bounded by slow stream? | No                               | Yes (initial fill awaits Promise.all) |
| Output order            | Whatever the event loop produces | User's comparator decides             |
| Cross-round buffering   | None                             | None at windowSize=1                  |

If you need "use whatever's freshest," `race` is the right tool. If you need "use the next in some defined order," `select` is.

## Error handling

If any input stream emits `'error'` while race is consuming it, the error propagates to the output's `'error'` event with the original value preserved (no `AbortError` wrap). The race ends, remaining pullers are closed.

## Composition with `stream-chain`

```js
import chain from 'stream-chain';
import race from 'stream-join/race.js';

chain([race([liveStreamA, liveStreamB, liveStreamC]), event => normalize(event), writeStream]);
```
