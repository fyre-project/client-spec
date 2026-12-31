# What the Showcase App Shows (`SPEC.md` §10.5 & §12.2)

Every Fyre client ships **one realistic app**, drawn end-to-end from VML + VSS by **`crane-mock`** (never hardcoded native mock views pretending to be VML!). `fyre-swiftui` has **Slate**, an app for a film studio. Adapt Slate to your toolkit, or build another app that somebody could really use.

The table says what the app has to show, not which screens it has. Give each row a place where a user of the app needs it. If a row finds no place, change the story of the app. Do not add a screen that is only there to show a feature.

| What the app shows | Where a real app needs it, for example | What has to hold |
| --- | --- | --- |
| **Small Updates** | A watchlist, a counter of takes, a status that the server changes | Values that change via incremental `RenderOp` diffs (preserving native widget identity with zero full-tree teardown) |
| **Device-Native Screens (`Accept`)** | Every screen: a compact shell on a phone or watch, a sidebar on a desktop | Routes that read real RFC 9110 `Accept: text/<dialect>+vml; ...` (canonical 19 `target` tokens, concrete `light`/`dark` `color-scheme`), and answer with a tailored layout/controls/theme per device family or preset, updated live on resize without clobbering the user's Light/Dark theme |
| **View Style Sheets (VSS)** | The looks of the app | External `/styles/<dialect>.vss` (`text/<dialect>+vss`) + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`) + inline `<style>`, exercising `@layer`, `@media` (`target`, `theme`, `compositor`, `cols`, `rows`, `dynamic-type`), truthful `@supports` (real signature probe with zero ghost/dead modifiers), `&` nesting, `var()`, one-way `attr()` (9 types), `reset;`, and live incremental style diffs |
| **Typography & Fonts** | Titles, long descriptions, times and codes | Crisp HiDPI/Retina vector/TTF text hierarchy (zero 1x bitmap / unscaled 13px defaults), weights, alignment, truncation, nested spans/Markdown (where supported), and remote `@font-face` / `<FontFace>` loading (`CRANE_EVENT_FONT_FACE` raw `font_bytes`, or terminal cell attributes on TUI) |
| **Buttons, Menus & Actions** | What the user can do with a film, a shot or a booking | Button styles & roles (primary, bordered, plain, destructive), menus/pickers, hover/disabled/focus states (zero full-tree teardown on hover/focus), activation events |
| **Forms & Controls** | A breakdown of a scene that the user edits and sends | Strictly unidirectional `TextField`/`TextInput`, `SecureField`, `Toggle`/`Switch`, `Checkbox`, `Radio`, `Slider`, `Stepper`, `Picker`/`Select`, `DatePicker`/`ColorPicker` (if platform-native) syncing live via `EditControl` (`edit_revision` / `acknowledged_edit_revision`; **NEVER** calling `navigate()` / `ResetDocument`, **NEVER** two-way client-side binding), with `FyreTextDraftState` UTF-16 cursor/IME preservation across `SetControlState` echoes and durable unidirectional downward property sync. A `<WebForm>` that sends the values, with wrong ones, `reset` and files (`SPEC.md` §4.5) |
| **Indicators & Feedback** | Loading, saving, progress of an upload, a badge for what is new | Determinate & indeterminate progress bars, spinners, gauges, badges, live `role="status"` / `role="alert"` regions |
| **Layout & Grids** | The pages themselves | Stacks (`VStack`/`HStack` or `Column`/`Row`), grids, spacers, dividers, cards, scroll containers, responsive breakpoints, and strictly isolated nested layout scopes (zero `BoxScope`/`RowScope`/`ColumnScope` leakage) |
| **Lists, Tables & Collections** | An archive with 10,000 shots, a schedule, a storyboard that the user reorders | **10,000-row virtualized** scrollable lists (desktop/mobile/TUI) with working native mouse-wheel / trackpad scrolling (updating `GeometrySnapshot` scroll metrics), grouped sections, multi-column `Table`, row selection, search/filter, dynamic item insert/remove |
| **Graphics, Shapes & Charts** | Lighting diagrams, posters, a clapper board | Shapes (`Rectangle`, `RoundedRectangle`, `Circle`, `Capsule`), gradients, borders, shadows, or Braille `<Canvas>` / `<Sparkline>` / `<BarChart>` on TUI |
| **Motion & Animations** | A take that starts, a poster that grows into its page | Declarative springs, transitions, keyframe/phase loops, staggered entrances (or frame-tick animations on TUI) honoring system `reducedMotion` |
| **Images & Symbols** | Posters and stills | Native icons/symbols, `<Image>` / `<AsyncImage>` with `phase.empty`, `phase.success`, `phase.failure` slots loaded off-UI with pre-decode `<= 4,096 × 4,096` header cap & deterministic GPU texture hygiene (or half-block `▀`/`▄` truecolor + ASCII/alt fallback on TUI) |
| **Navigation, Sheets & Dialogs** | From a list to a detail, a sheet to book, a question before unsaved notes are lost | Push/pop stack, `goBack`/`goForward`/`popToRoot`, distinct `sheet` vs `fullScreenCover` verifying strictly unidirectional **open (`RenderCommit`) → `Escape`/dismiss (upward `dismiss`/`close` DOM event) → commit → reopen**, `alert()` / `confirm()` / `prompt()` native dialogs matched by `requestID`, a page that asks before the user leaves it (`SPEC.md` §9.5), a link to a file (`SPEC.md` §9.6), and `<Link>` strict `SafeAttributes::sanitizeUrl()` enforcement |
| **Lifecycle Templates & Offline** | A connection that is lost on location, and a call sheet that is still there | `launch`, `connecting`, `disconnected`, and `error` states **genuinely rendered from canonical-origin `<head>` VML templates** via the client's renderer (NEVER hardcoded fallback cards, zero cross-origin Tier 1/2 bleed) across `overlay` and `replace` presentations, offline-cached vs uncached routes, async off-UI Tier-2 disk cache, `<Text context="errorMessage\|statusCode\|failedURL">`, and `<Button action="retry\|reload\|back">` |

**Not in the app:**
- Unknown tags, malformed modifiers, unsafe addresses and views that throw (`FYRE-TAG-*`, `FYRE-MOD-*`, `FYRE-ATTR-001`, `FYRE-VIEW-001`) belong in the conformance suite (`SPEC.md` §12.1).
- Bursts of updates and their timings belong in `./scripts/benchmark.sh`.
- Buttons that simulate a fault, raw headers and names of messages belong nowhere on a screen. The Source Inspector is the place for whoever wants to see how the app is made.

### Required Showcase Shell Chrome, Native OS Craft, Tooling & Starter App (`SPEC.md` §10.5 & §12.2)
- **Route Navigation:** Adaptive sidebar on wide viewports + compact top/drawer switcher on narrow viewports, updating live `GeometrySnapshot` with non-zero width/height bounds for interactive controls.
- **Desktop Window Chrome, Menus & Clean Quit (§10.5):**
  - Live native window titlebar (`TitlebarOptions.title` / OS window title updated on route navigation) and sensible `window_min_size`.
  - Native macOS menu bar (`App` / `File` / `Edit` / `View` / `History` with `⌘Q`, `⌘W`, `⌘C`, `⌘X`, `⌘V`, `⌘A`, `⌘R`, `⌘I`; equivalent `Ctrl+*` accelerators on Linux/Windows).
  - Clean quit-on-last-window-close invoking `flushStorage()` + `shutdown()` with **zero zombie processes**.
- **HiDPI Typography, Dual-Theme Contrast & Native Wheel Scrolling (§10.5):**
  - Crisp vector/TTF fonts properly scaled for `DisplayFramebufferScale` / device pixel ratio (explicitly forbidding 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults).
  - Live OS resize observer wired to `setViewport()` + `setClientProfile()` **without clobbering user-selected Light/Dark theme**; live OS Light/Dark sync.
  - Mandatory **WCAG AA contrast** (`>= 4.5:1` text) in **BOTH Light and Dark themes** — banning hardcoded light-only or dark-only hex colors on themed cards, surfaces, or text.
  - Working native **mouse-wheel / trackpad scrolling** on every scrollable container and Source Inspector pane.
- **Live 3-Tab Monospace Syntax-Highlighted Source Inspector + Live Copy Button:** Toggleable overlay/pane inspecting live **VML**, **`<dialect>.vss`**, and **`tokens.vss`** in a **true monospace font family** with syntax highlighting, working wheel scrolling, tab switching that **never tears down the document widget tree**, and a Copy button wired to **live `fyre.clipboard` OS/terminal I/O** (never `writer == nil` lying `[Copied!]`).
- **CLI Route Flag:** `--route /path` (and `--route=/path`) launches directly onto that screen for automated dual-theme (Light & Dark) visual inspection.
- **Scripts (`scripts/`):**
  - `./scripts/sync-crane-mock.sh` — Syncs `crane-mock` binary artifacts from `../../crane-mock/dist/` (or `../crane-mock/dist/` / Releases) with mandatory `SHA256SUMS` verification.
  - `./scripts/run-showcase.sh` — Supports `build`, `test`, `run`, `--route`, and device-family targets.
  - `./scripts/benchmark.sh` — Reproducible Release benchmark suite (modifier parse, LRU hit, commit apply, 2,000-depth wire round-trip).
- **Minimal Starter App:** `Example/FyreStarter` (or `examples/fyre_starter.rs` / `examples/fyre-starter`) demonstrating ~50–150 line clean Layer-2 app setup with custom view/modifier registration and zero privacy-module linkage.
