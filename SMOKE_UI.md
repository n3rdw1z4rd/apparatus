# SMOKE_UI.md: moving this repo from smoke-ui to `@n3rdw1z4rd/core`

`@n3rdw1z4rd/smoke-ui`, `@n3rdw1z4rd/smoke-ui-components` and `@n3rdw1z4rd/smoke-ui-node-graph` have
moved into `@n3rdw1z4rd/core`, and the old packages are being deprecated. This file says what this
repo needs to change. It was written from a read of the code; nothing here has been changed yet.
Delete this file in the PR that finishes the work.

Written 2026-12-13, against `main` at `55f55ce`.

## Before you start

- **Core needs a release with smoke-ui in it.** The merge is on core's branch
  [`claude/merge-smoke-ui`](https://github.com/n3rdw1z4rd/core/tree/claude/merge-smoke-ui), not yet
  released. Use the first core version after 0.26.2 that includes it; the owner publishes core and
  picks the version, so don't bump or publish anything yourself. To try it before then, build core
  from that branch (`npm ci && npm run build`) and `npm link` it, or install `file:` a packed copy
  (`npm pack`): core has no `prepare` script, so installing straight from GitHub gets no `dist/`.
- **Reference:** core's docs site, https://n3rdw1z4rd.github.io/core/ (in core's repo: `docs/`,
  run with `npm run docs`): the smoke-ui pages (`docs/smoke-ui/`), the graph editor
  (`docs/graph/editor.md`) and the API reference. Also `src/smoke-ui/components/CONSOLIDATION.md`
  (the plan for shared components, and which app copies they replace).
- **Don't change versions** in this repo's `package.json`; the owner handles versioning.

## 1. Switch packages

**Dependencies**
- `package.json`: remove `@n3rdw1z4rd/smoke-ui`, `@n3rdw1z4rd/smoke-ui-components` and `@n3rdw1z4rd/smoke-ui-node-graph`; raise `@n3rdw1z4rd/core` to the release with smoke-ui. CodeMirror (`codemirror`, `@codemirror/lang-javascript`, `@codemirror/theme-one-dark`, `@codemirror/view`) is already a direct dependency here, which core now needs as an optional peer: keep it.

**JSX:** in `tsconfig.json`, set `"jsxImportSource": "@n3rdw1z4rd/core"` (keep `"jsx": "react-jsx"`).

**Vite:** in `vite.config.ts`, import the plugin as
`import { smoke } from '@n3rdw1z4rd/core/smoke-ui/vite-plugin';` (still `plugins: [smoke()]`).

**Imports** (18 files; 35 `computed(` calls become `Signal.computed(`):

