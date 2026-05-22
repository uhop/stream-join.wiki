# `concat(streams[, options])`

N→1 sequential concatenation. Drains stream 0 fully, then stream 1, …, then stream N-1. Pullers are created **lazily** — only the currently-consumed stream has its puller attached — so streams that haven't started yet don't pre-buffer data.

## Signature

```ts
declare function concat<const S extends readonly Readable[] = readonly Readable[]>(
  streams: S,
  options?: concat.ConcatOptions
): TypedReadable<concat.ConcatItemType<S>>;
```

## Parameters

### `streams`

Non-empty array of object-mode `Readable` streams. Throws `TypeError` on empty.

### `options`

Optional. Passed through to the underlying `Readable` (see [Node's `ReadableOptions`](https://nodejs.org/api/stream.html#new-streamreadableoptions)); `objectMode` is always `true`.

## Return value

An object-mode `Readable` that emits every value from stream 0 first, then every value from stream 1, …, then every value from stream N-1, in input order. Output element type is the union of the input streams' value types.

The output ends when every input stream has ended. If any input stream errors, the output emits `'error'` with the original error and is destroyed; later streams that haven't been started yet are never read.

## Lazy puller behavior

Unlike `zip`, `select`, and `race` (which create pullers for all N streams upfront), `concat` creates one puller at a time:

```js
async function* generator() {
  for (let i = 0; i < n; ++i) {
    const puller = makeStreamPuller(streams[i]);
    try {
      while (true) {
        const r = await puller.next();
        if (r.done) break;
        yield r.value;
      }
    } finally {
      puller.close();
    }
  }
}
```

This matters when later streams are expensive to keep alive — e.g., streams attached to file handles, network sockets, or external processes. With lazy attachment, those resources aren't engaged until concat is ready to consume them.

If you want every input stream's puller attached upfront (e.g., to ensure all sources are "live" before you start draining), use `zip` with a `joinItems` that handles the per-round output, or a one-shot `select` pattern.

## Examples

### Joining file chunks in order

```js
import concat from 'stream-join/concat.js';
import fs from 'node:fs';

concat([
  fs.createReadStream('part-001.bin'),
  fs.createReadStream('part-002.bin'),
  fs.createReadStream('part-003.bin')
]).pipe(fs.createWriteStream('combined.bin'));
```

(For non-objectMode byte streams, `concat` still works — it just emits buffers.)

### Heterogeneous value types

```js
concat([Readable.from([1, 2]), Readable.from(['a', 'b'])]).on('data', x => console.log(x));
// 1, 2, 'a', 'b'
```

### Empty streams in the middle are skipped

```js
concat([Readable.from([1, 2]), Readable.from([]), Readable.from([3, 4])]).on('data', x =>
  console.log(x)
);
// 1, 2, 3, 4
```

## Comparison with related operations

| Operation                                                  | Order                                  | Behavior                                                                    |
| ---------------------------------------------------------- | -------------------------------------- | --------------------------------------------------------------------------- |
| `concat([s1, s2, s3])`                                     | s1 fully, then s2 fully, then s3 fully | Sequential drain                                                            |
| `zip([s1, s2, s3])`                                        | Per-round combined                     | All advance together; round-by-round                                        |
| `race([s1, s2, s3])`                                       | Event-loop dependent                   | Emit-as-ready, all advance in parallel                                      |
| `select([s1, s2, s3])` with `pickFirst` and default insert | Almost concat-like                     | Exhausts streams in order they appear at index 0; not the same as `concat`! |

If you want "stream 0, then stream 1, …" sequential output, `concat` is the right primitive — it does exactly that with no surprises.

## Error handling

If any input stream emits `'error'` while concat is consuming it, the error propagates to the output's `'error'` event with the original value preserved (no `AbortError` wrap). Concat ends; streams beyond the failing one are never started.

If you want to skip failing streams instead of aborting, wrap each input stream with a per-stream `'error'` handler before passing to `concat`.

## Composition with `stream-chain`

```js
import chain from 'stream-chain';
import concat from 'stream-join/concat.js';

chain([concat([batch1, batch2, batch3]), record => normalize(record), writeStream]);
```
