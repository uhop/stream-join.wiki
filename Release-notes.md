# Release notes

## 2.0.0 &mdash; modernization

Major rewrite onto `stream-chain` and adoption of fleet conventions.

### Behavior

- Implementation now uses an async generator driven by `stream-chain/utils/readableFrom`. The hand-rolled `Readable` + per-stream `pause`/`resume` mechanics of 1.x are gone.
- Per-round semantics are preserved: `join([s1, s2, ...])` pulls one value per non-ended stream each round; ended streams contribute `null`. The output `Readable` ends when every input stream has ended.
- The default `joinItems(sink, items)` is unchanged: emits the per-round `items` array as a single output value.
- Errors from any input stream are propagated to the output's `'error'` event with the original error preserved. Node's async-iterator-on-Readable normally rejects pending `.next()` calls with `AbortError` after destruction; `join()` captures the original via a side-listener attached before the iterators are created and re-throws it.

### Breaking changes

- **`stream-chain` is now a runtime dependency.** It was zero-dep in 1.x.
- **Node 22+ required.** 1.x supported Node 10/12/14 via the old CI matrix.
- **`skipEvents` is a no-op.** The 1.x option suppressed an explicit error-forwarding listener; in 2.x the async-iterator path always surfaces input errors, so suppressing them would also swallow legitimate iterator failures. The option is accepted (no `TypeError` for callers passing it) but does nothing.
- **No public CommonJS internal entrypoints.** Source moved into `src/`; the only public path remains `require('stream-join')` / `import join from 'stream-join'`.

### Fleet-standard adoption

- `src/` layout with `.js` source and hand-written `.d.ts` sidecar (typed via `TypedReadable<T>` from `stream-chain`).
- Added: `AGENTS.md`, `CLAUDE.md`, `.github/COPILOT-INSTRUCTIONS.md`, byte-identical `.windsurfrules` / `.cursorrules` / `.clinerules`, `llms.txt`, `llms-full.txt`, `ARCHITECTURE.md`, `LICENSE`.
- Paired `.claude/commands/` + `.windsurf/workflows/` for `ai-docs-update` and `release-check`.
- Tests migrated from `heya-unit` to `tape-six` (`.mjs` + `.cjs` + `.mts` typings tests).
- CI: Node 22, 24, 26 on `ubuntu-latest`, `windows-latest`, `macos-latest`; `actions/checkout@v6` + `actions/setup-node@v6`; runs `ts-check` + `js-check` in addition to tests.
- Added `.github/dependabot.yml` (npm + github-actions, weekly, grouped, npm `versioning-strategy: increase-if-necessary`).
- Added `.github/FUNDING.yml`.
- Wiki content refreshed (this page) and the wiki repository is mounted as a submodule in the package repo.

## 1.0.1 &mdash; technical release

No functional changes; updated metadata. Safe to skip.

## 1.0.0 &mdash; initial release

The first public release of `stream-join`. Hand-rolled object-mode `Readable` that joined values from multiple input Readables with manual pause/resume backpressure. Original use case: side-channel joining for `stream-json`.
