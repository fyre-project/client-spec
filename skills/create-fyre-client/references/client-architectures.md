# Reference Fyre Client Architectures (`SPEC.md` v1.1.0)

Every existing Fyre client proves a distinct Conformance Class (`SPEC.md` §1.2) and implements the full 4-layer architecture over **`crane-mock` `v0.2.0`**. Study the closest reference client AND the cross-toolkit invariants below before writing code.

---

## 1. Apple Multiplatform (`fyre-swiftui` — Swift 6 / SwiftUI)
- **Conformance Classes & Targets:** GUI Mobile/Desktop, Spatial/XR, TV, Wearable — iPhone, iPad, Mac, Apple TV, Apple Watch, Apple Vision Pro (Apple OS 18–26).
- **Layer 1 Bridge:** SwiftPM `.binaryTarget("CCraneMock")` linking `CraneMock.xcframework` (`crane-mock` `v0.2.0`, zero third-party packages), wired to `crane_mock_host_register_dialect_manifest`, capability/function hooks, and DevTools C ABI.
- **Layer 2 Runtime Patterns:**
  - `@MainActor` + `@Observable` fine-grained reactive `FyreNodeStore` & `FyreNode`.
  - 435 hand-maintained SwiftUI modifiers across `View`, `Text`, `Image`, and `Shape` contexts with 512-entry LRU cache (`modifierGeneration` invalidation), 32 KiB / 128-mod / 64-depth / 1,024-AST DoS caps, and VSS 1.0 §11 context partitioning (`FYRE-MOD-003`).
  - Frozen swipe-back navigation snapshots (16-entry LRU, `@Environment(\.fyreIsFrozenSnapshot)` suppressing stale events with `FYRE-EVT-002`).
  - `CoreText` runtime web font registration (`FyreFontRegistry`, 16 MiB cap, `FYRE-FONT-002` on WOFF/WOFF2) + `FyreImageLoader` + pluggable `FyreImageResourceFetcher` / `FyreFontResourceFetcher`.
  - Vision Pro spatial scenes (`<RealityView>`, `<Model3D>`, `.glassEffect()`), Apple TV 10-foot focus cards, Apple Watch compact vertical pages.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `FyreLocation` (`CoreLocation`), `FyreMotion` (`CoreMotion`), `FyreNotifications` (`UserNotifications`) — verified via `otool -L` Release linkage audit + `PrivacyInfo.xcprivacy`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`..`/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 2. Android Multi-Device (`fyre-jetpack` — Kotlin / Jetpack Compose)
- **Conformance Classes & Targets:** GUI Mobile/Desktop, Spatial/XR, TV, Wearable — Phone, Tablet, Foldable, Android TV, Wear OS, Android XR.
- **Layer 1 Bridge:** Pure-Zig JNI (`libcrane_mock.so` in `jniLibs/{arm64-v8a,x86_64}` + desktop JVM `.dylib`/`.so`, 76 JNI exports — zero Android NDK required), including `nativeHostRegisterDialectManifest`, `nativeHostSetCapabilityHook`/`InvokeCapability`, `nativeHostSetNativeFunctionHook`/`InvokeNativeFunction`, and `nativeHostStartDevtools`/`StopDevtools`.
- **Layer 2 Runtime Patterns:**
  - Single normalized dialect `jetpack` (`text/jetpack+vml`, `text/jetpack+vss`, `<!doctype jetpack+vml>`) rendering via Jetpack Compose Material 3.
  - VSS 1.0 §11 separation: extracts Material 3 text/container properties (`fontSize`, `fontWeight`, `containerColor`, `tonalElevation`) alongside ordered Compose `Modifier` chains (`fillMaxWidth()`, `padding()`, `clip()`, `shadow()`, `background()`).
  - Rich `<Text>` via `AnnotatedString`, `FyreFontRegistry` (`Typeface.createFromFile`), `FyreImageLoader`, 4-tier `<head>` lifecycle cache (SHA-256 disk JSON), 16-entry frozen snapshot LRU, and full 22-code `FYRE-*` catalog.
  - Coroutine-driven declarative motion (`<AnimatedBox>`, `<KeyframeAnimator>`, `<PhaseAnimator>`, `<AnimatedCounter>`, `<AnimatedVisibility>`, `<Crossfade>`).
  - Separate Wear OS module (`:app-wear`) + Leanback TV launcher activity & `320×180` TV banner.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `:fyre-location`, `:fyre-motion`, `:fyre-notifications` — verified via `aapt2 dump permissions` Release audit so core AAR/starter APK merges zero dangerous permissions.
