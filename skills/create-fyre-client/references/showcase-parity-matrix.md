# Showcase Parity Matrix — 16 Canonical Screens (`SPEC.md` v1.1.0 §10.5 & §12.2)

Every Fyre client ships a **16-route interactive showcase** demonstrating **real end-to-end VML 2.0 + VSS 1.0 rendering** powered by **`crane-mock` `v0.2.0`** (never hardcoded native mock views pretending to be VML!).

| # | Canonical Route Path | Screen | What It Must Demonstrate |
| --- | --- | --- | --- |
| 01 | `/counter` | **Counter & Overview** | Interactive counter updating via incremental `RenderOp` diffs (preserving native widget identity with zero full-tree teardown), dialect & `crane-mock` `v0.2.0` version badge, quick architecture overview |
| 02 | `/device-native` *(Desktop: `/desktop-native`; TUI: `/terminal-native`)* | **Device-Native (`Accept`)** | Negotiated dynamic route reading real RFC 9110 `Accept: text/<dialect>+vml; ...`; renders tailored layout/controls/theme per device family or preset + displays live negotiated header parameters (updated live on resize without clobbering user Light/Dark theme) |
| 03 | `/vss` | **View Style Sheets (VSS 1.0)** | External `/styles/<dialect>.vss` (`text/<dialect>+vss`) + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`) + inline `<style>`, exercising `@layer`, `@media`, truthful `@supports` (real signature probe with zero ghost/dead modifiers), `&` nesting, `var()`, `attr()`, `reset;`, and live incremental style diffs |
| 04 | `/typography` | **Typography & Fonts** | Crisp HiDPI/Retina vector/TTF text hierarchy (zero 1x bitmap / unscaled 13px defaults), weights, alignment, truncation, nested spans/Markdown (where supported), and remote `@font-face` / `<FontFace>` loading (or terminal cell attributes on TUI) |
| 05 | `/buttons` *(or `/controls`)* | **Buttons, Menus & Actions** | Button styles & roles (primary, bordered, plain, destructive), menus/pickers, hover/disabled/focus states (zero full-tree teardown on hover/focus), activation events |
| 06 | `/forms` | **Forms & Controls** | Bidirectional `TextField`/`TextInput`, `SecureField`, `Toggle`/`Switch`, `Checkbox`, `Radio`, `Slider`, `Stepper`, `Picker`/`Select`, `DatePicker`/`ColorPicker` (if platform-native) syncing live via `EditControl` (**NEVER** calling `navigate()` / `ResetDocument`), with `FyreTextDraftState` cursor/IME preservation across `SetControlState` echoes and durable two-way bindings |
| 07 | `/indicators` | **Indicators & Feedback** | Determinate & indeterminate progress bars, spinners, gauges, badges, live `role="status"` / `role="alert"` regions |
| 08 | `/layout` | **Layout & Grids** | Stacks (`VStack`/`HStack` or `Column`/`Row`), grids, spacers, dividers, cards, scroll containers, responsive breakpoints, and strictly isolated nested layout scopes (zero `BoxScope`/`RowScope`/`ColumnScope` leakage) |
| 09 | `/collections` | **Lists, Tables & Collections** | Scrollable lists with working native mouse-wheel / trackpad scrolling (updating `GeometrySnapshot` scroll metrics), grouped sections, multi-column `Table`, row selection, search/filter, dynamic item insert/remove |
| 10 | `/graphics` *(TUI: `/charts`)* | **Graphics, Shapes & Charts** | Shapes (`Rectangle`, `RoundedRectangle`, `Circle`, `Capsule`), gradients, borders, shadows, or Braille `<Canvas>` / `<Sparkline>` / `<BarChart>` on TUI |
| 11 | `/animations` | **Motion & Animations** | Declarative springs, transitions, keyframe/phase loops, staggered entrances (or frame-tick animations on TUI) honoring system `reducedMotion` |
| 12 | `/media` | **Images & Symbols** | Native icons/symbols, `<Image>` / `<AsyncImage>` with `phase.empty`, `phase.success`, `phase.failure` slots loaded off-UI with deterministic GPU texture hygiene (or half-block `▀`/`▄` truecolor + ASCII/alt fallback on TUI) |
| 13 | `/navigation` | **Navigation, Sheets & Dialogs** | Push/pop stack (`/navigation/detail-1`, `/navigation/detail-2`), `goBack`/`goForward`/`popToRoot`, distinct `sheet` vs `fullScreenCover` verifying **open → `Escape`/dismiss → reopen** with durable bindings, `alert()` / `confirm()` / `prompt()` native dialogs matched by `requestID`, and `<Link>` `SafeAttributes::sanitizeUrl()` enforcement |
| 14 | `/lifecycle` | **Lifecycle Templates & Offline** | Live triggers for `launch`, `connecting`, `disconnected`, and `error` states **genuinely rendered from `<head>` VML templates** via the client's renderer (NEVER hardcoded fallback cards) across `overlay` and `replace` presentations, offline-cached vs uncached routes, async off-UI Tier-2 disk cache, `<Text context="errorMessage\|statusCode\|failedURL">`, and `<Button action="retry\|reload\|back">` |
| 15 | `/resiliency` | **Resiliency & Diagnostics Lab** | Intentional unknown tags (`FYRE-TAG-001`), casing typos (`FYRE-TAG-002`), missing slot (`FYRE-TAG-003`), malformed modifiers (`FYRE-MOD-001..004`), `NaN`/unsafe URL (`FYRE-ATTR-001`), fault-isolated throwing view (`FYRE-VIEW-001`), WAI-ARIA 13-attribute & focus verification + live diagnostic log |
| 16 | `/benchmark` | **Benchmark & Diff Stress** | Rapid incremental `RenderOp` diff burst (100–500 nodes) measuring live commit-to-frame latency and verifying smooth frame times |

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
- **CLI Route Flag:** `--route /vss` (and `--route=/vss`) launches directly onto that screen for automated dual-theme (Light & Dark) visual inspection.
- **Scripts (`scripts/`):**
  - `./scripts/sync-crane-mock.sh` — Syncs `crane-mock` `v0.2.0` binary artifacts.
  - `./scripts/run-showcase.sh` — Supports `build`, `test`, `run`, `--route`, and device-family targets.
  - `./scripts/benchmark.sh` — Reproducible Release benchmark suite (modifier parse, LRU hit, commit apply, 2,000-depth wire round-trip).
- **Minimal Starter App:** `Example/FyreStarter` (or `examples/fyre_starter.rs` / `examples/fyre-starter`) demonstrating ~50–150 line clean Layer-2 app setup with custom view/modifier registration and zero privacy-module linkage.
