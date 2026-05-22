# Release notes

## 2.0.0 &mdash; multi-component, ESM, Node + Web

Major rewrite onto `stream-chain` ^4.0.2 with two flavors of every primitive.

### Behavior

- Four primitives: `zip` (symmetric N-round combine, default export), `select` (asymmetric buffered pick), `race` (emit-as-ready), `concat` (sequential drain). 1.x's single `join` function is the 2.x `zip`.
- Each primitive ships in two flavors that share a single algorithm: Node Streams (`stream-join`, returns `Readable`) and Web Streams (`stream-join/web`, returns `ReadableStream`). The per-runtime wrappers are thin adapters around a shared `src/generators/<comp>.js` factory.
- Helpers under `src/utils/` (`pickFirst`, `pickMin`, `sortedInsert`, `mergeSorted`) compose with `select` to express k-way merge of sorted streams, priority-queue merge, drift-tolerant merge. The pickers and `sortedInsert` are shared between the Node and Web trees; `mergeSorted` has a Node version and a Web mirror.
- Per-round semantics for `zip` are unchanged from 1.x: one value per non-ended stream per round; ended streams contribute `null`; the output ends when every input has ended. The default `joinItems(sink, items)` still emits the per-round items array as a single output value.
- Errors from any input stream are propagated to the output with the original error value preserved. On the Node side this is the `'error'` event; on the Web side it surfaces via the controller's `error()`. No `AbortError` wrapping.

### Breaking changes

- **ESM-only** (`"type": "module"`). 1.x was CommonJS.
- **Node 22+ required.** 1.x supported Node 10/12/14 via the old CI matrix.
- **`stream-chain` is a runtime dependency.** Was zero-dep in 1.x. Pinned to ^4.0.2; provides the runtime pullers (`streamPuller`, `webStreamPuller`) and `readableFrom`.
- **`nano-binary-search` is a runtime dependency** used by `sortedInsert`.
- **`skipEvents` is a no-op.** Accepted for backwards compatibility but does nothing — error propagation through the runtime pullers is always on.
- **Subpath imports take explicit `.js` extensions** (`stream-join/select.js`, not `stream-join/select`) — required by Node's strict ESM resolution.

### Adopted from the fleet conventions

- `src/` layout with hand-written `.d.ts` sidecars (typed via `TypedReadable<T>` from `stream-chain` on the Node side; `ReadableStream<T>` on the Web side).
- `src/generators/<comp>.js` — pure runtime-neutral generator factories, consumed by both runtime wrappers.
- `src/web/from-async-iterable.js` — internal portable shim for `ReadableStream.from` (covers Bun 1.3.14, which doesn't yet ship the static method).
- Added: `AGENTS.md`, `CLAUDE.md`, `.github/COPILOT-INSTRUCTIONS.md`, byte-identical `.windsurfrules` / `.cursorrules` / `.clinerules`, `llms.txt`, `llms-full.txt`, `ARCHITECTURE.md`, `LICENSE`.
- Paired `.claude/commands/` + `.windsurf/workflows/` for `ai-docs-update` and `release-check`.
- Tests migrated to `tape-six` (`.js` + `.ts` typings tests); Web Streams variant exercised end-to-end in `tests/test-web.js`.
- CI: Node 22, 24, 26 on `ubuntu-latest`, `windows-latest`, `macos-latest`; `actions/checkout@v6` + `actions/setup-node@v6`; runs `ts-check` + `js-check` in addition to tests.
- Added `.github/dependabot.yml` (npm + github-actions, weekly, grouped, npm `versioning-strategy: increase-if-necessary`).
- Added `.github/FUNDING.yml`.
- Wiki content refreshed and the wiki repository is mounted as a submodule in the package repo.

## 1.0.1 &mdash; technical release

No functional changes; updated metadata. Safe to skip.

## 1.0.0 &mdash; initial release

The first public release of `stream-join`. Hand-rolled object-mode `Readable` that joined values from multiple input Readables with manual pause/resume backpressure. Original use case: side-channel joining for `stream-json`.
