# @xeplr/ui-actions — map

Two React components over an `@xeplr/actions` registry: `ActionExplorer` (cards with
input/output schema tables) and `ActionRunner` (pick an action, fill a `DynamicForm`, run,
see the result). It does NOT call any API itself: the host passes `actions` and `onRun`.
It is not split into model/controller/design and has no design-validation layer.

## Where things are
- `src/index.js` — exports `ActionExplorer`, `ActionRunner`, `useActionExplorer`. CSS is opt-in (`src/styles.css`).
- `src/ActionExplorer.jsx` — `ActionExplorer({ actions, onSelect, selected, urlKey })`; inner `ActionCard`, `SchemaTable` (sorts by `order`, missing = 999).
- `src/useActionExplorer.js` — controller: which cards are open, via `useUrlState` from `@xeplr/ui-utils/src/url/useUrlState.js`. Returns `{ open, isOpen, toggle }`.
- `src/explorerUrlState.js` — pure (no React): `explorerUrlKey()`, `encodeOpen()`, `decodeOpen()`, `toggleOpen()`.
- `src/ActionRunner.jsx` — `ActionRunner({ actions, onRun, initialAction })`; local `useState` for name/input/busy/result; `ResultPanel`, `safeJson()`.
- `src/styles.css` — `xeplr-ax-*` classes. The runner's form uses `xeplr-shf-*` from `@xeplr/ui-schema-handler`.
- `demo/` — Vite app (not published), links sibling checkouts by `file:../../…`.

## Flow
- Explorer: click card header → `ActionCard` → `useActionExplorer.toggle(name)` → `toggleOpen()` → `encodeOpen()` → `useUrlState` setter (URL key `<urlKey>Open`, or memory when no `urlKey`) → also `onSelect(name)`.
- Runner: select action → effect resets `input`/`result` → `DynamicForm` edits `input` → Run → `await onRun(name, input)` → `ResultPanel` (thrown errors become `{ status: 'failed', error }`).

## To change X, edit Y
- URL format of open cards → `src/explorerUrlState.js` → `encodeOpen()` / `decodeOpen()`
- URL key name (`<urlKey>Open`) → `explorerUrlState.js` → `explorerUrlKey()`
- Columns of the schema table → `ActionExplorer.jsx` → `SchemaTable`
- What a card header/description shows → `ActionExplorer.jsx` → `ActionCard`
- Result display (success JSON, error name/message/`details` list) → `ActionRunner.jsx` → `ResultPanel`
- Run/Reset behaviour, busy state → `ActionRunner.jsx` → `run`
- Input widgets per field type → not here: `@xeplr/ui-schema-handler` `DynamicForm`
- Styling → `src/styles.css` (keep the `xeplr-ax-` prefix)

## Rules and traps
- Opening/closing a card pushes a history entry (Back closes it); two toggles in one event chain via `openRef` in `useActionExplorer`.
- Without `urlKey`, state is in memory under the key `'open'` (`inUrl: false`) so two explorers on one page don't collide.
- No Router above → `useUrlState` falls back to memory (`useInRouterContext()` in `@xeplr/ui-utils`), so the explorer works without react-router mounted.
- `ActionRunner` result contract: `{ status, output, error: { name, message, details? }, durationMs }`; only `status === 'success'` shows `output`.
- `@xeplr/actions` is a peer dependency but nothing in `src/` imports it.

## Test
- `npm test` (`node --test test/*.test.js`): no services needed; needs `npm install` (react, react-dom, react-router-dom from the lockfile).
- `test/explorerUrlState.test.js` — URL value round-trip and `useActionExplorer` read back from a real `MemoryRouter` via `react-dom/server`. The `.jsx` components have no tests.
