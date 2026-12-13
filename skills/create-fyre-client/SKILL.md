---
name: create-fyre-client
description: Interactive blueprint and specification skill for creating a brand-new Fyre native UI client (e.g., WinUI 3, GTK 4, Slint, Iced, Flutter, LVGL, Dear ImGui) backed by VML 2.0, VSS 1.0, and the shared Zig crane-mock engine. Use when the user asks to create, scaffold, design, or build a new Fyre client for any UI framework, OS, or device family.
---

# Create a New Fyre Client

Build a complete, spec-conformant **Fyre** native UI client for any target UI framework and device family — grounded in **[VML 2.0](https://github.com/fyre-project/vml-spec)**, **[VSS 1.0](https://github.com/fyre-project/vss-spec)**, the shared Zig **[`crane-mock`](https://github.com/fyre-project/crane-mock)** engine, **[`fyre-brand`](https://github.com/fyre-project/fyre-brand)**, and the proven architecture of all 5 reference Fyre clients (`fyre-swiftui`, `fyre-jetpack`, `fyre-qt`, `fyre-ratatui`, `fyre-bubbletea`).

> [!IMPORTANT]
> **Always start with Step 0 (Interactive Discovery).** Do NOT guess dialect names, target device families, packaging formats, or toolkit idioms — interview the user first using concise, structured questions.

---

## Step 0: Interactive Discovery Interview

Read [`references/discovery-interview.md`](./references/discovery-interview.md) and ask the user **focused, grouped questions** (1–3 high-signal questions at a time — never dump 20 questions at once!) to lock down:

1. **UI Framework & Host Language:** Target toolkit & exact version (e.g., WinUI 3 / C# or C++, GTK 4 + Libadwaita / Rust or C, Slint / Rust, Iced / Rust, Flutter / Dart), minimum SDK/OS versions.
2. **Canonical Dialect Name (Normalized):** Agree on **ONE** lowercase `<dialect>` token used everywhere (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`, `dialect = "<dialect>"`).
3. **Target Device Families & Form Factors:** Which device classes will this client support? (e.g., desktop, laptop/touch, tablet, phone, foldable, TV/10-foot, watch/wearable, XR/spatial, embedded, terminal/SSH). What device-specific `Accept` parameters and views should appear in `/device-native`?
4. **Input Modalities & Interaction Model:** Pointer/mouse (click, hover, scroll wheel, context menus), touch/gestures, keyboard/shortcuts, focus-ring/D-pad, gamepads, stylus, or spatial gaze/pinch?
5. **Native Styling & Modifier Idiom:** How do developers naturally style views in this toolkit? (e.g., chained method calls `padding(16).cornerRadius(12)`, builder attributes, typed style props, or composite theme tokens). Confirm any VSS 1.0 §11 post-processing needs (e.g., text/container props separated from layout modifiers).
6. **Platform-Specific Capabilities & Showcase Highlights:** Remote web fonts? Hardware-accelerated animations/transitions? 3D/spatial scenes, compositor themes (like Omarchy/Hyprland), Braille/vector canvas, or native system dialogs/sheets?
7. **Distribution & Repository Target:** Local project path (`~/projects/fyre-<dialect>`), package manager / build system, and whether to publish to `fyre-project/fyre-<dialect>`.

Wait for the user's answers and summarize the agreed **Client Blueprint** before creating files!

---

## Step 1: Fetch Authoritative Specs & `crane-mock` Assets

Before writing code, consult the canonical sources (and check local sibling repos in `~/projects/` if present):

1. **Core Specifications:**
   - `CLIENT_SPEC.md` (in this repo) — normative client architecture & release gates
   - `fyre-project/vml-spec` (`SPEC.md`) — VML 2.0 Core & lifecycle/PWA/DOM contracts
   - `fyre-project/vss-spec` (`SPEC.md`) — VSS 1.0 Core cascade & §11 dialect contracts
2. **Shared Zig Mock Crane Engine (`fyre-project/crane-mock`):**
   - Read [`references/crane-mock-ffi-guide.md`](./references/crane-mock-ffi-guide.md) and `crane-mock/include/crane_mock.h`.
   - Choose the right pre-built artifact from `crane-mock/dist/` (or GitHub Release):
     - Apple platforms: `dist/apple/CraneMock.xcframework`
     - Android / JVM: `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/...`
     - Desktop / TUI / C / C++ / Rust / Go / C# / Dart: `dist/native/<platform>/libcrane_mock.a` (or `.dylib`/`.so`/`.dll` built via `zig build -Dtarget=... -Doptimize=ReleaseSafe -Dstrip=true`)
   - Add a `scripts/sync-crane-mock.sh` script to keep the binary artifact reproducible.
3. **Brand Assets (`fyre-project/fyre-brand`):**
   - Adaptive dark/light lockup `<picture>` header for `README.md`.
   - Canonical Faceted Glass Planes icons/banners matching the target OS format (`.ico`/`.msix` tiles for Windows, SVG/PNG hicolor icons for Linux/GTK, `.icns` for macOS, etc.).

---

## Step 2: Scaffold Repository & Thin `fyre-bridge` Adapter

Consult [`references/client-architectures.md`](./references/client-architectures.md) to pick the cleanest modular layout for the host language:

```text
fyre-<dialect>/
├── README.md                          # Adaptive Fyre lockup, quick start, specs & runner commands
├── scripts/
│   ├── sync-crane-mock.sh             # Syncs compiled libcrane_mock from ../crane-mock or Release
│   └── run-showcase.sh                # One-command build, test, & multi-device/route launcher
├── <bridge-module>/                   # Thin FFI wrapper over crane_mock.h + FYRE_WIRE_V1 codec
├── <runtime-module>/                  # FyreEngine, Store, Registry, Modifiers, Lifecycle, A11y
├── <showcase-module>/                 # 14–16 screens, VSS stylesheets, Source Inspector
└── <app-or-cmd>/                      # Executable launcher supporting `--route /path`
```

In `<bridge-module>`:
- **NEVER hand-write VML XML parsing, VSS parsing/cascading, RFC 9110 Accept parsing, GeometrySnapshot, or MockHost logic.**
- Implement the ~250–400 line `FYRE_WIRE_V1` binary encoder/decoder (iterative `SubtreeNode`, lossless `u64`/`f64`, zero external deps).
- Expose idiomatic `FyreEngineHost`, `FyreHostDelegate`, `RenderCommit`, `RenderOp`, `SubtreeNode`, `ControlState`, `InputEvent`, `ClientProfile`, `GeometrySnapshot`, `LocalVMLMockHost`, and `ProgrammaticMockHost` backed directly by `libcrane_mock`.

---

## Step 3: Build the Native Runtime (`fyre-<dialect>`)

Implement the core runtime components matching `CLIENT_SPEC.md` §4:

1. **`FyreNodeStore` & `FyreNode`:** Reactive document tree applying all 13 `RenderOp` variants atomically with iterative DFS teardown and interned `styleTable` lookup.
2. **`FyreElementRegistry`:** Exact case-sensitive **PascalCase** native element catalog covering Layout, Text/Fonts/Media, Forms & Controls, Collections/Tables, Navigation/Tabs/Modals, Shapes/Visuals, and Motion/Animations — with graceful fallback (`FYRE-TAG-001` / `FYRE-TAG-002`) and fault isolation (`FYRE-VIEW-001`).
3. **Native `ModifierParser`:** Zero-dependency lexer/parser + bounded LRU cache parsing `<dialect>` modifier syntax, sanitizing `NaN`/infinity/bounds (`FYRE-ATTR-001`), enforcing §11 ordering rules, and publishing `FyreDialectCapabilities` (including `supportsModifierSignature` probe) to the host.
4. **Live Environment & `Accept` Sync:** Detect live OS/device properties (`target`, `os`, `locale`, `dir`, `color-scheme`, `contrast`, `reduced-motion`, `input`, viewport dimensions/scale + device-specific params) and push updates via `setClientProfile` + `setViewport`.
5. **4-Tier `<head>` Lifecycle Templates & Offline UX:** Live `<head>` → Per-origin persisted cache (≤ 128 KB) → App-bundled → Built-in fallback, supporting `presentation="automatic|overlay|replace"`, `<Button action="retry|reload|back">`, and `<Text context="errorMessage|statusCode|failedURL" />`.
6. **Navigation, Modals, Dialogs, Focus/A11y & Media:** History stack (`goBack`, `goForward`, `goHistory`, `popToRoot`), sheet/dialog presentations, WAI-ARIA role/label mapping, focus traversal, and remote fonts/async images where supported.

---

## Step 4: Build the Interactive Showcase & Device-Native Demos

Consult [`references/showcase-parity-matrix.md`](./references/showcase-parity-matrix.md) and implement:

1. **All 14–16 standard showcase screens** tailored idiomatically to the target UI toolkit.
2. **Real Device-Native Negotiation (`/device-native`):** Live server-side (via `crane-mock` dynamic negotiated route) rendering tailored UI per device target / preset (e.g., phone vs tablet vs TV vs watch, or desktop vs narrow vs theme presets) inspecting the real RFC 9110 `Accept: text/<dialect>+vml; ...` header.
3. **Real VSS 1.0 Showcase (`/vss`):** External `/styles/<dialect>.vss` (`text/<dialect>+vss`) importing shared `/styles/tokens.vss` (`text/vss`) + inline `<style>` demonstrating `@layer`, `@media`, `@supports`, `&` nesting, `var()`, `attr()`, `reset;`, and live interactive incremental style diffs.
4. **Live 3-Tab Source Inspector:** Toggleable inspector showing the current screen's live `VML`, `<dialect>.vss`, and `tokens.vss`.
5. **CLI Deep-Link (`--route /path`) & `scripts/run-showcase.sh`:** Build, test, and launch directly into any route or device preset.

---

## Step 5: Verify, Polish & Publish

Walk every item in [`references/conformance-checklist.md`](./references/conformance-checklist.md):

1. **Automated Tests:** Bridge FFI parity, node store & 2,000-deep tree safety, modifier parser & adversarial fuzz matrix, VSS 1.0 conformance, lifecycle 4-tier cascade, navigation/modals/dialogs, and every showcase route rendering with zero unexpected diagnostics.
2. **Zero-Warning & Safety Gates:** Zero compiler warnings, zero linter warnings, race/memory checks clean.
3. **Live Visual Verification:** Launch the real showcase app (or capture headless screenshots / frames) and visually inspect layout, typography, controls, VSS theming, and branding.
4. **Git & Docs:** Clean `README.md` with adaptive Fyre lockup header, quick start, runner commands, and links to `vml-spec`, `vss-spec`, `crane-mock`, and `client-spec`. Commit cleanly (and publish to `fyre-project/fyre-<dialect>` if requested).
