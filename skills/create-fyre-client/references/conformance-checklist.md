# Fyre Client Conformance & Release Checklist (`SPEC.md` v1.1.0)

Run every check below before declaring a new Fyre client complete. Section numbers reference **[`SPEC.md`](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)**.

## 1. Architecture, Dialect Hygiene & Privacy Isolation (§1, §2, §8)
- [ ] Normalized on **one** lowercase `<dialect>` token (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`, `application/<dialect>+vml` legacy alias accepted).
- [ ] Clean 4-layer dependency graph: `fyre-bridge` → `fyre-<dialect>` → separate opt-in Layer-3 privacy modules (`fyre-location`, `fyre-motion`, `fyre-notifications` on GUI) → `fyre-showcase-kit` + starter app.
- [ ] `fyre-bridge` delegates VML parsing/serialization, VSS 1.0 Core parsing/cascade, RFC 9110 `Accept`, `GeometrySnapshot`, `LocalVMLMockHost`, and `ProgrammaticMockHost` to **`fyre-project/crane-mock` `v0.2.0`** — zero duplicated VML/VSS parsers.
- [ ] **Canonical Capability IDs & Live OS/Terminal I/O (§8.1–§8.2):** Layer-2 capabilities register exact canonical dot-separated IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`; never `file_picker` or `file-picker` drift) and connect to **real OS/terminal I/O** in live apps (never `writer == nil` lying `[Copied!]`, `emit_to_stdout: false`, or dropped `UriLauncher`).
- [ ] Ships executable `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`, and minimal `Example/FyreStarter` (or `examples/fyre_starter.*`).
- [ ] **Build-Time Privacy Isolation Audit Gate (§8.4):** Verified via `otool -L` (Apple), `aapt2 dump permissions` (Android), or CMake/`ldd` (C++/Desktop) that core runtime & starter Release builds link ZERO privacy frameworks / merge ZERO dangerous permissions.

## 2. Boot-Time Registration, Runtime Invariants & Safety (§3–§11)
- [ ] **Truthful `DialectManifest` Boot Registration (§3.4–§3.5):** Register all built-in & custom views/modifiers/functions/capabilities before `engine.start()`, publish the immutable boot manifest, round-trip `registerDialectManifest` + `CRANE_QUERY_DIALECT_MANIFEST (14)` + `crane_wire_to_json (6)`; rejects all 8 exact lowercase reserved envelope tags (`vml`, `head`, `body`, `script`, `style`, `link`, `title`, `meta`) with `CRANE_MOCK_ERR_INVALID_ARGUMENT`; accepts PascalCase `<Link>` & `<Title>`; **1:1 Manifest & `@supports` Truth Rule** verified (zero unimplemented stubs, zero parser↔renderer key drift such as C++↔QML mismatch, zero ghost/dead modifiers returning `true` from `crane_supports_probe_fn`).
- [ ] **`FYRE_WIRE_V1` & Bridge Parity (§4.1–§4.2):** Round-trip tests for all 13 `RenderOp`s, all 8 `ControlState`s, all 8 `InputEvent`s, all 7 Host Events, `UInt64.max` IDs, `sequence == 0` rejection, `u64::MAX -> 1` wraparound, sequence-gap `FYRE-BRIDGE-001` → automatic `requestResync`, and **2,000-deep iterative `SubtreeNode` tree + intra-subtree duplicate-ID / DAG rejection** (zero stack overflow).
- [ ] **Cross-Boundary FFI, Threading & Resource Safety (§4.3, §5.3, §8.1):**
  - Every Rust `unsafe extern "C"` trampoline wrapped in `std::panic::catch_unwind`, every Go `//export` trampoline wrapped in `defer/recover()`, C++ callbacks in `try/catch`, JNI exceptions checked/cleared — **zero unwind across FFI/cgo**.
  - **Zero blocking I/O or `runBlocking` on UI / Render / Main threads** (capability invoke hooks avoiding `FILE_PICKER`/`MOTION` deadlocks, HTTP/disk image & font fetching, and Tier-2 lifecycle disk cache I/O all execute asynchronously off-UI).
  - Native FFI/JNI/cgo handles guarded by read/write lifecycle locks against concurrent `destroy()` UAF; callback hooks cleared on `Close()`/`shutdown()` before handle release to break GC cycles.
  - Deterministic eviction/deallocation for GPU textures, GTK `CssProvider`s, `ImFontAtlas` rebuilds (strictly outside locked render passes), and shared HTTP sessions (never leaking a `URLSession` per request).
  - `SafeAttributes::sanitizeUrl()` enforced on every `<Link>` click **before** navigation or external `UriLauncher` dispatch.
