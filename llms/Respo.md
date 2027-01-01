# Respo Development Guide for LLM Agents

This guide summarizes the current Respo (`respo.calcit` 0.20.21+) architecture, typed APIs, and Calcit (`0.75.0`) CLI workflows for LLM agents. For the full upstream module guide, run:

```bash
calcit docs agents --contract
calcit docs remote-libs readme respo.calcit --file docs/Respo-Agent.md --full
```

---

## Project Structure

- **Source Snapshot**: `calcit.cirru` — serialized Cirru EDN AST; modify only through `calcit edit` / `calcit tree` / `calcit cursor`, never edit by hand.
- **Dependencies**: `deps.cirru` — managed via `caps --strict --ci` and verified with `caps verify --toolchain`.
- **Generated JavaScript**: `js-out/` — produced by `calcit js`; do not commit or edit.
- **Testing**: `calcit test` for definition-attached `:tests` (`--backend native|js|wasm|all`), plus JS host tests where DOM/browser behavior is involved.

### Core Namespaces

- `respo.core` — `defcomp`, `div`, `span`, `button`, `input`, `<>`, `list->`, `render-with!`, `memo-comp-by`, `memo-value-by`, `dispatch-fn`, `clear-cache!`, `defeffect`
- `respo.css` — `defstyle` static CSS class macro
- `respo.cursor` — `state-cursor`, `pick-state`, `update-state-tree`, `>>`
- `respo.resource` — immutable async resource actions and reducer
- `respo.comp.space` — spacing component `=<`
- `respo.comp.inspect` — state inspector component `comp-inspect`
- `respo.render.html` — SSR helpers `make-string`, `make-html`
- `respo.controller.client` — `activate-instance!`, `patch-instance!`, `send-to-component!`

---

## Essential Calcit CLI Commands (0.75.0)

### Explore & Query

```bash
calcit query config
calcit query ns
calcit query defs respo.core
calcit query schema respo.core/render-with! respo.core/memo-comp-by
calcit query def respo.core/render-with!
calcit query search 'render-with!' --source project --exact
calcit query refs 'app.schema/Op' --summary-only
calcit query refs 'app.schema/store' --transitive --max-depth 3
calcit query type-at app.updater/updater --all-bindings
calcit analyze call-graph --root app.main/render-app! --ns-prefix app. --max-depth 3
```

### Inspect & Edit

```bash
# Inspect AST structure
calcit tree show app.updater/updater --path '' --depth 1 --expanded
calcit tree show app.updater/updater --path '2,1' --depth 2

# Targeted replacement (explicit --input-format)
calcit tree replace app.updater/updater --path '2,1,0' --input-format cirru --code 'quote $ fn (x) x'
calcit tree search-replace app.updater/updater --pattern 'old-sym' --input-format cirru --code 'quote new-sym'

# Definition, rename & import operations
calcit edit def app.demo/greet --input-format cirru --code 'quote $ defn greet (name) (println |Hello name)'
calcit edit rename app.schema/Op:old-variant --to new-variant --dry-run --verify
calcit edit add-import app.demo --input-format cirru --code 'quote $ respo.core :refer $ defcomp div <>'
calcit edit rm-def app.demo/old-fn

# Atomic multi-step edits with in-memory verification before writing
calcit edit apply --file .calcit/snippets/ops.cirru --expect-revision <rev> --verify
calcit edit apply --file .calcit/snippets/ops.cirru --expect-revision <rev> --verify-tests
```

### Validate & Build

```bash
calcit calcit.cirru edit format
calcit calcit.cirru --check-only --all-defs --include-tests --include-schemas
calcit calcit.cirru fix --workflow strict --verify
calcit calcit.cirru analyze typed-ir --summary-only
calcit calcit.cirru test --entry <entry> --backend native --require-match
calcit calcit.cirru ir --sources-only --emit-path <dir>   # exports :deps / :calls / :callers / :referenced-by in :sources
calcit calcit.cirru js --check-only
calcit calcit.cirru js
```

---

## Common Respo Patterns

### 1. Component Definition

```cirru.no-check
ns app.comp.demo
  :require
    respo.core :refer $ defcomp div <>

defcomp comp-demo (title)
  div
    {} (:class-name |demo-card)
    <> title
```

### 2. Typed State & Store Updates

Use `defref`, `add-watch!`, `remove-watch!`, and nominal `Struct`/`Enum` types for `Store` and `Op`:

