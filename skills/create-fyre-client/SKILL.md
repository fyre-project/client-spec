---
name: create-fyre-client
description: Interactive blueprint and specification skill for creating a brand-new Fyre native UI client (e.g., WinUI 3, GTK 4, Slint, Iced, Flutter, LVGL, Dear ImGui) backed by VML 2.0, VSS 1.0, and the shared Zig crane-mock engine. Use when the user asks to create, scaffold, design, or build a new Fyre client for any UI framework, OS, or device family.
---

# Create a New Fyre Client

Build a complete, spec-conformant **Fyre** native UI client for any target UI framework and device family — grounded in the definitive **[Fyre Client Specification (`SPEC.md` v1.0.0)](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)**, **[VML 2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)**, **[VSS 1.0](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md)**, the shared Zig **[`crane-mock` `v0.2.0`](https://github.com/fyre-project/crane-mock)** engine, **[`fyre-brand`](https://github.com/fyre-project/fyre-brand)**, and all 5 reference Fyre clients (`fyre-swiftui`, `fyre-jetpack`, `fyre-qt`, `fyre-ratatui`, `fyre-bubbletea`).

> [!IMPORTANT]
> **Always start with Step 0 (Interactive Discovery).** Do NOT guess dialect names, target device families, opt-in privacy modules, packaging formats, or toolkit idioms — interview the user first using concise, structured questions.

---

## Step 0: Interactive Discovery Interview

Read [`references/discovery-interview.md`](./references/discovery-interview.md) and ask the user **focused, grouped questions** (1–3 high-signal questions at a time — never dump 20 questions at once!) to lock down:

1. **UI Framework & Host Language:** Target toolkit & exact version (e.g., WinUI 3 / C# or C++, GTK 4 + Libadwaita / Rust or C, Slint / Rust, Iced / Rust, Flutter / Dart), minimum SDK/OS versions.
2. **Canonical Dialect Name (Normalized — `SPEC.md` §2):** Agree on **ONE** lowercase `<dialect>` token used everywhere (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`, `DialectManifest.dialect = "<dialect>"`).
3. **Conformance Class & Target Device Families (`SPEC.md` §1.2–§1.3):** GUI Mobile/Desktop, Spatial/XR, TV/Wearable, or TUI/Terminal? Which platform-specific `Accept` parameters and views should appear in `/device-native` (or `/desktop-native` / `/terminal-native`), and which primitives are genuinely absent under the Unsupported-Feature Skip Rule?
4. **Input Modalities & Interaction Model:** Pointer/mouse (click, hover, scroll wheel, context menus), touch/gestures, keyboard/shortcuts, focus-ring/D-pad, rotary crown, gamepad, stylus, or spatial gaze/pinch?
5. **Native Styling & Modifier Idiom (`SPEC.md` §6):** How do developers naturally style views in this toolkit? Confirm any VSS 1.0 §11 post-processing needs (separating text/image/shape/container modifiers from generic layout modifiers).
6. **Capabilities, Privacy Isolation & Media (`SPEC.md` §8 & §10):** Built-in privacy-safe capabilities (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`) vs. mandatory separate Layer-3 opt-in privacy modules (`fyre-location`, `fyre-motion`, `fyre-notifications`), plus remote fonts (`@font-face`/`<FontFace>`) and async images (`<AsyncImage>`).
7. **Distribution & Repository Target:** Local project path (`~/projects/fyre-<dialect>`), build system, `Example/FyreStarter` layout, and whether to publish to `fyre-project/fyre-<dialect>`.

Wait for the user's answers and summarize the agreed **Client Blueprint** before creating files!

---

## Step 1: Fetch Authoritative Specs & `crane-mock` `v0.2.0` Assets

Before writing code, consult the canonical sources (and check local sibling repos in `~/projects/` if present):

1. **Core Specifications:**
   - `client-spec/SPEC.md` (v1.0.0) — normative 4-layer architecture (§1), dialect normalization (§2), boot-time Crane `DialectManifest` & Custom Element protocol (§3), bridge/store (§4), VML/VSS boundaries (§5–§6), extensibility (§7), capabilities & privacy isolation (§8), navigation/lifecycle (§9), media/a11y (§10), 22-code `FYRE-*` diagnostics & DevTools/MCP (§11), conformance suite & 16-route showcase (§12).
   - `fyre-project/vml-spec/SPEC.md` — VML 2.0 Core & lifecycle/PWA/DOM contracts.
   - `fyre-project/vss-spec/SPEC.md` — VSS 1.0 Core cascade & §11 dialect contracts.
2. **Shared Zig Mock Crane Engine (`fyre-project/crane-mock` `v0.2.0`):**
   - Read [`references/crane-mock-ffi-guide.md`](./references/crane-mock-ffi-guide.md) and `crane-mock/include/crane_mock.h`.
   - Select the pre-built artifact from `crane-mock/dist/` (or GitHub Release):
     - Apple platforms: `dist/apple/CraneMock.xcframework`
     - Android / JVM: `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/<host>/libcrane_mock.*` (pure-Zig JNI, 76 exports, zero Android NDK!)
     - Desktop / TUI / C / C++ / Rust / Go / C# / Dart: `dist/native/<platform>/libcrane_mock.a` (85 C ABI exports; or `.dylib`/`.so`/`.dll` built via `zig build dylib -Dtarget=... -Doptimize=ReleaseSafe -Dstrip=true`)
   - Ship `scripts/sync-crane-mock.sh` to keep the binary artifact reproducible.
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
│   ├── sync-crane-mock.sh             # Syncs compiled libcrane_mock v0.2.0 from ../crane-mock or Release
│   ├── run-showcase.sh                # One-command build, test, & multi-device/route launcher
│   └── benchmark.sh                   # Reproducible headless Release benchmark suite
├── <bridge-module>/                   # Layer 1: Thin FFI/JNI wrapper over crane_mock.h + FYRE_WIRE_V1
├── <runtime-module>/                  # Layer 2: FyreEngine, Store, Registry, Modifiers, Lifecycle, A11y
├── fyre-location/                     # Layer 3 (GUI opt-in): fyre.geolocation (NEVER linked by Layer 2)
├── fyre-motion/                       # Layer 3 (GUI opt-in): fyre.motion (NEVER linked by Layer 2)
├── fyre-notifications/                # Layer 3 (GUI opt-in): fyre.notifications (NEVER linked by Layer 2)
├── <showcase-module>/                 # Layer 4: 16 screens, VSS stylesheets, 3-tab Source Inspector
├── <app-or-cmd>/                      # Layer 4: Showcase launcher supporting `--route /path`
└── Example/FyreStarter/               # Layer 4: Minimal starter app (or examples/fyre_starter.*)
```

In `<bridge-module>` (`SPEC.md` §3.4 & §4):
- **NEVER hand-write VML XML parsing, VSS Core parsing/cascading, RFC 9110 Accept parsing, `GeometrySnapshot`, or MockHost logic.**
- Implement the deterministic **`FYRE_WIRE_V1`** (`0x46595201`) binary encoder/decoder (iterative `SubtreeNode` safe to 2,000+ depth, DAG/duplicate-ID check, lossless `u64`/`f64`, zero external deps) including **`DialectManifest`**, **`ElementDefinitionSpec`**, **`DevToolsOptions`**, and **`DevToolsInfo`**.
- Wire `crane_mock_host_register_dialect_manifest`, `crane_mock_host_set_capability_hook` / `invoke_capability`, `crane_mock_host_set_native_function_hook` / `invoke_native_function`, `crane_mock_host_start_devtools` / `stop_devtools`, and queries `CRANE_QUERY_DIALECT_MANIFEST (14)` & `CRANE_QUERY_DEVTOOLS_INFO (15)`.
- Always free owned buffers via `crane_bytes_free` and allocate hook return buffers via `crane_alloc_bytes`.

---

## Step 3: Build the Native Runtime (`fyre-<dialect>`) & Opt-In Capabilities (`SPEC.md` §3–§11)

Implement every normative runtime component:

1. **Boot-Time `DialectManifest` Registration (`SPEC.md` §3):**
   - Register all built-in and custom elements, modifiers, native functions, and capabilities before `engine.start()`, and publish the immutable boot-time `DialectManifest` (`dialect`, `content_type`, `vss_media_type`, every built-in & custom `ElementDefinitionSpec`, `modifiers`, `native_functions`, `capability_ids`) before creating or navigating tabs.
   - Enforce the Case-Sensitivity Rule: reject ONLY the 8 exact lowercase envelope tags (`vml`, `head`, `body`, `script`, `style`, `link`, `title`, `meta`); accept PascalCase `<Link>` and `<Title>` as valid dialect elements.
2. **`FyreNodeStore` & `FyreNode` (`SPEC.md` §4):**
   - Apply all 13 `RenderOp`s atomically (`sequence == 0` rejected, `u64::MAX -> 1` wraparound, sequence-gap `FYRE-BRIDGE-001` -> automatic `requestResync`), iterative DFS teardown (depth >= 2,000), `handleMemoryPressure` + `shrinkIfNeeded()`, and `flushStorage()`.
3. **`FyreElementRegistry` & Extensibility (`SPEC.md` §5 & §7):**
   - Exact case-sensitive PascalCase tags with `FYRE-TAG-001`, O(1) case-insensitive typo hint `FYRE-TAG-002`, missing-slot `FYRE-TAG-003`, fault-isolated view builders (`FYRE-VIEW-001`), structural constraint warnings (`FYRE-VIEW-002`), `SafeAttributes` (`FYRE-ATTR-001`), and public registration APIs for custom views, custom modifiers (LIFO + `modifierGeneration` LRU invalidation), custom stylesheets, `$binding` (`AttributeMutation`), `CustomEvent` (`FYRE-EVT-001`), and `NativeFunction`.
4. **Native `ModifierParser` & `@supports` Probe (`SPEC.md` §6):**
   - Zero-dependency lexer/parser + 512-entry LRU cache + hard security budgets (`32 KiB`, `128` mods, `64` depth, `1,024` AST nodes, `32` issues -> `FYRE-MOD-004`), VSS §11 context partitioning (`FYRE-MOD-003`), and lock-free `crane_supports_probe_fn`.
5. **Capabilities & Privacy Isolation (`SPEC.md` §8):**
   - Built-in privacy-safe capabilities (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`) in Layer 2 + separate opt-in Layer-3 modules (`fyre.geolocation`, `fyre.motion`, `fyre.notifications`) on GUI platforms + `FyreImageResourceFetcher` / `FyreFontResourceFetcher`.
6. **Navigation, Dialogs & 4-Tier `<head>` Lifecycle (`SPEC.md` §9):**
   - `NavigationCoordinator`, `goHistory` clamped `±1024`, distinct `sheet` vs `fullScreenCover`, 16-entry LRU frozen snapshots (`isFrozenSnapshot` -> `FYRE-EVT-002`), FIFO `pendingDialogs`, deep-link sanitization, 64 KiB `FyreRestorableSessionState`, and 4-tier lifecycle cascade with SHA-256 per-origin disk JSON cache (`schemaVersion = 1`, `<= 128 KiB/origin`, `<= 32` origins LRU).
7. **Media, Fonts, Animations, WAI-ARIA, Diagnostics & DevTools/MCP (`SPEC.md` §10–§11):**
   - Remote fonts (`16 MiB` cap, `FYRE-FONT-001`/`002`, TUI skip rule), async images (downsampling `4096`/`1024` or TUI half-block `▀`/`▄`), reduced-motion sync, all 13 WAI-ARIA attributes, bidirectional focus, live `GeometrySnapshot`, all **22 `FYRE-*` diagnostic codes** with 1,024-key dedup ring, and debug-only DevTools/MCP + overlays.

---

## Step 4: Build the 16-Route Showcase, Starter App & Benchmark Script (`SPEC.md` §12.2)

Consult [`references/showcase-parity-matrix.md`](./references/showcase-parity-matrix.md) and implement:

1. **All 16 canonical showcase routes** driven end-to-end by `crane-mock` (never hardcoded native mock views).
2. **Real Device-Native Negotiation (`/device-native`, `/desktop-native`, or `/terminal-native`):** Live dynamic negotiated route inspecting the real RFC 9110 `Accept: text/<dialect>+vml; ...` header.
3. **Real VSS 1.0 Showcase (`/vss`):** External `text/<dialect>+vss` + `@import url("/styles/tokens.vss") layer(tokens)` (`text/vss`) + inline `<style>`.
4. **Live 3-Tab Syntax-Highlighted Source Inspector + Copy Button:** Inspects live `VML`, `<dialect>.vss`, and `tokens.vss`.
5. **Minimal Starter App (`Example/FyreStarter` / `examples/fyre_starter.*`):** ~50–150 line standalone starter proving clean Layer-2-only linkage.
6. **CLI Deep-Link (`--route /path`), `scripts/run-showcase.sh`, and `scripts/benchmark.sh`.**

---

## Step 5: Verify, Harden & Publish (`SPEC.md` §11.4 & §12.1)

Walk every item in [`references/conformance-checklist.md`](./references/conformance-checklist.md):

1. **10-Category Automated Conformance Suite:** Wire parity, `DialectManifest` round-trip & `<Link>` vs `<link>`, capability/function hooks, 2,000-depth stack safety + DAG rejection, adversarial modifier/VML fuzzing, VSS 1.0, 4-tier lifecycle + disk cache, navigation/dialogs/deep links, 16-route zero-diagnostic sweep, and race/leak/sanitizer checks.
2. **Mandatory Release Hardening Gates:** Zero compiler warnings, zero linter warnings, zero DEBUG/DevTools symbol leaks in Release builds, and build-time Privacy Isolation Audit (`otool -L` / `aapt2 dump permissions` / CMake link check).
3. **Live Visual Verification:** Launch the real showcase app (or capture headless screenshots / frames) and inspect layout, typography, controls, VSS theming, and branding with eyes.
4. **Git, License & Docs:** Standard MIT `LICENSE` file (`Copyright (c) 2026 Fyre Project Contributors`), clean `README.md` with adaptive Fyre lockup header, quick start, runner & benchmark commands, and links to `SPEC.md`, `vml-spec`, `vss-spec`, `crane-mock`, and `crane`.