- [ ] **Incremental Reconciliation & Editing Preservation (§4.1 & §4.4):**
  - **Zero full-tree native widget teardown** on incremental commits (`!documentReset`), raw `Hover`/`Focus`/`Key` events, or Source Inspector tab switches.
  - **Zero `navigate()` / full `ResetDocument`** triggered by form control edits.
  - **`FyreTextDraftState` cursor/IME preservation:** never resets cursor/text on matching host `SetControlState` echo or active IME composition; never emits `EditControl` on pure cursor movement.
  - **Durable two-way bindings** on retained toolkits (e.g., QML `Binding`/`onIncomingChanged`, never imperative overwrite of `checked:`/`value:`/`visible:` bricking controls or popups after first interaction/Escape).
  - **Scoped layout isolation** (nested containers never leak parent `BoxScope`/`RowScope`/`ColumnScope`) and **exact key event consumption** (zero `N×` ancestor bubbling amplification).
- [ ] **Capability & `NativeFunction` Hooks (§7–§8):** End-to-end tests invoking capabilities via `crane_mock_host_invoke_capability` and native RPCs via `crane_mock_host_invoke_native_function` through the C ABI / JNI hooks using canonical `fyre.*` IDs.
- [ ] **Modifier Parser, VSS 1.0 & Adversarial Fuzz Matrix (§6):** 512-entry LRU cache with atomic `modifierGeneration` invalidation; hard DoS caps (`32 KiB`, `128` mods, `64` depth, `1,024` AST nodes, `32` issues → `FYRE-MOD-004`); VSS §11 context partitioning (`FYRE-MOD-003`); truthful lock-free `crane_supports_probe_fn`; fuzz tests across every registered modifier and `SafeAttributes` (`NaN`/`±Inf`, inverted ranges, `javascript:` URLs → `FYRE-ATTR-001`, zero crashes).
- [ ] **Extensibility & Fault Isolation (§5 & §7):** Custom view registration + fault isolation (`FYRE-VIEW-001`), structural constraint fallback (`FYRE-VIEW-002`), unknown tag fallback (`FYRE-TAG-001`), O(1) typo hint (`FYRE-TAG-002`), missing slot (`FYRE-TAG-003`), LIFO custom modifier override, `$binding` (`AttributeMutation` + `<attr>Changed`), and `CustomEvent` JSON validation (`FYRE-EVT-001`).
- [ ] **Navigation, Dialogs & Real 4-Tier `<head>` Lifecycle (§9):** `goHistory` clamped `±1024`, distinct `sheet` vs `fullScreenCover`, 16-entry LRU frozen back-stack snapshots + `FYRE-EVT-002` event suppression, FIFO `pendingDialogs` matched by `requestID`, deep-link scheme/traversal rejection, 64 KiB `FyreRestorableSessionState`, 4-tier lifecycle cascade where **Tiers 1–3 `<head>` VML templates are genuinely rendered through the client's VML/VSS renderer** (NEVER discarded for hardcoded fallback cards), and async off-UI-thread SHA-256 per-origin disk JSON cache (`schemaVersion = 1`, `<= 128 KiB/origin`, `<= 32` origins LRU, corrupt recovery `FYRE-LIFECYCLE-001`).
- [ ] **Media, Fonts, WAI-ARIA, Focus, Scroll & DevTools/MCP (§10.1–§10.4 & §11):** All 13 WAI-ARIA attributes, bidirectional `SetFocus`/`Focus`, `ScrollTo`/`ScrollIntoView` + live `GeometrySnapshot`, remote fonts (GUI `16 MiB` cap, `FYRE-FONT-001`/`002`; TUI explicit skip), async images (downsampling or TUI half-block `▀`/`▄`), reduced-motion sync, 1,024-key diagnostic dedup ring across all 22 `FYRE-*` codes, and DevTools/MCP C ABI/JNI lifecycle.

