# `join(streams[, options])`

The only public function. Joins an array of object-mode `Readable` streams into a single object-mode `Readable`.

## Signature

```ts
declare function join<T = readonly (unknown | null)[]>(
  streams: readonly Readable[],
  options?: join.JoinOptions<T>
): TypedReadable<T>;
```

## Parameters

### `streams`

A non-empty array of object-mode `Readable` streams. The function throws `TypeError` if the array is empty or missing.

The positional order of `streams` is preserved in every `items` array passed to `joinItems` and in the default output.

### `options`

Optional object. Passed through to the underlying `Readable` (see [Node's `ReadableOptions`](https://nodejs.org/api/stream.html#new-streamreadableoptions)) plus the custom properties below. `objectMode` is always `true` regardless of what the caller passes.

#### `joinItems(sink, items)`

Optional callback. Called once per round with:

- `sink` &mdash; `{push(value)}`. Call `sink.push(value)` zero or more times to emit per-round output values.
- `items` &mdash; array of values, one per stream in positional order. `null` indicates the corresponding stream has ended.

Default: `(sink, items) => sink.push(items)` (emits the per-round items array as a single output value).

#### `skipEvents`

Accepted for backwards compatibility with 1.x. **No-op in 2.x** &mdash; errors are always propagated via the async-iterator path. The option remains in the type signature so callers that pass `{skipEvents: true}` for legacy reasons do not get a TypeScript error.

## Return value

An object-mode `Readable` stream that emits the combined values. The output ends when every input stream has ended. If any input stream errors, the output emits `'error'` with the original error and is destroyed.

## Round semantics

A "round" is one iteration of the internal loop:

1. For each non-ended stream, `it.next()` is awaited concurrently via `Promise.all`.
2. Per-stream results are inspected positionally; ended streams are marked and contribute `null` to the round's `items`.
3. If every stream has ended this round, the output is closed.
4. Otherwise, `joinItems(sink, items)` is invoked; each pushed value is emitted on the output.

Backpressure flows through `stream-chain`'s `readableFrom`: rounds are pulled only when the output's downstream consumer asks for more data.

## Error handling

If any input stream emits `'error'`, that error is propagated to the output's `'error'` event with the original value preserved. Node's async-iterator on a Readable normally rejects pending `.next()` calls with `AbortError` after destruction; `join()` attaches a side-listener on each input stream before creating iterators to capture the original error value, then re-throws it from the generator. The handlers are removed via the generator's `finally` block, and any non-drained iterators are closed via `iter.return()` so the underlying streams release their internal listeners.

If multiple streams error in the same round, only the first-in-position error reaches the output. (The lookup is positional: `errors.find(e => e)`.) Errors from later positions are observable via direct `'error'` listeners on the input streams themselves.

## Examples

### Default join (zip)

```js
import join from 'stream-join';
import {Readable} from 'node:stream';

join([Readable.from([1, 2, 3]), Readable.from(['a', 'b', 'c'])]).on('data', x => console.log(x));
// [1, 'a'], [2, 'b'], [3, 'c']
```

### Mismatched lengths

```js
join([Readable.from([1, 2, 3, 4]), Readable.from(['a', 'b'])]).on('data', x => console.log(x));
// [1, 'a'], [2, 'b'], [3, null], [4, null]
```

### Custom `joinItems`

```js
join([Readable.from(['a', 'b', 'c']), Readable.from(['x', 'y', 'z'])], {
  joinItems(sink, items) {
    sink.push(items.join('-'));
  }
}).on('data', x => console.log(x));
// 'a-x', 'b-y', 'c-z'
```

### Filtering and emitting many per round

```js
join([Readable.from([1, 2, 3]), Readable.from([10, 20, 30])], {
  joinItems(sink, items) {
    if (items[0] % 2 === 0) {
      sink.push(items[0] + items[1]);
      sink.push(items[0] * items[1]);
    }
  }
}).on('data', x => console.log(x));
// 22, 40
```

### Composition with `stream-chain`

`join()` returns a plain `Readable`, so it slots naturally as the first item in a [`stream-chain`](https://www.npmjs.com/package/stream-chain) pipeline:

```js
import chain from 'stream-chain';
import join from 'stream-join';
import {Readable} from 'node:stream';

const pipeline = chain([
  join([Readable.from([1, 2, 3]), Readable.from([10, 20, 30])]),
  ([a, b]) => a + b,
  x => x * 2
]);

pipeline.on('data', x => console.log(x));
// 22, 44, 66
```