- **Layer 4 Showcase & Tooling:** 16 routes, 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 3. Linux / Cross-Platform Desktop (`fyre-qt` — C++20 / Qt 6 Quick QML)
- **Conformance Classes & Targets:** GUI Desktop / Embedded — Omarchy 4 (Hyprland + Quickshell), KDE Plasma 6, GNOME/Wayland, macOS, Windows, Qt Embedded.
- **Layer 1 Bridge:** Static `libcrane_mock.a` (`v0.2.0`) linked via CMake (`#include "crane_mock.h"`), full `FYRE_WIRE_V1` codec including `DialectManifest` and DevTools/MCP hooks.
- **Layer 2 Runtime Patterns:**
  - `QObject` / `QAbstractListModel` reactive store driving native Qt Quick / QML scene graph components (`FyreNodeRenderer.qml` + `FyreShowcaseWindow.qml`).
  - Compositor-aware RFC 9110 `Accept` parameters (`target=omarchy; compositor=hyprland; theme=tokyo-night; tiling=true`) + live Omarchy theme switcher driving VSS `@media (theme: ...)`.
  - `FyreElementRegistry` supporting custom views, modifiers, native functions, capabilities, `FyreWindowCoordinator`, `QFontDatabase` remote fonts, `QImage` async media, and debug-only DevTools/MCP server.
  - Headless `--screenshot --route /path --theme <name> --out file.png` CLI mode for automated visual verification.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `fyre-location`, `fyre-motion`, `fyre-notifications` as independent CMake targets never linked by `fyre-qt`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/desktop-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 4. Rust Terminal UI (`fyre-ratatui` — Rust / Ratatui 0.30 + Crossterm)
- **Conformance Classes & Targets:** TUI / Terminal — Desktop truecolor terminals, narrow split panes (`< 90` cols), SSH 256-color, monochrome terminals.
- **Layer 1 Bridge:** Static `libcrane_mock.a` (`v0.2.0`) via `build.rs` + `extern "C"` (zero crates for markup or styles in `fyre-bridge`).
- **Layer 2 Runtime Patterns:**
  - Immediate-mode frame renderer mapping PascalCase VML nodes (`VStack`, `HStack`, `Card`, `Text`, `Button`, `TextInput`, `Checkbox`, `RadioItem`, `Slider`, `Stepper`, `Tabs`, `Table`, `Canvas`, `Sparkline`, `BarChart`, `Gauge`) directly into Ratatui `Rect`s & `Widget`s.
  - Terminal-specific `Accept` parameters: `cols`, `rows`, `color-depth=truecolor|256|ansi16|mono`, `unicode`, `mouse`.
  - Panic + `Result` fault isolation (`std::panic::catch_unwind` -> `FYRE-VIEW-001`), `SafeAttributes` (`FYRE-ATTR-001`), context-restricted custom modifiers (`FYRE-MOD-003`), terminal escape capabilities (OSC 52 clipboard, BEL haptics, OSC 9/99 notifications, TUI directory file picker), half-block `▀`/`▄` truecolor images + ASCII fallback, and loopback DevTools/MCP server.
  - Adaptive shell: full sidebar at `>= 90` cols, compact top navigation strip at `< 90` cols, full SGR mouse click + scroll wheel hit-testing.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/terminal-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `examples/fyre_starter.rs`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 5. Go Terminal UI (`fyre-bubbletea` — Go / Bubble Tea v2 + Lip Gloss v2)
