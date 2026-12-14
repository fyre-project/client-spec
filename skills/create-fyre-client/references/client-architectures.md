# Reference Fyre Client Architectures (`SPEC.md` v1.2.0)

All **10 existing Fyre clients** prove distinct Conformance Classes (`SPEC.md` §1.2) and implement the strictly unidirectional 4-layer architecture over **`crane-mock` `v0.3.0`** (sharing **`fyre-bridge-rs`** for Rust clients, **`fyre-bridge-cpp`** for C/C++ clients, and **`fyre-tck`** for golden conformance vectors). Study the closest reference client AND the cross-toolkit invariants below before writing code.

---

## 1. Apple Multiplatform (`fyre-swiftui` — Swift 6 / SwiftUI)
- **Conformance Classes & Targets:** GUI Mobile/Desktop, Spatial/XR, TV, Wearable — `ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos` (Apple OS 18–26).
- **Layer 1 Bridge:** SwiftPM `.binaryTarget("CCraneMock")` linking `CraneMock.xcframework` (`crane-mock` `v0.3.0`, zero third-party packages), wired to `crane_mock_host_register_dialect_manifest`, capability/function hooks, and DevTools C ABI.
- **Layer 2 Runtime Patterns:**
  - `@MainActor` + `@Observable` fine-grained reactive `FyreNodeStore` & `FyreNode` with strictly unidirectional event dispatch (SwiftUI `Binding<T>` wrappers read DOM state one-way and dispatch upward DOM events only — zero client-side DOM attribute writeback).
  - Hand-maintained SwiftUI modifiers across `View`, `Text`, `Image`, and `Shape` contexts with 512-entry LRU cache (`modifierGeneration` invalidation), 32 KiB / 128-mod / 64-depth / 1,024-AST DoS caps, and VSS 1.1 §11 context partitioning (`FYRE-MOD-003`).
  - Frozen swipe-back navigation snapshots (16-entry LRU, `@Environment(\.fyreIsFrozenSnapshot)` suppressing stale events with `FYRE-EVT-002`).
  - `CoreText` runtime web font registration (`FyreFontRegistry`, `CRANE_EVENT_FONT_FACE` raw binary `font_bytes`, 16 MiB cap, `FYRE-FONT-002` on WOFF/WOFF2) + `FyreImageLoader` (pre-decode `4096×4096` cap) + pluggable `FyreImageResourceFetcher` / `FyreFontResourceFetcher`.
  - Vision Pro spatial scenes (`<RealityView>`, `<Model3D>`, `.glassEffect()`), Apple TV 10-foot focus cards, Apple Watch compact vertical pages.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `FyreLocation` (`CoreLocation`), `FyreMotion` (`CoreMotion`), `FyreNotifications` (`UserNotifications`) — verified via `otool -L` Release linkage audit + `PrivacyInfo.xcprivacy`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`..`/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh` (`../../crane-mock/dist` + `SHA256SUMS`), `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 2. Android Multi-Device (`fyre-jetpack` — Kotlin / Jetpack Compose)
