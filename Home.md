<!-- markdownlint-disable first-line-heading -->

# stream-join

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-join.svg
[npm-url]: https://npmjs.org/package/stream-join
[node-ci-img]: https://github.com/uhop/stream-join/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-join/actions/workflows/tests.yml

# About

`stream-join` is a toolkit of N→1 stream combinators — combine values from multiple streams into one, with proper backpressure handling. Four primitives cover the four useful control-flow shapes; a small set of helpers compose them into common merge patterns. Two flavors share a single algorithm per component: Node Streams ([`Readable`](https://nodejs.org/api/stream.html#stream_readable_streams)) via `stream-join`, Web Streams ([`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)) via `stream-join/web`.

`stream-join` is a lightweight ESM micro-package built on [`stream-chain`](https://www.npmjs.com/package/stream-chain) and [`nano-binary-search`](https://www.npmjs.com/package/nano-binary-search) — its only runtime dependencies. It is a sibling to [`stream-fork`](https://www.npmjs.com/package/stream-fork) and [`stream-json`](https://www.npmjs.com/package/stream-json) in the same family. Distributed under the New BSD license.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-join)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-join&type=wikis).

# Documentation

## Main components

- [zip](./zip) &mdash; symmetric advance: one value per non-ended stream per round, combined via `joinItems`. The default export — `import zip from 'stream-join'` returns this.
- [select](./select) &mdash; asymmetric advance: user's `pick(items)` chooses one slot per round from a buffer of up to `windowSize × N` items.
- [race](./race) &mdash; emit-as-ready: whichever stream resolves first wins each round. No buffering across rounds.
- [concat](./concat) &mdash; sequential drain: stream 0, then 1, …, then N-1.

## Helpers

- [utils (pickFirst, pickMin, sortedInsert, mergeSorted)](./utils) &mdash; helpers under `stream-join/utils/` that compose with `select` to express k-way merge of sorted streams, priority-queue merge, drift-tolerant merge.

## Other

- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-join
```

# Quick example

```js
import zip from 'stream-join';
import {Readable} from 'node:stream';

zip([Readable.from([1, 2, 3]), Readable.from(['a', 'b', 'c'])]).on('data', x => console.log(x));
// [1, 'a'], [2, 'b'], [3, 'c']
```

# Engines

- Node.js 22+ (matches the `stream-chain` matrix).
- Bun and Deno are tested via the `tape-six` test suite (`npm run test:bun`, `npm run test:deno`).
