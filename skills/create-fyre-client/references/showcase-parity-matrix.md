# Showcase Parity Matrix (14–16 Standard Screens)

Every Fyre client ships an interactive multi-screen showcase demonstrating **real end-to-end VML 2.0 + VSS 1.0 rendering** powered by `crane-mock` (never hardcoded native mock views pretending to be VML!).

| # | Route | Screen | What It Must Demonstrate |
| --- | --- | --- | --- |
| 01 | `/overview` | **Overview** | Hero intro, live architecture summary, quick-jump links, dialect & `crane-mock` version badge |
| 02 | `/device-native` | **Device Native (`Accept`)** | Negotiated dynamic route reading real RFC 9110 `Accept: text/<dialect>+vml; ...` header; renders tailored layout/controls per target device family / preset + displays live negotiated header parameters |
| 03 | `/layout` | **Layout & Containers** | Stacks (`VStack`/`HStack` or `Column`/`Row`), grids, spacers, dividers, cards, scroll containers, responsive sizing |
| 04 | `/typography` | **Typography & Fonts** | Text hierarchy, weights, alignment, truncation, nested spans/Markdown (where supported), and remote `@font-face` / `<FontFace>` loading (or terminal color/attribute styles) |
| 05 | `/controls` | **Forms & Controls** | Bidirectional `Button`, `TextField`/`TextInput`, `Toggle`/`Switch`, `Checkbox`, `Radio`, `Slider`, `Stepper`, `Picker`/`Select`, `DatePicker`/`ColorPicker` (if platform-native) syncing live via `editControl` |
| 06 | `/lists` | **Lists, Tables & Collections** | Scrollable lists, sections, multi-column `Table`, row selection, search/filter, dynamic item insert/remove |
| 07 | `/navigation` | **Navigation, Sheets & Dialogs** | Push/pop history stack (`goBack`, `goForward`, `popToRoot`), modal sheets / full-screen covers, `alert()` / `confirm()` / `prompt()` native dialogs |
| 08 | `/visual` | **Visual, Media & Shapes** | Shapes (`Rectangle`, `RoundedRectangle`, `Circle`, `Capsule`), gradients, borders, shadows, `<Image>` / `<AsyncImage>` with `loading`/`error` slots (or Braille/Canvas charts on TUI) |
| 09 | `/animations` | **Motion & Animations** | Declarative springs, transitions, keyframe/phase loops, staggered entrances, reduced-motion respect (adapt to Canvas/live animation tick on TUI) |
| 10 | `/vss` | **View Style Sheets (VSS 1.0)** | External `/styles/<dialect>.vss` (`text/<dialect>+vss`) + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`) + inline `<style>`, exercising `@layer`, `@media`, `@supports`, `&` nesting, `var()`, `attr()`, `reset;`, and live interactive incremental style commits |
| 11 | `/lifecycle` | **Lifecycle Templates & Offline** | Live triggers for `launch`, `connecting`, `disconnected`, and `error` states across `overlay` and `replace` presentations, offline-cached vs uncached routes, `<Text context="errorMessage|statusCode|failedURL">`, and `<Button action="retry|reload|back">` |
| 12 | `/accessibility` | **Accessibility & Focus** | WAI-ARIA roles/labels/hints, programmatic `setFocus`, keyboard/D-pad traversal, high-contrast & reduced-motion adaptation |
| 13 | `/diagnostics` | **Diagnostics & Resiliency** | Intentional unknown tags (`FYRE-TAG-001`), casing typos (`FYRE-TAG-002`), malformed modifiers (`FYRE-MOD-001..004`), `NaN`/inverted bounds (`FYRE-ATTR-001`) degrading cleanly without crashing + live diagnostic log |
| 14 | `/benchmark` | **Benchmark & Diff Stress** | Rapid incremental `RenderOp` diff burst (e.g., 100–500 nodes) measuring live commit-to-frame latency and verifying smooth frame times |

### Optional Platform-Specific Screens (15–16)
Add 1–2 showcase screens when the platform has signature native capabilities (e.g., `/spatial` 3D RealityKit / XR scenes on visionOS/Android XR, `/omarchy` live Hyprland theme switcher on Qt, `/tabs` Sidebar-Adaptable Tabs & Liquid Glass on SwiftUI OS 26, `/canvas` Braille plotting on TUI).

### Required Showcase Shell Chrome
- **Route Navigation:** Adaptive sidebar on wide viewports + compact top/drawer switcher on narrow viewports.
- **Live 3-Tab Source Inspector:** Toggleable overlay/pane inspecting live **VML**, **`<dialect>.vss`**, and **`tokens.vss`** for the active route.
- **CLI Route Flag:** `--route /vss` (and `--route=/vss`) launches directly onto that screen.
- **Runner Script:** `./scripts/run-showcase.sh` supporting `build`, `test`, `run`, `--route`, and device-family targets.