- **Conformance Classes & Targets:** GUI Mobile/Desktop, Spatial/XR, TV, Wearable — `android`, `android-tv`, `wear-os`, `android-xr`.
- **Layer 1 Bridge:** Pure-Zig JNI (`libcrane_mock.so` in `jniLibs/{arm64-v8a,x86_64}` + desktop JVM `.dylib`/`.so` — zero Android NDK required), including `nativeHostRegisterDialectManifest`, `nativeHostSetCapabilityHook`/`InvokeCapability`, `nativeHostSetNativeFunctionHook`/`InvokeNativeFunction`, and `nativeHostStartDevtools`/`StopDevtools`.
- **Layer 2 Runtime Patterns:**
  - Single normalized dialect `jetpack` (`text/jetpack+vml`, `text/jetpack+vss`, `<!doctype jetpack+vml>`) rendering via Jetpack Compose Material 3.
  - VSS 1.1 §11 separation: extracts Material 3 text/container properties (`fontSize`, `fontWeight`, `containerColor`, `tonalElevation`) alongside ordered Compose `Modifier` chains (`fillMaxWidth()`, `padding()`, `clip()`, `shadow()`, `background()`).
  - Rich `<Text>` via `AnnotatedString`, `FyreFontRegistry` (`Typeface.createFromFile` from raw `font_bytes`), `FyreImageLoader` (`inJustDecodeBounds` pre-decode cap), canonical-origin 4-tier `<head>` lifecycle cache (SHA-256 disk JSON), 16-entry frozen snapshot LRU, and full 23-code `FYRE-*` catalog.
  - Coroutine-driven declarative motion (`<AnimatedBox>`, `<KeyframeAnimator>`, `<PhaseAnimator>`, `<AnimatedCounter>`, `<AnimatedVisibility>`, `<Crossfade>`).
  - Separate Wear OS module (`:app-wear`) + Leanback TV launcher activity & `320×180` TV banner.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `:fyre-location`, `:fyre-motion`, `:fyre-notifications` — verified via `aapt2 dump permissions` Release audit so core AAR/starter APK merges zero dangerous permissions.
- **Layer 4 Showcase & Tooling:** 16 routes, 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 3. Linux / Cross-Platform Desktop (`fyre-qt` — C++20 / Qt 6 Quick QML)
- **Conformance Classes & Targets:** GUI Desktop / Embedded — `omarchy` (Hyprland + Quickshell), `linux` (KDE Plasma 6, GNOME/Wayland), `macos`, `windows`.
- **Layer 1 Bridge:** Shared **`fyre-bridge-cpp`** linking static `libcrane_mock.a` (`v0.3.0`) via CMake (`#include "crane_mock.h"`), full `FYRE_WIRE_V1` codec including `DialectManifest` and DevTools/MCP hooks.
- **Layer 2 Runtime Patterns:**
  - `QObject` / `QAbstractListModel` reactive store driving native Qt Quick / QML scene graph components (`FyreNodeRenderer.qml` + `FyreShowcaseWindow.qml`) with durable unidirectional downward `Binding` sync and upward DOM event dispatch.
  - Compositor-aware RFC 9110 `Accept` parameters (`target=omarchy; compositor=hyprland; theme=tokyo-night; tiling=true`) + live Omarchy theme switcher driving VSS `@media (theme: ...)`.
  - `FyreElementRegistry`, `FyreWindowCoordinator`, `QFontDatabase` remote fonts, `QImageReader::size()` pre-decode-capped async media, and debug-only loopback/Bearer/Origin DevTools/MCP server.
  - Headless `--screenshot --route /path --theme <name> --out file.png` CLI mode for automated visual verification.
- **Layer 3 Privacy-Isolated Opt-In Modules:** `fyre-location`, `fyre-motion`, `fyre-notifications` as independent CMake targets never linked by `fyre-qt`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/desktop-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `Example/FyreStarter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 4. Rust Desktop GUI Clients (`fyre-gtk`, `fyre-iced`, `fyre-gpui` — Rust + `fyre-bridge-rs`)
- **`fyre-gtk` (GTK 4 + Libadwaita):** Retained GTK 4 widget tree keyed by `FyreNodeID` (in-place reconciliation, deterministic `CssProvider` eviction outside render passes, XDG portal capabilities, Wayland/GNOME/Omarchy desktop chrome).
- **`fyre-iced` (Iced GPU Desktop):** Elm-architecture GPU-accelerated desktop renderer (`macos`, `linux`, `windows`) with crisp HiDPI vector typography, virtualized 10k-row scrolling, and non-clobbering live resize.
- **`fyre-gpui` (GPUI GPU Desktop):** High-framerate GPU desktop client (`macos`, `linux`, `windows`) with native `TitlebarOptions.title`, `window_min_size`, native macOS menu bar (`⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), clean quit-on-last-window-close, and dual-theme semantic palette tokens.
- **Shared Layer 1 (`fyre-bridge-rs`):** All Rust clients share `fyre-bridge-rs` over static `libcrane_mock.a` (`v0.3.0`) with `std::panic::catch_unwind` FFI trampolines, `RwLock` handle guards, strict UTF-8 / pre-allocation / 500k-node wire decoding, and `fyre-tck` golden vector verification.

