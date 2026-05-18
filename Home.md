<!-- markdownlint-disable first-line-heading -->

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-join.svg
[npm-url]: https://npmjs.org/package/stream-join
[node-ci-img]: https://github.com/uhop/stream-join/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-join/actions/workflows/tests.yml

# About

`stream-join` joins values from multiple object-mode [Readable](https://nodejs.org/api/stream.html#stream_readable_streams) streams into a single object-mode `Readable`, while properly handling [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams). Per round, one value is pulled from each non-ended input stream; ended streams contribute `null`. An optional `joinItems` callback combines per-round values into zero or more output values.

`stream-join` is a lightweight micro-package built on [`stream-chain`](https://www.npmjs.com/package/stream-chain) — its sole runtime dependency. It is a sibling to [`stream-fork`](https://www.npmjs.com/package/stream-fork) and [`stream-json`](https://www.npmjs.com/package/stream-json) in the same family. Distributed under the New BSD license.

# Documentation

- [join()](./join) &mdash; the only public function, full API reference.
- [Release notes](./Release-notes) &mdash; detailed change history.

# Installation

```bash
npm i stream-join
```

# Quick example

```js
import join from 'stream-join';
import {Readable} from 'node:stream';

const result = join([Readable.from([1, 2, 3]), Readable.from(['a', 'b', 'c'])]);
result.on('data', x => console.log(x));
// [1, 'a'], [2, 'b'], [3, 'c']
```

# Engines

- Node.js 22+ (matches the `stream-chain` matrix).
- Bun and Deno are tested via the `tape-six` test suite (`npm run test:bun`, `npm run test:deno`).