```cirru.no-check
defref *store $ app.schema/Store
  :states $ {}
  :data $ {}

defn dispatch! (op)
  reset! *store $ updater @*store op

defn updater (store op)
  match op
    (:toggle id)
      assoc store :data $ toggle-item (:data store) id
    (:states cursor state)
      assoc store :states $ update-state-tree (:states store) cursor state
    _ store
```

### 3. Rendering & Hot Reload

Use `render-with!` so component memoization (`memo-comp-by`, `memo-value-by`) runs inside the managed render frame:

```cirru.no-check
defn render-app! ()
  render-with! mount-point
    fn () $ comp-container @*store
    , dispatch!

add-watch! *store :changes $ fn (next previous)
  render-app!

defn reload! ()
  remove-watch! *store :changes
  clear-cache!
  add-watch! *store :changes $ fn (next previous)
    render-app!
  render-app!
```

### 4. Keyed Lists & Memoization

Call `memo-comp-by` inside the `render-with!` tree builder with a stable domain key (a `nil` key bypasses memoization). Use `memo-value-by` for derived values within a render frame:

```cirru.no-check
list->
  {} (:class-name |task-list)
  -> tasks .to-list .reverse $ map
    fn (task)
      let
          task-id $ :id task
        [] task-id $ memo-comp-by task-id comp-task (>> states task-id) task
```

### 5. Styling (`defstyle` & Inline Maps)

Use `defstyle` (from `respo.css`) for static CSS classes and definition `:schema` (via `calcit edit schema`) for typed style helpers:

```cirru.no-check
ns app.style
  :require
    respo.css :refer $ defstyle
    respo.util.format :refer $ hsl

defstyle style-button $ {}
  |& $ {} (:padding |8px\ 16px) (:border-radius |4px)
    :background-color $ hsl 200 80 50
    :color |white
  |&:hover $ {} (:opacity 0.9)
```

```cirru.no-check
; :schema Fn Tag (-> (Map Tag String))
defn style-for-state (state)
  if (= state :active)
    {} (:color |#3388ff)
    {} (:color |#666666)
```

### 6. Event Handling & Local State

Use `event-value` and `keyboard-info` to read typed DOM event fields, and `state-cursor` / `pick-state` for local component state:

```cirru.no-check
defcomp comp-input (states)
  let
      cursor $ state-cursor states
      state $ pick-state states app.schema/InputState $ app.schema/InputState :draft |
    input $ {}
      :value (:draft state)
      :on-input $ fn (e d!)
        d! $ app.schema/Op :states cursor (assoc state :draft (event-value e))
      :on-keydown $ fn (e d!)
        when (= |Enter $ :key $ keyboard-info e)
          d! $ app.schema/Op :submit (:draft state)
```

### 7. Type Slots & Typed Dispatch (`dispatch-fn`)

Bind the `:dispatch-op` type slot per Snapshot entry so `d!` checks against your concrete `Op` enum:

```bash
calcit config set-type-slot :dispatch-op app.schema/Op
calcit config set-type-slot --entry test :dispatch-op app.test-schema/TestOp
calcit config type-slots
```

`d!` accepts a single `Op` value (local state updates use `app.schema/Op :states cursor state` or `:: :states cursor state`). When passing an inline callback into a typed option field (such as `:on-change`), bidirectional inference derives the callback type automatically when concrete; for generic callbacks or explicit boundaries, wrap with `(the (Fn ...) $ fn ...)` (or `(the Async $ fn () ...)` for async closures), or use `dispatch-fn` for Respo dispatch handlers:

```cirru.no-check
dispatch-fn (value d!)
  d! $ app.schema/Op :select value
```

For the full type-slot contract, read:

```bash
calcit docs read type-slots.md --full --module respo.calcit
```

### 8. Component Effects (`defeffect`)

Place effects before the rendered element in a component body; `el` is a typed `respo.dom/DomElement`:

```cirru.no-check
defeffect focus-effect (active?)
  (action el at-place?)
  when (and (= action :mount) active?)
    println |mounted
```

---

## Key Rules for Agents

1. **Never hand-edit `calcit.cirru`** — use `calcit tree` / `calcit edit` / `calcit edit apply`.
2. **Use definition `:schema`, bidirectional inference, or `(the (Fn ...) $ fn ...)` / `(the Async $ fn () ...)`** for function type annotations (never deprecated `fn-type` or `hint-fn`).
3. **Never widen `Dynamic` or add `unsafe-coerce`** to silence type errors; fix the type boundary instead.
4. **Verify after every change**: run `calcit --check-only --all-defs --include-tests`, `calcit fix --workflow strict --verify`, and `calcit js --check-only` (plus project tests).