## 5. C++ Immediate-Mode & Embedded Clients (`fyre-dear-imgui`, `fyre-lvgl` — C/C++ + `fyre-bridge-cpp`)
- **`fyre-dear-imgui` (C++20 / Dear ImGui):** Immediate-mode GPU desktop/tools renderer (`macos`, `linux`, `windows`) rasterizing crisp HiDPI TTF fonts at `DisplayFramebufferScale` (zero 1x blurry 13px bitmap defaults) with `ImFontAtlas` & GPU texture rebuilds strictly outside locked render passes.
- **`fyre-lvgl` (C / C++ / LVGL):** Embedded / Kiosk / Automotive / Watch / Desktop-Sim client (`embedded`, `kiosk`, `automotive`, `watch`, `desktop-sim`) with deterministic memory bounds, `<= 1,024 × 1,024` low-memory pre-decode image caps, and rotary-encoder/touch navigation.
- **Shared Layer 1 (`fyre-bridge-cpp`):** Shares `FYRE_WIRE_V1` codecs, `std::shared_mutex` handle guards, and `try/catch` FFI trampolines with `fyre-qt`.

## 6. Rust Terminal UI (`fyre-ratatui` — Rust / Ratatui + Crossterm)
- **Conformance Classes & Targets:** TUI / Terminal (`terminal` — truecolor, narrow split panes `< 90` cols, SSH 256-color, monochrome).
- **Layer 1 Bridge:** Shared **`fyre-bridge-rs`** over static `libcrane_mock.a` (`v0.3.0`, zero crates for markup or styles).
- **Layer 2 Runtime Patterns:**
  - Immediate-mode frame renderer mapping PascalCase VML nodes (`VStack`, `HStack`, `Card`, `Text`, `Button`, `TextInput`, `Checkbox`, `RadioItem`, `Slider`, `Stepper`, `Tabs`, `Table`, `Canvas`, `Sparkline`, `BarChart`, `Gauge`) directly into Ratatui `Rect`s & `Widget`s with 10k-row virtualized list/table support.
  - Terminal-specific `Accept` & `@media` parameters: `cols`, `rows`, `color-depth=truecolor|256|ansi16|mono`, `unicode`, `mouse`.
  - Panic + `Result` fault isolation (`std::panic::catch_unwind` -> `FYRE-VIEW-001`), `SafeAttributes` (`FYRE-ATTR-001`), context-restricted custom modifiers (`FYRE-MOD-003`), live terminal escape capabilities (OSC 52 clipboard, BEL haptics, OSC 9/99 notifications, interactive TUI `pick` modal — `"list"` forbidden), half-block `▀`/`▄` truecolor images + ASCII fallback, and hardened loopback/Bearer/Origin DevTools/MCP server.
  - Adaptive shell: full sidebar at `>= 90` cols, compact top navigation strip at `< 90` cols, full SGR mouse click + scroll wheel hit-testing.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/terminal-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `examples/fyre_starter.rs`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

