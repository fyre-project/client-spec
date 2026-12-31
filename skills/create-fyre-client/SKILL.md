---
name: create-fyre-client
description: Interactive blueprint and specification skill for creating a brand-new Fyre native UI client (e.g., WinUI 3, Slint, Flutter, AppKit, UIKit) backed by VML, VSS, client-spec, and the shared Zig crane-mock engine. Use when the user asks to create, scaffold, design, or build a new Fyre client for any UI framework, OS, or device family.
---

# Create a New Fyre Client

Build a complete, spec-conformant **Fyre** native UI client for any target UI framework and device family — grounded in the definitive **[Fyre Client Specification (`SPEC.md`)](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)**, **[VML](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)**, **[VSS](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md)**, the shared Zig **[`crane-mock`](https://github.com/fyre-project/crane-mock)** engine, **[Crane](https://github.com/crane-casa/crane)**, **[`fyre-brand`](https://github.com/fyre-project/fyre-brand)**, shared bridges (**`fyre-bridge-rs`**, **`fyre-bridge-cpp`**) & **`fyre-tck`**, and all **10 existing Fyre clients**: `fyre-swiftui`, `fyre-jetpack`, `fyre-qt`, `fyre-gtk`, `fyre-iced`, `fyre-gpui`, `fyre-dear-imgui`, `fyre-lvgl`, `fyre-ratatui`, and `fyre-bubbletea`.

> [!IMPORTANT]
> **Always start with Step 0 (Interactive Discovery).** Do NOT guess dialect names, target device families, opt-in privacy modules, packaging formats, or toolkit idioms — interview the user first using concise, structured questions.

---

## Step 0: Interactive Discovery Interview

Read [`references/discovery-interview.md`](./references/discovery-interview.md) and ask the user **focused, grouped questions** (1–3 high-signal questions at a time — never dump 20 questions at once!) to lock down:

1. **UI Framework & Host Language:** Target toolkit & exact version (e.g., WinUI 3 / C# or C++, GTK 4 + Libadwaita / Rust or C, Slint / Rust, Iced / Rust, Flutter / Dart), minimum SDK/OS versions.
2. **Canonical Dialect Name (Normalized — `SPEC.md` §2):** Agree on **ONE** lowercase `<dialect>` token used everywhere (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`, `DialectManifest.dialect = "<dialect>"`).
3. **Conformance Class & Target Device Families (`SPEC.md` §1.2–§1.3):** GUI Mobile/Desktop, Spatial/XR, TV/Wearable, Embedded/Kiosk, or TUI/Terminal? Pick from the **19 canonical `target` tokens** (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`, `android`, `android-tv`, `wear-os`, `android-xr`, `linux`, `omarchy`, `windows`, `kiosk`, `automotive`, `watch`, `embedded`, `desktop-sim`, `terminal`), confirm which platform-specific `Accept` parameters appear in `/device-native` (or `/desktop-native` / `/terminal-native`), and list primitives genuinely absent under the Unsupported-Feature Skip Rule.
4. **Input Modalities & Interaction Model:** Pointer/mouse (click, hover, scroll wheel, context menus), touch/gestures, keyboard/shortcuts, focus-ring/D-pad, rotary crown, gamepad, stylus, or spatial gaze/pinch? Confirm strictly unidirectional event dispatch (no two-way client-side binding).
5. **Native Styling & Modifier Idiom (`SPEC.md` §6):** How do developers naturally style views in this toolkit? Confirm any VSS §11 post-processing needs (separating text/image/shape/container modifiers from generic layout modifiers).
6. **Capabilities, Privacy Isolation & Media (`SPEC.md` §8 & §10):** Built-in privacy-safe capabilities (`fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`) vs. mandatory separate Layer-3 opt-in privacy modules (`fyre-location`, `fyre-motion`, `fyre-notifications`) conforming to the locked §8.2 JSON schemas, plus remote fonts (`@font-face`/`<FontFace>`) and async images (`<AsyncImage>` with pre-decode `4096×4096` bounds).
7. **Distribution & Repository Target:** Local project path (`~/projects/fyre/fyre-<dialect>`), build system, shared bridge reuse (`fyre-bridge-rs` / `fyre-bridge-cpp`), `Example/FyreStarter` layout, and whether to publish to `fyre-project/fyre-<dialect>`.

Wait for the user's answers and summarize the agreed **Client Blueprint** before creating files!

---

## Step 1: Fetch Authoritative Specs & `crane-mock` Assets

Before writing code, consult the canonical sources (and check local sibling repos in `~/projects/` if present):

1. **Core Specifications:**
   - `client-spec/SPEC.md` — normative 4-layer architecture (§1), dialect normalization & 19 canonical targets (§2), boot-frozen Crane `DialectManifest` & 9 exact lowercase reserved envelope tags (§3), strictly unidirectional wire protocol (`FYRE_WIRE_V2` `02 52 59 46`, 7 `InputEvent`s `0..6`, `edit_revision` reconciliation), FFI/resource safety & incremental reconciliation (§4), VML/VSS boundaries & `@supports` truth (§5–§6), extensibility & strict unidirectional data flow (§7), locked 7-capability JSON schemas & privacy isolation (§8), navigation & canonical-origin 4-tier lifecycle templates (§9), pre-decode-capped media, 10k-row virtualization, 14 standard WAI-ARIA attributes & Native OS/Display Craft (§10), 28-code `FYRE-*` diagnostics & hardened loopback/Bearer/Origin DevTools/MCP (§11), 11-category multi-frame interactive conformance suite (`fyre-tck`) & a realistic showcase app (§12).
   - `fyre-project/vml-spec/SPEC.md` — VML Core, strictly unidirectional DOM model, 9 exact reserved envelope tags, strict booleans, 9 `attr()` types, lifecycle/PWA contracts.
   - `fyre-project/vss-spec/SPEC.md` — VSS Core cascade, 9 `attr()` types, expanded `@media` (`target`, `dynamic-type`, `theme`, `compositor`, `cols`, `rows`), `@supports` separation, and §11 dialect contracts.
2. **Shared Zig Mock Crane Engine (`fyre-project/crane-mock`), Shared Bridges & TCK:**
   - Read [`references/crane-mock-ffi-guide.md`](./references/crane-mock-ffi-guide.md) and `crane-mock/include/crane_mock.h`.
   - Prefer shared Layer-1 bridges when available: **`fyre-bridge-rs`** for Rust clients (`fyre-gtk`, `fyre-iced`, `fyre-gpui`, `fyre-ratatui`, Slint, etc.) and **`fyre-bridge-cpp`** for C/C++ clients (`fyre-qt`, `fyre-dear-imgui`, `fyre-lvgl`, etc.), and validate against **`fyre-tck`** golden wire vectors & conformance suites.
   - Select the pre-built artifact from `../../crane-mock/dist/` (or `../crane-mock/dist/` / GitHub Release) and verify against **`SHA256SUMS`**:
     - Apple platforms: `dist/apple/CraneMock.xcframework`
     - Android / JVM: `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/<host>/libcrane_mock.*` (pure-Zig JNI, zero Android NDK!)
     - Desktop / TUI / C / C++ / Rust / Go / C# / Dart: `dist/native/<platform>/libcrane_mock.a` (or `.dylib`/`.so`/`.dll` built via `zig build dylib -Dtarget=... -Doptimize=ReleaseSafe -Dstrip=true`)
   - Ship `scripts/sync-crane-mock.sh` copying from `../../crane-mock/dist` (with fallback to `../crane-mock/dist` / GitHub Releases) and verifying `SHA256SUMS` checksums before installation.
3. **Brand Assets (`fyre-project/fyre-brand`):**
   - Adaptive dark/light lockup `<picture>` header for `README.md`.
   - Canonical Faceted Glass Planes icons/banners matching the target OS format.

---

## Step 2: Scaffold 4-Layer Repository & Thin `fyre-bridge` Adapter (`SPEC.md` §1, §3, §4)

Consult [`references/client-architectures.md`](./references/client-architectures.md) to pick the cleanest modular 4-layer layout for the host language:

```text
fyre-<dialect>/
├── README.md                          # Adaptive Fyre lockup, quick start, specs & runner commands
├── scripts/
│   ├── sync-crane-mock.sh             # Syncs libcrane_mock from ../../crane-mock/dist + SHA256SUMS check
│   ├── run-showcase.sh                # One-command build, test, & multi-device/route launcher
│   └── benchmark.sh                   # Reproducible headless Release benchmark suite
├── <bridge-module>/                   # Layer 1: Thin FFI/JNI wrapper (or reuse fyre-bridge-rs / fyre-bridge-cpp)
├── <runtime-module>/                  # Layer 2: FyreEngine, Store, Registry, Modifiers, Lifecycle, A11y
├── fyre-location/                     # Layer 3 (GUI opt-in): fyre.geolocation (NEVER linked by Layer 2)
├── fyre-motion/                       # Layer 3 (GUI opt-in): fyre.motion (NEVER linked by Layer 2)
├── fyre-notifications/                # Layer 3 (GUI opt-in): fyre.notifications (NEVER linked by Layer 2)
├── <showcase-module>/                 # Layer 4: a realistic app, its VSS looks, 3-tab Source Inspector
├── <app-or-cmd>/                      # Layer 4: Showcase launcher supporting `--route /path`
└── Example/FyreStarter/               # Layer 4: Minimal starter app (or examples/fyre_starter.*)
```

In `<bridge-module>` (or by depending on `fyre-bridge-rs` / `fyre-bridge-cpp`, `SPEC.md` §3.4 & §4):
- **NEVER hand-write VML parsing, VSS Core parsing/cascading, RFC 9110 Accept parsing, `GeometrySnapshot`, or MockHost logic.**
- Implement the deterministic **`FYRE_WIRE_V2`** (`0x46595202`, on-wire little-endian bytes **`02 52 59 46`**) binary encoder/decoder (iterative `SubtreeNode` safe to 2,000+ depth, DAG/duplicate-ID check, pre-allocation remaining-byte bounds check, commit-wide `<= 500,000` aggregate node cap, strict UTF-8 validation on all `str` fields, exact-consumption trailing-byte rejection, lossless `u64`/`f64`, zero external deps) including **`DialectManifest`**, **`ElementDefinitionSpec`**, **`RenderOp.SetControlState`** (`acknowledged_edit_revision`), **7 `InputEvent`s (`0..6`; `tag = 7` removed and rejected)**, **`CRANE_EVENT_FONT_FACE`** (`node_id` + raw `opt_bytes`), physical **`CSSEnv`** (`top`/`right`/`bottom`/`left`/`keyboard_height`), **`DevToolsOptions`**, and **`DevToolsInfo`**.
- Wire `crane_mock_host_register_dialect_manifest`, `crane_mock_host_set_sites`, `crane_mock_host_respond_call` (with `emit_call` / `set_call_hook` in tests), `crane_mock_host_start_devtools` / `stop_devtools`, and queries `CRANE_QUERY_DIALECT_MANIFEST (14)` & `CRANE_QUERY_DEVTOOLS_INFO (15)`.
- Always free owned buffers via `crane_bytes_free` and allocate hook return buffers via `crane_alloc_bytes`.
- **Cross-Boundary FFI, Threading & Handle Safety (`SPEC.md` §4.3):**
  - Wrap **every** Rust `unsafe extern "C"` trampoline in `std::panic::catch_unwind`, every Go `//export` trampoline in `defer/recover()`, every C++ callback in `try/catch`, and clear JNI exceptions — **zero unwind across FFI/cgo**.
  - Guard every native FFI/JNI/cgo handle with a lifecycle read/write lock against concurrent `destroy()` use-after-free, and clear all engine callback hooks (`setDelegate(null)`, `setInputHook(null)`, etc.) on `Close()`/`shutdown()` **before** releasing the handle to break GC cycles.
  - Execute capability hooks, network/font/image fetches, and Tier-2 disk I/O strictly **off the UI/render/Main thread** — NEVER call `runBlocking` on a Main/UI dispatcher.

---

## Step 3: Build the Native Runtime (`fyre-<dialect>`) & Opt-In Capabilities (`SPEC.md` §3–§11)

Implement every normative runtime component:

1. **Boot-Frozen Truthful `DialectManifest` Registration vs. Runtime Capabilities (`SPEC.md` §3):**
   - Register all built-in and custom elements, modifiers, and native functions before `engine.start()`, and publish the immutable boot-time `DialectManifest` (`elements`, `modifiers`, `native_functions` frozen for the engine lifetime) before creating or navigating tabs. Runtime capability provider availability (`registerCapabilityID`/`unregisterCapabilityID`) and OS permission status remain dynamically observable after `start()`.
   - **1:1 Manifest Truth Rule (§3.4):** Every registered element, modifier, and advertised capability MUST genuinely render/execute on the target toolkit — ban unimplemented stubs, silent parser↔renderer key drift (e.g., C++↔QML), and ghost modifiers. If unimplemented, omit it from `DialectManifest` and return `false` from `@supports`.
   - Enforce the Case-Sensitivity Rule: reject ONLY the **9 exact lowercase envelope tags** (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template`) via exact byte equality (`std.mem.eql`, NEVER case-insensitive -> `FYRE-TAG-004`); accept PascalCase `<Link>`, `<Title>`, and `<Template>` as valid dialect elements.
2. **Strictly Unidirectional Data Flow, `FyreNodeStore` & Incremental Reconciliation (`SPEC.md` §4.1, §4.4 & §7.4):**
   - **Two-Way Client-Side Data Binding Is FORBIDDEN:** State flows strictly **downward** via `RenderCommit` and one-way same-element `attr(name [type(<type>)][, fallback])` reads; user interactions flow strictly **upward** via standard DOM events (`input`, `change`, `dismiss`/`close`, `activate`, `submit`) using `InputEvent.EditControl` (`tag = 1`) or `InputEvent.CustomEvent` (`tag = 6`). Native toolkit APIs that take a framework binding (e.g., SwiftUI `Binding<Bool>` on `.sheet(isPresented:)`) MUST wrap it in a one-way adapter whose setter ONLY dispatches upward DOM events and NEVER mutates DOM attributes directly.
   - Apply all 14 `RenderOp`s atomically (`sequence == 0` rejected, `u64::MAX -> 1` wraparound, sequence-gap `FYRE-BRIDGE-001` -> automatic `requestResync`), iterative DFS teardown (depth >= 2,000), `handleMemoryPressure` + `shrinkIfNeeded()`, and `flushStorage()`.
   - **In-Place Reconciliation:** Key native widgets by `FyreNodeID` and NEVER tear down the native widget tree on incremental commits (`!documentReset`), raw `Hover`/`Focus`/`Key` events, or Source Inspector tab switches. NEVER call `navigate()` / full `ResetDocument` on form control edits.
   - **Typing / Cursor / IME Preservation (`FyreTextDraftState` & `edit_revision`):** Attach monotonic per-node `edit_revision` to `EditControl`, track UTF-16 code-unit `selection_start`/`selection_end` and IME phases (`0=start, 1=update, 2=end, 3=cancel`), apply `SetControlState` immediately when `acknowledged_edit_revision == 0` (authoritative override), ignore stale echoes `< local_edit_revision`, preserve cursor/IME on matching acknowledged echoes, and never emit `EditControl` on pure cursor movement.
   - **Durable Unidirectional Property Sync, Scoped Layout & Key Consumption:** On retained toolkits, use durable declarative downward bindings (e.g., QML `Binding` / `onIncomingChanged`, never imperative overwrite of `checked:`/`value:`/`visible:` that bricks controls or popups after first interaction/Escape) paired with upward event dispatch; isolate nested layout scopes (`BoxScope`/`RowScope`/`ColumnScope`); consume handled key events cleanly (preventing `N×` ancestor bubbling).
3. **`FyreElementRegistry` & Extensibility (`SPEC.md` §5 & §7):**
   - Exact case-sensitive PascalCase tags with `FYRE-TAG-001`, O(1) case-insensitive typo hint `FYRE-TAG-002`, missing-slot `FYRE-TAG-003`, reserved-envelope-tag collision `FYRE-TAG-004`, fault-isolated view builders (`FYRE-VIEW-001`), structural constraint warnings (`FYRE-VIEW-002`), `SafeAttributes` (`FYRE-ATTR-001` — strict per-context URL allowlists rejecting `file://`, `javascript:`, `vbscript:`, `intent://`, `data:text/html`, `\r\n\0`, `//`, `..`/`%2e`, unsanitized extensions, enforced on every `<Link>` click; strict presence vs. explicit booleans), and public registration APIs for custom views, custom modifiers (LIFO + `modifierGeneration` LRU invalidation), custom stylesheets, one-way `attr()` (9 types), `CustomEvent` (`FYRE-EVT-001`), and `NativeFunction`.
4. **Native `ModifierParser` & Truthful `@supports` Probe (`SPEC.md` §6):**
   - Zero-dependency lexer/parser + 512-entry LRU cache + hard security budgets (`32 KiB`, `128` mods, `64` depth, `1,024` AST nodes, `32` issues -> `FYRE-MOD-004`, also rejecting disallowed `$`-prefixed two-way binding syntax), VSS §11 context partitioning (`FYRE-MOD-003`), and lock-free `crane_supports_probe_fn` returning `true` ONLY for modifiers genuinely applied visually/behaviorally by the renderer.
5. **Live Capabilities (Locked §8.2 JSON Schemas) & Privacy Isolation (`SPEC.md` §8):**
   - Built-in privacy-safe capabilities wired to **real OS/terminal I/O** in live apps using **exact canonical dot-separated IDs** (`fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`) in Layer 2 + separate opt-in Layer-3 modules (`fyre.geolocation`, `fyre.motion`, `fyre.notifications`) on GUI platforms + images, fonts, 3D models and videos through `load_resource`, executed off-UI-thread (zero `runBlocking` on Main).
   - Enforce ALL security prohibitions: NO arbitrary directory `"list"` method on `fyre.filePicker` (`pick` only); strict `http`/`https` allowlist (`file://` forbidden) on `fyre.share`; ZERO hardcoded fake coordinates or sensor vectors on `fyre.geolocation` / `fyre.motion` (return `{"error": "unavailable"}` or `{"error": "permission_denied"}`; finite numbers only).
6. **Navigation, Dialogs & Canonical-Origin 4-Tier `<head>` Lifecycle (`SPEC.md` §9):**
   - `NavigationCoordinator`, `goHistory` clamped `±1024`, distinct `sheet` vs `fullScreenCover`, covered pages that keep their views and send nothing (`FYRE-EVT-002`; the last 16), a page that stays until the engine has asked it and the user (§9.5), files from a server, which the engine writes to the disk and the client gives to the user (§9.6), FIFO `pendingDialogs`, deep-link sanitization, 64 KiB `FyreRestorableSessionState`, and 4-tier lifecycle cascade strictly partitioned by **canonical origin (`scheme://host[:port]`)** for **BOTH Tier 1 (live in-memory) AND Tier 2 (async off-UI SHA-256 disk JSON cache, `schemaVersion = 1`, `<= 128 KiB/origin`, `<= 32` origins LRU)** so origin transitions never bleed prior UI.
   - **Real Lifecycle Template Rendering Rule (§9.3):** Render Tiers 1–3 `<head>` lifecycle VML templates through the client's real VML/VSS renderer — NEVER discard parsed templates to render hardcoded fallback cards.
7. **Media, Fonts, Virtualization, Native OS/Display Craft, WAI-ARIA, Diagnostics & Hardened DevTools/MCP (`SPEC.md` §10–§11):**
   - Remote fonts (`CRANE_EVENT_FONT_FACE` `node_id` + raw binary `font_bytes`, `16 MiB` cap, `FYRE-FONT-001`/`002`, magic-byte extension sanitization, TUI skip rule), async images (**pre-decode `<= 4,096 × 4,096` header cap** before bitmap allocation; `<= 1,024 × 1,024` on watch/embedded; TUI half-block `▀`/`▄`), deterministic GPU texture / `CssProvider` / `ImFontAtlas` eviction outside locked render passes, **10,000-row list/table virtualization** (desktop/mobile/TUI), reduced-motion sync, all **14 standard WAI-ARIA attributes** (`role` + 13 `aria-*`, zero invented attributes), focus sync, live `GeometrySnapshot`, all **28 `FYRE-*` diagnostic codes** with 1,024-key dedup ring, and **hardened Debug-only DevTools/MCP** (stripped from Release builds, loopback `127.0.0.1`/`[::1]` only, 256-bit cryptographically random Bearer token, strict cross-origin `Origin` header rejection with `403`).
   - **Native OS & Display Craft (§10.5):** Proper desktop window titlebar (`TitlebarOptions.title` updated on navigation), `window_min_size`, native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), clean quit-on-last-window-close (`flushStorage()` + `shutdown()`, zero zombies); crisp HiDPI/Retina vector/TTF fonts scaled for `DisplayFramebufferScale` (forbidding 1x bitmap / unscaled 13px defaults) + true monospace Source Inspector; live resize wired to `setViewport()` + `setClientProfile()` without clobbering user Light/Dark theme; concrete `light`/`dark` `color-scheme` on `Accept`; WCAG AA contrast in BOTH Light & Dark themes (banning hardcoded hex colors on themed cards/text); working mouse-wheel/trackpad scrolling on every scrollable container.

---

## Step 4: Build the Showcase App, Starter App & Benchmark Script (`SPEC.md` §12.2)

Consult [`references/showcase-matrix.md`](./references/showcase-matrix.md) and implement:

1. **One Realistic App, Not a Gallery (`SPEC.md` §12.2):** An app that somebody could really use, such as **Slate**, the film studio app of `fyre-swiftui`. Every feature stands where a user needs it. No counters, no lists of controls, no buttons that simulate a fault, no words of developers on the screens. Agree on the app with the user before you build it. It is driven end-to-end by `crane-mock` (never hardcoded native mock views); forms use strictly unidirectional incremental `EditControl`, never `navigate()` / `ResetDocument`, and a `<WebForm>` that sends its values; one list has 10,000 virtualized rows; the states offline, connecting and error come from real `<head>` VML templates.
2. **Screens That Fit Each Device:** Routes read the real RFC 9110 `Accept: text/<dialect>+vml; ...` header (canonical 19 `target` tokens, concrete `light`/`dark` `color-scheme`) and answer with the layout, navigation and input that belong to that form factor.
3. **Several Looks on the Same VML:** One look is the stock appearance of the platform. The others are dramatic, through external `text/<dialect>+vss` + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`), `@font-face`, truthful `@supports` probes and one-way `attr()`. The elements of the page do not change with the look.
4. **Live 3-Tab Monospace Syntax-Highlighted Source Inspector + Live Copy Button:** Inspects live `VML`, `<dialect>.vss`, and `tokens.vss` in a true monospace font with wheel scrolling, zero document teardown on tab switch, and real `fyre.clipboard` OS/terminal I/O.
5. **Native OS & Dual-Theme Craft (`SPEC.md` §10.5):** Desktop titlebar, `window_min_size`, native macOS menu bar & shortcuts, clean quit-on-last-window-close, crisp HiDPI fonts, non-clobbering live resize, WCAG AA Light & Dark contrast, and working wheel/trackpad scrolling on every scrollable container.
6. **Minimal Starter App (`Example/FyreStarter` / `examples/fyre_starter.*`):** ~50–150 line standalone starter proving clean Layer-2-only linkage.
7. **CLI Deep-Link (`--route /path`), `scripts/sync-crane-mock.sh` (`../../crane-mock/dist` + `SHA256SUMS`), `scripts/run-showcase.sh`, and `scripts/benchmark.sh`.**

---

## Step 5: Verify, Harden & Publish (`SPEC.md` §11.4 & §12.1)

Walk every item in [`references/conformance-checklist.md`](./references/conformance-checklist.md):

1. **11-Category Automated Conformance Suite (`fyre-tck`, Zero Hollow Tests!):** Wire parity (magic `02 52 59 46`, 7 `InputEvent`s `0..6` + `tag=7` rejected, `edit_revision`/`acknowledged_edit_revision`, UTF-16 selection, raw `font_bytes` + `node_id`, physical `CSSEnv`, pre-allocation/500k-node/strict-UTF-8/exact-consumption), boot-frozen `DialectManifest` round-trip & 9 exact lowercase reserved tags (`FYRE-TAG-004`) vs `<Link>`/`<Title>`, locked 7-capability JSON schemas & function hooks, 2,000-depth stack safety + DAG rejection, adversarial URL/image-bomb/modifier fuzzing, truthful VSS, canonical-origin 4-tier lifecycle + async disk cache, navigation/dialogs/deep links, zero-diagnostic sweep of the showcase app + 10k-row virtualization, race/FFI-safety/DevTools-hardening/resource-hygiene checks, AND **Category 11: Real Multi-Frame Interactive UI Verification** — explicitly forbidding hollow tests that only assert `node_count > 0`, `pixels > 1000`, hidden controller fields, or a single `reconcile()` pass! Prove real UI click mutations on rendered widgets, multi-char typing (Backspace/Enter/UTF-16 cursor/IME/`SetControlState` echoes + preserved native widget identity with zero teardown), wheel scroll, tab switch, unidirectional modal open → `dismiss` event → commit → reopen, lifecycle overlay recovery, and live resize updating non-zero `GeometrySnapshot` bounds.
2. **Mandatory Release Hardening Gates:** Zero compiler warnings, zero linter warnings, zero DEBUG/DevTools/MCP symbol leaks in Release builds (plus Debug loopback/256-bit Bearer/`Origin` 403 tests), and build-time Privacy Isolation Audit (`otool -L` / `aapt2 dump permissions` / CMake link check).
3. **Dual-Theme Visual Verification:** Launch the real showcase app (or capture real rendered screenshots/frames) and inspect **BOTH Light and Dark themes** with eyes for layout clipping, WCAG AA contrast, crisp HiDPI typography, true monospace Source Inspector, controls, VSS theming, and branding.
4. **Git, License & Docs:** Standard MIT `LICENSE` file (`Copyright (c) 2026 Brian Cardarella`), clean `README.md` with adaptive Fyre lockup header, quick start, runner & benchmark commands, and links to `SPEC.md`, `vml-spec`, `vss-spec`, `crane-mock`, and [`crane-casa/crane`](https://github.com/crane-casa/crane).