- **Conformance Classes & Targets:** TUI / Terminal — Desktop terminals, narrow panes, SSH 256-color, monochrome terminals.
- **Layer 1 Bridge:** Static `libcrane_mock.a` (`v0.2.0`) via Go `cgo` (`#include "crane_mock.h"`).
- **Layer 2 Runtime Patterns:**
  - Elm-architecture `Model`/`Update`/`View` loop (`charm.land/bubbletea/v2`) with `MouseModeCellMotion` and exact 1-cell-accurate `HitRect` registry + live `GeometrySnapshot` cell updates.
  - Full `DialectManifest` boot registration, `RegisterElement` / `RegisterModifier` / `RegisterFunction` / `RegisterCapability` (OSC 52 clipboard, BEL haptics, OSC 9/99 notifications, TUI file picker), 16-entry LRU frozen snapshots (`FYRE-EVT-002`), SHA-256 Tier-2 lifecycle disk cache, and loopback DevTools + MCP JSON-RPC server (`fyre.getManifest`, `fyre.getTree`, `fyre.getGeometry`, `fyre.getDiagnostics`, `fyre.highlightNode`, `fyre.invokeCapability`, `fyre.invokeFunction`).
  - Strictly `-race` clean under `go test -race ./...`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/terminal-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `examples/fyre-starter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

---

## 6. Cross-Toolkit Pitfalls & Mandatory Engineering Invariants (`SPEC.md` v1.1.0)

When architecting any new Fyre client (retained widget tree, declarative scene graph, immediate-mode GPU, or TUI), design these five patterns into Layer 1 & Layer 2 from day one:

### A. Retained & Declarative Widget Toolkits (SwiftUI, Compose, Qt Quick / QML, GTK 4, WinUI 3, Flutter)
- **In-Place `FyreNodeID` Reconciliation (§4.1 & §4.4):** Never tear down and rebuild the native widget tree on incremental commits (`!documentReset`), `Hover`/`Focus`/`Key` events, or Source Inspector tab switches. Never call `navigate()` / full `ResetDocument` on form edits.
- **`FyreTextDraftState` Editing Guard (§4.4):** Track in-flight local edits and active IME composition per text node so matching host `SetControlState` echoes never reset cursor position or abort IME, and pure cursor movement never emits `EditControl`.
- **Durable Two-Way Bindings (§4.4):** On QML/retained toolkits, use `Binding` / `onIncomingChanged` guards — never overwrite `checked:`, `value:`, or `visible:` imperatively (which permanently breaks bindings after the first interaction or `Escape` dismissal).
- **1:1 Parser↔Renderer Style Keys & `@supports` Truth (§3.4 & §6.4):** Never emit parsed modifier keys (e.g., C++ `ModifierParser` maps) that the renderer (e.g., QML `FyreNodeRenderer`) does not read, and never return `true` from `crane_supports_probe_fn` for unimplemented/stubbed modifiers.
- **Scoped Layout Isolation & Exact Key Consumption (§4.4):** Isolate nested `BoxScope`/`RowScope`/`ColumnScope` containers so parent scope modifiers never leak inward; mark handled key events consumed at the target node so keys never bubble `N×` up ancestor wrappers.
- **Resource & URL Hygiene (§4.3 & §5.3):** Evict GTK `CssProvider`s and GPU textures deterministically outside render passes; reuse shared `URLSession` / `OkHttpClient` instances; enforce `SafeAttributes::sanitizeUrl()` on every `<Link>` click before navigation or external `UriLauncher`.

### B. Immediate-Mode & GPU-Rendered Desktop Toolkits (Dear ImGui, GPUI, Iced, Slint)
- **HiDPI / Retina Vector Typography (§10.5):** Rasterize crisp vector/TTF fonts at `DisplayFramebufferScale` / device pixel ratio — NEVER ship 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults on HiDPI displays. Load a genuine monospace font family for Source Inspectors.
- **Out-of-Pass GPU / Atlas Mutations (§4.3):** Rebuild `ImFontAtlas` and upload/destroy GPU textures strictly outside locked render/frame-recording passes.
- **Desktop OS Chrome & Non-Clobbering Resize (§10.5):** Set `TitlebarOptions.title` / live OS window title on navigation, enforce `window_min_size`, install the native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), call `flushStorage()` + `shutdown()` on last-window-close (zero zombies), wire live OS resize to `setViewport()` + `setClientProfile()` without clobbering user Light/Dark theme, ensure WCAG AA contrast in both Light and Dark themes (banning hardcoded hex colors), and wire native mouse-wheel/trackpad scrolling on every scrollable container.

### C. JVM / Android / Kotlin Toolkits
- **JNI Handle Lifetime Locks (§4.3):** Guard every native `Long` handle with a `ReentrantReadWriteLock` (read lock on API calls, exclusive write lock + zeroing on `destroy()`) to eliminate concurrent use-after-free crashes.
- **Zero `runBlocking` on Main/UI Dispatchers (§4.3 & §8.1):** Run capability hooks (`FILE_PICKER`, `MOTION`, `GEOLOCATION`), network/image/font fetches, and Tier-2 lifecycle disk cache I/O on background dispatchers — blocking `Dispatchers.Main` causes permanent activity-result deadlocks and frame stutters.

### D. Rust & Go Clients (GUI & TUI)
- **Zero Unwind Across FFI / cgo (§4.3):** Wrap EVERY Rust `unsafe extern "C"` callback trampoline in `std::panic::catch_unwind` and EVERY Go `//export` callback trampoline in `defer/recover()`. Restore terminal raw mode via drop guards / panic hooks on TUI.
- **GC-Cycle Teardown (§4.3):** On `Close()` / `shutdown()`, clear all bridge callback hooks (`setDelegate(nil)`, `setCapabilityHook(nil)`, etc.) **before** releasing native handles.
- **Live Capability I/O & Canonical IDs (§8.1–§8.2):** Wire live OS/terminal I/O in production/showcase runners (never `writer == nil` lying `[Copied!]` or `emit_to_stdout: false`), register exact canonical dot-separated IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics` — never `file_picker` / `file-picker`), and render real `<head>` lifecycle VML templates instead of hardcoded fallback cards (§9.3).

### E. Real Multi-Frame Interactive Verification (`SPEC.md` §12.1 Category 11)
- Never rely on hollow tests asserting only `node_count > 0`, `pixels > 1000`, hidden controller fields, or a single `reconcile()`. Drive real multi-frame UI interactions (button clicks mutating rendered widget text, multi-character typing with Backspace/Enter/cursor/IME/`SetControlState` echoes preserving exact native widget identity, wheel scrolling, tab switching, modal open → `Escape` → reopen, lifecycle recovery, live resize updating non-zero `GeometrySnapshot` bounds) and visually inspect real Light & Dark frames.