## 7. Go Terminal UI (`fyre-bubbletea` — Go / Bubble Tea v2 + Lip Gloss v2)
- **Conformance Classes & Targets:** TUI / Terminal (`terminal` — truecolor, narrow panes, SSH 256-color, monochrome).
- **Layer 1 Bridge:** Static `libcrane_mock.a` (`v0.3.0`) via Go `cgo` (`#include "crane_mock.h"`).
- **Layer 2 Runtime Patterns:**
  - Elm-architecture `Model`/`Update`/`View` loop (`charm.land/bubbletea/v2`) with `MouseModeCellMotion` and exact 1-cell-accurate `HitRect` registry + live `GeometrySnapshot` cell updates + 10k-row virtualized lists/tables.
  - Boot-frozen `DialectManifest` registration, `RegisterElement` / `RegisterModifier` / `RegisterFunction` / `RegisterCapability` (OSC 52 clipboard, BEL haptics, OSC 9/99 notifications, interactive TUI `pick` file selector), 16-entry LRU frozen snapshots (`FYRE-EVT-002`), canonical-origin SHA-256 Tier-2 lifecycle disk cache, and hardened loopback/Bearer/Origin DevTools + MCP JSON-RPC server.
  - Strictly `-race` clean under `go test -race ./...`.
- **Layer 4 Showcase & Tooling:** 16 routes (`/counter`, `/terminal-native`, `/vss`, ... `/benchmark`), 3-tab syntax-highlighted Source Inspector + Copy button, `examples/fyre-starter`, `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`.

---

## 8. Cross-Toolkit Pitfalls & Mandatory Engineering Invariants (`SPEC.md` v1.2.0)

When architecting any new Fyre client (retained widget tree, declarative scene graph, immediate-mode GPU, embedded, or TUI), design these patterns into Layer 1 & Layer 2 from day one:

### A. Retained & Declarative Widget Toolkits (SwiftUI, Compose, Qt Quick / QML, GTK 4, WinUI 3, Flutter)
- **Strictly Unidirectional Data Flow (§7.4):** Never implement two-way client-side data binding or optimistic DOM attribute writeback. Downward reads use `RenderCommit` & one-way `attr(...)`; upward interactions dispatch standard DOM events (`EditControl` / `CustomEvent`) ONLY.
- **In-Place `FyreNodeID` Reconciliation (§4.1 & §4.4):** Never tear down and rebuild the native widget tree on incremental commits (`!documentReset`), `Hover`/`Focus`/`Key` events, or Source Inspector tab switches. Never call `navigate()` / full `ResetDocument` on form edits.
- **`FyreTextDraftState` & `edit_revision` Editing Guard (§4.4):** Track monotonic `local_edit_revision`, UTF-16 selection offsets, and IME composition (`0..3`) per text node so `acknowledged_edit_revision == 0` applies authoritative overrides immediately, stale echoes `< local_edit_revision` are ignored, matching acknowledged echoes preserve cursor/IME, and pure cursor movement never emits `EditControl`.
- **Durable Unidirectional Property Sync (§4.4):** On QML/retained toolkits, use `Binding` / `onIncomingChanged` guards for downward sync paired with upward event dispatch — never overwrite `checked:`, `value:`, or `visible:` imperatively (which permanently breaks downward sync after the first interaction or `Escape` dismissal).
- **1:1 Parser↔Renderer Style Keys & `@supports` Truth (§3.4 & §6.4):** Never emit parsed modifier keys (e.g., C++ `ModifierParser` maps) that the renderer (e.g., QML `FyreNodeRenderer`) does not read, and never return `true` from `crane_supports_probe_fn` for unimplemented/stubbed modifiers.
- **Scoped Layout Isolation & Exact Key Consumption (§4.4):** Isolate nested `BoxScope`/`RowScope`/`ColumnScope` containers so parent scope modifiers never leak inward; mark handled key events consumed at the target node so keys never bubble `N×` up ancestor wrappers.
- **Resource, Pre-Decode Image & URL Hygiene (§4.3, §5.3, §10.2):** Evict GTK `CssProvider`s and GPU textures deterministically outside render passes; reuse shared `URLSession` / `OkHttpClient` instances; enforce pre-decode `4096×4096` image header caps before bitmap allocation; enforce strict per-context `SafeAttributes::sanitizeUrl()` on every `<Link>`, `<AsyncImage>`, `<FontFace>`, and `fyre.share` URL.