| File | Now | Becomes |
|---|---|---|
| `src/app/controls.ts` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/app/inspector.ts` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/app/store.ts` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/app/ui-state.ts` | `{ Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` |
| `src/app/world-signals.ts` | `{ Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` |
| `src/graph/engine.ts` | `{ wheelIntent }` from `@n3rdw1z4rd/smoke-ui-node-graph` | the same names from `@n3rdw1z4rd/core/smoke-ui/node-graph` |
| `src/graph/eval.worker.ts` | `{ serveGraphEvaluation }` from `@n3rdw1z4rd/smoke-ui-node-graph/worker` | the same from `@n3rdw1z4rd/core/smoke-ui/node-graph/worker` |
| `src/graph/main.tsx` | `{ configure, createGraphEditor, doc, openDocument, registry, selection, status }` from `@n3rdw1z4rd/smoke-ui-node-graph` | the same names from `@n3rdw1z4rd/core/smoke-ui/node-graph` |
| `src/graph/main.tsx` | `import '@n3rdw1z4rd/smoke-ui-node-graph/style.css'` | `import '@n3rdw1z4rd/core/css/node-graph.css'` |
| `src/graph/previews.ts` | `{ addPreviewer }` from `@n3rdw1z4rd/smoke-ui-node-graph` | the same names from `@n3rdw1z4rd/core/smoke-ui/node-graph` |
| `src/graph/viewport.ts` | `{ (side effect) }` from `@n3rdw1z4rd/smoke-ui-node-graph` | the same names from `@n3rdw1z4rd/core/smoke-ui/node-graph` |
| `src/input/stage-input.ts` | `{ wheelIntent }` from `@n3rdw1z4rd/smoke-ui-node-graph` | the same names from `@n3rdw1z4rd/core/smoke-ui/node-graph` |
| `src/main.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/main.tsx` | `{ setTheme }` from `@n3rdw1z4rd/smoke-ui-components` | the same names from `@n3rdw1z4rd/core/smoke-ui/components` |
| `src/ui/action-bar.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/controls-dom.tsx` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/controls-dom.tsx` | `{ Checkbox, Slider }` from `@n3rdw1z4rd/smoke-ui-components` | the same names from `@n3rdw1z4rd/core/smoke-ui/components` |
| `src/ui/dock.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/hierarchy.tsx` | `{ Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` |
| `src/ui/script-editor.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `vite.config.ts` | `smoke` from `@n3rdw1z4rd/smoke-ui/vite-plugin` | `smoke` from `@n3rdw1z4rd/core/smoke-ui/vite-plugin` |

**Vite `resolve.dedupe`** (`vite.config.ts:16`) lists `'@n3rdw1z4rd/smoke-ui'`; drop it (core is
already listed, and now carries smoke-ui and the node graph). Its comment mentions
smoke-ui-node-graph being linked; update it.

**Docs:**
- `ARCHITECTURE.md:33` explains that UI state uses smoke-ui's `Signal` because a core `Signal` isn't
  tracked inside `computed`. That's no longer true: there is one `Signal` (core's), and it is tracked.
  Rewrite that row: UI and editor state use core's `Signal`; `World` still reports changes through its
  own events, adapted into Signals for the panels (`world-signals.ts`). Lines 31 and 32 name smoke-ui;
  that's still the right name for the JSX runtime, now at `@n3rdw1z4rd/core/smoke-ui`.
- `README.md` (lines 131, 138, 150) links the smoke-ui and smoke-ui-node-graph repos; point them at core.

## 2. Behaviour to check

- **There is one `Signal` now.** smoke-ui's `Signal` and core's were two classes; core's `Signal` now does the dependency tracking that `Signal.computed` and JSX bindings use, so a core `Signal` can be bound in JSX and read inside a computed. Code that kept the two apart (or converted one into the other) can stop.
- **A computed value is read-only.** `Signal.computed` returns a `ComputedSignal`, whose `set()` throws (it used to accept the value until the next recalculation overwrote it). Checked for this repo: nothing calls `set()` on a computed value.
- **The default theme** is now applied when the first component renders, not on import (core's modules are marked side-effect free, so a bundler drops import-time code). It only fills in `--smoke-*` values the page hasn't set, so a `setTheme()` call before the first render is kept. If any stylesheet here reads `--smoke-*` variables *before* a component has rendered, call `ensureTheme()` (from `@n3rdw1z4rd/core/smoke-ui/components`) at startup.
- **`Slider`'s readout** was a fixed 36px span; the range now stretches to fill its row and the readout is at least 3.5em and muted. Props are unchanged (`format` is new and optional). Look at every panel with sliders.
- **CodeMirror** is now an optional peer dependency of core instead of a dependency of the node graph package: this repo already depends on all four packages, so nothing to add; without them the code panel (✎ on a node) shows an install message instead of the editor. Everything else in the editor works without it.
- `unmount(node)` still runs cleanups and detaches the whole subtree, as before.

## 3. Replace this repo's own copies with shared components

- **Available in core now**:
  - `NumberField` in `src/ui/controls-dom.tsx:45` → `NumberField` (the shared one was made from this
    one; it commits on Enter or blur, clamps, and works with `scrubNumbers`).
  - `SeedInput` in `src/ui/controls-dom.tsx:11` → `SeedField({ signal })` (takes a Signal instead of
    reading the store; adds a random-seed button).
  - `Stats` in `src/main.tsx:27` → `StatusBar({ inline: true })` with one child per value (it keeps
    the one-line `·`-separated look), or one `Stat` per value.
  - `visibleWhen(signal, display?)` for the inline `computed(() => ... ? '' : 'none')` display bindings.
  - `Btn` / `ActionBar` (`src/ui/action-bar.tsx:8`, `:20`) → `ActionBar` / `ActionButton`: `hidden`
    and `state` become Signals (`Signal.computed(building)`), and the play / stop pair of spans is one
    `icon={Signal.computed(() => building() ? 'play' : 'stop')}`. Keep this app's CSS for
    `[data-state]` colours and the `--inset-*` placement.
  - `Icon` (`src/ui/icons.tsx:22`) → `Icon`; `registerIcons({ vr, box, ball, hammer })` for the
    shapes that aren't built in.
  - `Hierarchy` (`src/ui/hierarchy.tsx:19`) → `Tree({ filter: true, onActivate })`, with the
    entities turned into `TreeNode`s (`info` for the flags); it rebuilds once a frame by itself.
  - `ExamplesMenu` (`src/graph/main.tsx:34`) → `Select({ placeholder: 'Examples', onPick })`.
  - `SheetGrip` (`src/ui/dock.tsx:15`) → `SheetGrip({ fraction: sheetFraction })`.
- `ScriptEditor` and `ScriptBanner` stay here.

## 4. Check

- `npm run build` (type-check included) passes, with no `@n3rdw1z4rd/smoke-ui` left:
  `grep -rn "smoke-ui" src` should only find `@n3rdw1z4rd/core/smoke-ui...` imports.
- Run the app and the graph editor (`src/graph/`): the inspector and controls, the hierarchy, the action bar, the Viewport node and previews, the code panel (CodeMirror), and the phone layout.
