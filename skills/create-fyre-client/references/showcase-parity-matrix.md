# Showcase Parity Matrix — 16 Canonical Screens (`SPEC.md` §12.2)

Every Fyre client ships a **16-route interactive showcase** demonstrating **real end-to-end VML 2.0 + VSS 1.0 rendering** powered by **`crane-mock` `v0.2.0`** (never hardcoded native mock views pretending to be VML!).

| # | Canonical Route Path | Screen | What It Must Demonstrate |
| --- | --- | --- | --- |
| 01 | `/counter` | **Counter & Overview** | Interactive counter updating via incremental `RenderOp` diffs, dialect & `crane-mock` `v0.2.0` version badge, quick architecture overview |
| 02 | `/device-native` *(Desktop: `/desktop-native`; TUI: `/terminal-native`)* | **Device-Native (`Accept`)** | Negotiated dynamic route reading real RFC 9110 `Accept: text/<dialect>+vml; ...`; renders tailored layout/controls/theme per device family or preset + displays live negotiated header parameters |
| 03 | `/vss` | **View Style Sheets (VSS 1.0)** | External `/styles/<dialect>.vss` (`text/<dialect>+vss`) + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`) + inline `<style>`, exercising `@layer`, `@media`, `@supports` (real signature probe), `&` nesting, `var()`, `attr()`, `reset;`, and live incremental style diffs |
| 04 | `/typography` | **Typography & Fonts** | Text hierarchy, weights, alignment, truncation, nested spans/Markdown (where supported), and remote `@font-face` / `<FontFace>` loading (or terminal cell attributes on TUI) |
| 05 | `/buttons` *(or `/controls`)* | **Buttons, Menus & Actions** | Button styles & roles (primary, bordered, plain, destructive), menus/pickers, hover/disabled/focus states, activation events |
| 06 | `/forms` | **Forms & Controls** | Bidirectional `TextField`/`TextInput`, `SecureField`, `Toggle`/`Switch`, `Checkbox`, `Radio`, `Slider`, `Stepper`, `Picker`/`Select`, `DatePicker`/`ColorPicker` (if platform-native) syncing live via `EditControl` |
| 07 | `/indicators` | **Indicators & Feedback** | Determinate & indeterminate progress bars, spinners, gauges, badges, live `role="status"` / `role="alert"` regions |
| 08 | `/layout` | **Layout & Grids** | Stacks (`VStack`/`HStack` or `Column`/`Row`), grids, spacers, dividers, cards, scroll containers, responsive breakpoints |
| 09 | `/collections` | **Lists, Tables & Collections** | Scrollable lists, grouped sections, multi-column `Table`, row selection, search/filter, dynamic item insert/remove |
| 10 | `/graphics` *(TUI: `/charts`)* | **Graphics, Shapes & Charts** | Shapes (`Rectangle`, `RoundedRectangle`, `Circle`, `Capsule`), gradients, borders, shadows, or Braille `<Canvas>` / `<Sparkline>` / `<BarChart>` on TUI |
| 11 | `/animations` | **Motion & Animations** | Declarative springs, transitions, keyframe/phase loops, staggered entrances (or frame-tick animations on TUI) honoring system `reducedMotion` |
| 12 | `/media` | **Images & Symbols** | Native icons/symbols, `<Image>` / `<AsyncImage>` with `phase.empty`, `phase.success`, `phase.failure` slots (or half-block `▀`/`▄` truecolor + ASCII/alt fallback on TUI) |
| 13 | `/navigation` | **Navigation, Sheets & Dialogs** | Push/pop stack (`/navigation/detail-1`, `/navigation/detail-2`), `goBack`/`goForward`/`popToRoot`, distinct `sheet` vs `fullScreenCover`, `alert()` / `confirm()` / `prompt()` native dialogs matched by `requestID` |
| 14 | `/lifecycle` | **Lifecycle Templates & Offline** | Live triggers for `launch`, `connecting`, `disconnected`, and `error` states across `overlay` and `replace` presentations, offline-cached vs uncached routes, Tier-2 disk cache, `<Text context="errorMessage\|statusCode\|failedURL">`, and `<Button action="retry\|reload\|back">` |
| 15 | `/resiliency` | **Resiliency & Diagnostics Lab** | Intentional unknown tags (`FYRE-TAG-001`), casing typos (`FYRE-TAG-002`), missing slot (`FYRE-TAG-003`), malformed modifiers (`FYRE-MOD-001..004`), `NaN`/unsafe URL (`FYRE-ATTR-001`), fault-isolated throwing view (`FYRE-VIEW-001`), WAI-ARIA 13-attribute & focus verification + live diagnostic log |
| 16 | `/benchmark` | **Benchmark & Diff Stress** | Rapid incremental `RenderOp` diff burst (100–500 nodes) measuring live commit-to-frame latency and verifying smooth frame times |

### Required Showcase Shell Chrome, Tooling & Starter App
- **Route Navigation:** Adaptive sidebar on wide viewports + compact top/drawer switcher on narrow viewports.
- **Live 3-Tab Syntax-Highlighted Source Inspector + Copy Button:** Toggleable overlay/pane inspecting live **VML**, **`<dialect>.vss`**, and **`tokens.vss`** for the active route with syntax highlighting and clipboard copy (`fyre.clipboard`).
- **CLI Route Flag:** `--route /vss` (and `--route=/vss`) launches directly onto that screen.
- **Scripts (`scripts/`):**
  - `./scripts/sync-crane-mock.sh` — Syncs `crane-mock` `v0.2.0` binary artifacts.
  - `./scripts/run-showcase.sh` — Supports `build`, `test`, `run`, `--route`, and device-family targets.
  - `./scripts/benchmark.sh` — Reproducible Release benchmark suite (modifier parse, LRU hit, commit apply, 2,000-depth wire round-trip).
- **Minimal Starter App:** `Example/FyreStarter` (or `examples/fyre_starter.rs` / `examples/fyre-starter`) demonstrating ~50–150 line clean Layer-2 app setup with custom view/modifier registration and zero privacy-module linkage.