### B. Immediate-Mode & GPU-Rendered Desktop Toolkits (Dear ImGui, GPUI, Iced, Slint)
- **HiDPI / Retina Vector Typography (§10.5):** Rasterize crisp vector/TTF fonts at `DisplayFramebufferScale` / device pixel ratio — NEVER ship 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults on HiDPI displays. Load a genuine monospace font family for Source Inspectors.
- **Out-of-Pass GPU / Atlas Mutations (§4.3):** Rebuild `ImFontAtlas` and upload/destroy GPU textures strictly outside locked render/frame-recording passes.
- **Desktop OS Chrome & Non-Clobbering Resize (§10.5):** Set `TitlebarOptions.title` / live OS window title on navigation, enforce `window_min_size`, install the native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), call `flushStorage()` + `shutdown()` on last-window-close (zero zombies), wire live OS resize to `setViewport()` + `setClientProfile()` without clobbering user Light/Dark theme, ensure WCAG AA contrast in both Light and Dark themes (banning hardcoded hex colors), virtualize 10k-row lists/tables, and wire native mouse-wheel/trackpad scrolling on every scrollable container.

### C. JVM / Android / Kotlin Toolkits
- **JNI Handle Lifetime Locks (§4.3):** Guard every native `Long` handle with a `ReentrantReadWriteLock` (read lock on API calls, exclusive write lock + zeroing on `destroy()`) to eliminate concurrent use-after-free crashes.
- **Zero `runBlocking` on Main/UI Dispatchers (§4.3 & §8.1):** Run capability hooks (`FILE_PICKER`, `MOTION`, `GEOLOCATION`), network/image/font fetches, and Tier-2 lifecycle disk cache I/O on background dispatchers — blocking `Dispatchers.Main` causes permanent activity-result deadlocks and frame stutters.

### D. Rust, C++ & Go Clients (GUI, Embedded & TUI)
- **Reuse Shared Bridges (`fyre-bridge-rs` / `fyre-bridge-cpp`):** Reuse shared wire codecs, `catch_unwind` / `try/catch` trampolines, and `RwLock` / `shared_mutex` handle guards rather than duplicating Layer 1.
- **Zero Unwind Across FFI / cgo (§4.3):** Wrap EVERY Rust `unsafe extern "C"` callback trampoline in `std::panic::catch_unwind` and EVERY Go `//export` callback trampoline in `defer/recover()`. Restore terminal raw mode via drop guards / panic hooks on TUI.
- **GC-Cycle Teardown (§4.3):** On `Close()` / `shutdown()`, clear all bridge callback hooks (`setDelegate(nil)`, `setCapabilityHook(nil)`, etc.) **before** releasing native handles.
- **Live Capability I/O & Locked §8.2 JSON Schemas (§8.1–§8.2):** Wire live OS/terminal I/O in production/showcase runners, register exact canonical dot-separated IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`), forbid `filePicker` `"list"`, forbid fake geolocation/motion readings, and render real canonical-origin `<head>` lifecycle VML templates instead of hardcoded fallback cards (§9.3).

### E. Real Multi-Frame Interactive Verification (`SPEC.md` §12.1 Category 11 & `fyre-tck`)
- Never rely on hollow tests asserting only `node_count > 0`, `pixels > 1000`, hidden controller fields, or a single `reconcile()`. Drive real multi-frame UI interactions (button clicks mutating rendered widget text, multi-character typing with Backspace/Enter/UTF-16 cursor/IME/`SetControlState` echoes preserving exact native widget identity, wheel scrolling & 10k-row virtualization, tab switching, strictly unidirectional modal open → `dismiss`/`close` event → commit → reopen, canonical-origin lifecycle recovery, live resize updating non-zero `GeometrySnapshot` bounds) and visually inspect real Light & Dark frames.