## 3. Native OS & Display Craft (§10.5 & §12.2)
- [ ] **Desktop Window Chrome & Menus:** Proper live window titlebar (`TitlebarOptions.title` / OS window title updated on navigation), `window_min_size`, native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), and clean quit-on-last-window-close (`flushStorage()` + `shutdown()`, zero zombie processes).
- [ ] **HiDPI / Retina Typography:** Crisp vector/TTF fonts scaled for `DisplayFramebufferScale` / device pixel ratio (ZERO 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults on HiDPI displays) + true monospace font family for Source Inspectors.
- [ ] **Live Resize, Theme & Wheel Scrolling:** Live OS resize observer wired to `setViewport()` + `setClientProfile()` without clobbering user-selected Light/Dark theme; live OS Light/Dark sync; WCAG AA contrast (`>= 4.5:1` text) in **BOTH Light and Dark themes** (ZERO hardcoded light/dark hex colors on themed cards/text); working native mouse-wheel / trackpad scrolling on every scrollable container.

## 4. Mandatory Multi-Frame Interactive UI Verification — Category 11 (§12.1 & §12.2)
> [!IMPORTANT]
> **Hollow conformance tests are FORBIDDEN.** Tests that only assert `node_count > 0`, `pixels > 1000`, hidden/internal controller fields, or a single `reconcile()` pass DO NOT satisfy conformance.

- [ ] **16-Route Zero-Diagnostic Showcase Sweep:** All 16 canonical showcase routes load, render real frames, and switch cleanly with **0 unexpected `FYRE-*` warnings or errors** (excluding intentional triggers on `/resiliency`).
- [ ] **Real UI Activation & Rendered Widget Mutation:** Simulate real UI clicks/activations and assert the **rendered native widget text/state** mutated (not hidden controller fields).
- [ ] **Multi-Character Typing, Cursor/IME & Native Widget Identity:** Simulate multi-character typing (with Backspace, Enter, mid-text cursor positioning, active IME composition, and host `SetControlState` echoes) and assert exact rendered widget text, preserved cursor/IME composition, and **exact preserved native widget identity** across incremental commits (zero full-tree teardown on keystrokes/hover/focus, zero `navigate()`/`ResetDocument` on form edits, zero `N×` key bubbling).
- [ ] **Scroll, Tabs, Modal Reopen, Lifecycle & Live Resize Geometry:**
  - Wheel/trackpad scrolling advances scroll offset and updates `GeometrySnapshot`.
  - Tab switching (including 3-tab Source Inspector) never tears down the document widget tree; Copy button invokes real `fyre.clipboard` I/O.
  - Modal/sheet/dialog **open → `Escape`/dismiss → reopen** works repeatedly without bricking bindings.
  - Lifecycle overlays (`launch`, `connecting`, `disconnected`, `error`) render real VML templates and recover cleanly via `retry`/`reload`/`back`.
  - Live window resize updates `GeometrySnapshot` with **non-zero finite width/height bounds** (`width > 0 && height > 0`) for mounted interactive controls without clobbering user theme.
- [ ] `/device-native` (or `/desktop-native` / `/terminal-native`) updates dynamically from real RFC 9110 `Accept` negotiation across every supported device family / preset; `/vss` renders external `text/<dialect>+vss` + `@import /styles/tokens.vss` + inline `<style>`.
- [ ] `--route /path` launches directly into any route via `./scripts/run-showcase.sh`, and `./scripts/benchmark.sh` runs cleanly in Release mode.
- [ ] **Dual-Theme Visual Verification:** Inspect real running windows / captured screenshots or frames in **BOTH Light and Dark themes** with eyes for clipping, WCAG AA contrast, crisp HiDPI vector typography, and true monospace Source Inspector rendering.

## 5. Release Hardening, Branding & Repository Polish (§11.4 & §12.2)
- [ ] **0 compiler warnings** and **0 linter warnings** under strict flags.
- [ ] **0 DEBUG / DevTools / MCP symbol leaks** in Release binaries (verified via `nm` / `strings` / R8 rules).
- [ ] **Race, FFI-unwind & memory safety clean** (`-race`, sanitizers, strict concurrency, handle lock UAF tests, or leak assertions).
- [ ] `README.md` features the adaptive dark/light Fyre lockup `<picture>` header (`fyre-project/fyre-brand`), quick start, runner & benchmark commands, and links to `SPEC.md`, `vml-spec`, `vss-spec`, `crane-mock`, and `crane`.
- [ ] Native platform app/window icons & TV banners generated from `fyre-project/fyre-brand` (Faceted Glass Planes mark) + MIT `LICENSE` (`Copyright (c) 2026 Brian Cardarella`) + clean `.gitignore`.
