# Reference Fyre Client Architectures

Every existing Fyre client proves a distinct class of target platforms and UI frameworks. Study the closest reference client before writing code.

---

## 1. Apple Multiplatform (`fyre-swiftui` — Swift 6 / SwiftUI)
- **Targets:** iPhone, iPad, Mac, Apple TV, Apple Watch, Apple Vision Pro (6 device families, Apple OS 18–26).
- **Bridge:** SwiftPM `.binaryTarget("CCraneMock")` linking `CraneMock.xcframework` (9 Apple slices, zero third-party packages).
- **Runtime Patterns:**
  - `@MainActor` + `@Observable` fine-grained reactive `FyreNodeStore` & `FyreNode`.
  - 435 hand-maintained SwiftUI modifiers across `View`, `Text`, `Image`, and `Shape` contexts with VSS 1.0 §11 partitioning (context-specific modifiers execute before generic `View` modifiers).
  - Separate opt-in privacy modules (`FyreLocation`, `FyreMotion`, `FyreNotifications`) verified via `otool -L` linkage audit in Release builds so core binaries link zero privacy frameworks.
  - Frozen swipe-back navigation snapshots (`@Environment(\.fyreIsFrozenSnapshot)`) suppressing duplicate lifecycle/event dispatches.
  - `CoreText` runtime web font registration (`FyreFontRegistry`) + `FyreImageLoader`.
  - Vision Pro spatial scenes (`<RealityView>`, `<Model3D>`, `.glassEffect()`), Apple TV 10-foot focus cards, Apple Watch compact vertical pages.

## 2. Android Multi-Device (`fyre-jetpack` — Kotlin / Jetpack Compose)
- **Targets:** Phone, Tablet, Foldable, Android TV, Wear OS, Android XR (6 device families).
- **Bridge:** Pure-Zig JNI (`libcrane_mock.so` in `jniLibs/{arm64-v8a,x86_64}` + desktop JVM `.dylib`/`.so` for unit tests — zero Android NDK required).
- **Runtime Patterns:**
  - Single normalized dialect `jetpack` (`text/jetpack+vml`, `text/jetpack+vss`, `<!doctype jetpack+vml>`) rendering exclusively via Jetpack Compose Material 3.
  - VSS 1.0 §11 separation: extracts Material 3 text/container properties (`fontSize`, `fontWeight`, `containerColor`, `tonalElevation`) alongside ordered Compose `Modifier` chains (`fillMaxWidth()`, `padding()`, `clip()`, `shadow()`, `background()`).
  - Rich `<Text>` via `AnnotatedString` (inline Markdown, nested spans, baseline icons, currency/percent/ISO-8601 formatters, tabular figures).
  - Coroutine-driven declarative motion (`<AnimatedBox>`, `<KeyframeAnimator>`, `<PhaseAnimator>`, `<AnimatedCounter>`, `<AnimatedVisibility>`, `<Crossfade>`).
  - Separate Wear OS module (`:app-wear`) + Leanback TV launcher activity & `320×180` TV banner.

## 3. Linux / Cross-Platform Desktop (`fyre-qt` — C++20 / Qt 6 Quick QML)
- **Targets:** Omarchy 4 (Hyprland + Quickshell), KDE Plasma 6, GNOME/Wayland, macOS, Windows, Qt Embedded.
- **Bridge:** Static `libcrane_mock.a` linked directly via CMake (`#include "crane_mock.h"`).
- **Runtime Patterns:**
  - `QObject` / `QAbstractListModel` reactive store driving native Qt Quick / QML scene graph components (`FyreNodeRenderer.qml` + `FyreShowcaseWindow.qml`).
  - Compositor-aware RFC 9110 `Accept` parameters: `target=omarchy; compositor=hyprland; theme=tokyo-night; tiling=true`.
  - Live Omarchy theme switcher (Tokyo Night, Catppuccin, Gruvbox, Nord, Rose Pine, Kanagawa) driving VSS `@media (theme: ...)` reactivity.
  - Headless `--screenshot --route /path --theme <name> --out file.png` CLI mode using offscreen Qt rendering for automated visual verification.

## 4. Rust Terminal UI (`fyre-ratatui` — Rust / Ratatui 0.30 + Crossterm)
- **Targets:** Desktop truecolor terminals, narrow split panes (`< 90` cols), SSH 256-color, monochrome terminals.
- **Bridge:** Static `libcrane_mock.a` via `build.rs` + `extern "C"` (zero crates for markup or styles in `fyre-bridge`).
- **Runtime Patterns:**
  - Immediate-mode frame renderer mapping VML nodes (`VStack`, `HStack`, `Card`, `Text`, `Button`, `TextInput`, `Checkbox`, `RadioItem`, `Slider`, `Stepper`, `Tabs`, `Table`, `Canvas`, `Sparkline`, `BarChart`, `Gauge`) directly into Ratatui `Rect`s & `Widget`s.
  - Terminal-specific `Accept` parameters: `cols`, `rows`, `color-depth=truecolor|256|ansi16|mono`, `unicode`, `mouse`.
  - Native Braille sub-pixel `<Canvas>` + `<Sparkline>` / `<BarChart>` demos.
  - Adaptive shell: full sidebar at `>= 90` cols, compact top navigation strip at `< 90` cols, plus full mouse click + scroll wheel hit-testing.

## 5. Go Terminal UI (`fyre-bubbletea` — Go / Bubble Tea v2 + Lip Gloss v2)
- **Targets:** Desktop terminals, narrow panes, SSH 256-color, monochrome terminals.
- **Bridge:** Static `libcrane_mock.a` via Go `cgo` (`#include "crane_mock.h"`).
- **Runtime Patterns:**
  - Elm-architecture `Model`/`Update`/`View` loop (`charm.land/bubbletea/v2`) with `MouseModeCellMotion`.
  - Exact 1-cell-accurate `HitRect` registry populated during every `View()` pass so clicking ANY sidebar row, top-bar arrow, canvas button, `TextInput` (click to focus & type), checkbox/toggle, slider half (left decrements / right increments), tab, table row, modal/dialog button, or Source Inspector tab works reliably.
  - Strictly `-race` clean under `go test -race ./...`.
