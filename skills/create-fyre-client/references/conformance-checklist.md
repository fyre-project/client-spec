# Fyre Client Conformance & Release Checklist (`SPEC.md` v1.0.0)

Run every check below before declaring a new Fyre client complete. Section numbers reference **[`SPEC.md`](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)**.

## 1. Architecture, Dialect Hygiene & Privacy Isolation (§1, §2, §8)
- [ ] Normalized on **one** lowercase `<dialect>` token (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`, `application/<dialect>+vml` legacy alias accepted).
- [ ] Clean 4-layer dependency graph: `fyre-bridge` → `fyre-<dialect>` → separate opt-in Layer-3 privacy modules (`fyre-location`, `fyre-motion`, `fyre-notifications` on GUI) → `fyre-showcase-kit` + starter app.
- [ ] `fyre-bridge` delegates VML parsing/serialization, VSS 1.0 Core parsing/cascade, RFC 9110 `Accept`, `GeometrySnapshot`, `LocalVMLMockHost`, and `ProgrammaticMockHost` to **`fyre-project/crane-mock` `v0.2.0`** — zero duplicated VML/VSS parsers.
- [ ] Ships executable `scripts/sync-crane-mock.sh`, `scripts/run-showcase.sh`, `scripts/benchmark.sh`, and minimal `Example/FyreStarter` (or `examples/fyre_starter.*`).
- [ ] **Build-Time Privacy Isolation Audit Gate (§8.4):** Verified via `otool -L` (Apple), `aapt2 dump permissions` (Android), or CMake/`ldd` (C++/Desktop) that core runtime & starter Release builds link ZERO privacy frameworks / merge ZERO dangerous permissions.

## 2. Boot-Time Crane Registration & Core Runtime Tests (§3–§11)
- [ ] **`DialectManifest` Boot Registration (§3):** Register all built-in & custom views/modifiers/functions/capabilities before `engine.start()`, publish the immutable boot manifest, round-trip `registerDialectManifest` + `CRANE_QUERY_DIALECT_MANIFEST (14)` + `crane_wire_to_json (6)`; rejects all 8 exact lowercase reserved envelope tags (`vml`, `head`, `body`, `script`, `style`, `link`, `title`, `meta`) with `CRANE_MOCK_ERR_INVALID_ARGUMENT`; accepts PascalCase `<Link>` & `<Title>`; drives `formAssociated` control-state inference and VSS `@supports`.
- [ ] **`FYRE_WIRE_V1` & Bridge Parity (§4):** Round-trip tests for all 13 `RenderOp`s, all 8 `ControlState`s, all 8 `InputEvent`s, all 7 Host Events, `UInt64.max` IDs, `sequence == 0` rejection, `u64::MAX -> 1` wraparound, sequence-gap `FYRE-BRIDGE-001` → automatic `requestResync`, and **2,000-deep iterative `SubtreeNode` tree + intra-subtree duplicate-ID / DAG rejection** (zero stack overflow).
- [ ] **Capability & `NativeFunction` Hooks (§7–§8):** End-to-end tests invoking capabilities via `crane_mock_host_invoke_capability` and native RPCs via `crane_mock_host_invoke_native_function` through the C ABI / JNI hooks.
- [ ] **Modifier Parser, VSS 1.0 & Adversarial Fuzz Matrix (§6):** 512-entry LRU cache with atomic `modifierGeneration` invalidation; hard DoS caps (`32 KiB`, `128` mods, `64` depth, `1,024` AST nodes, `32` issues → `FYRE-MOD-004`); VSS §11 context partitioning (`FYRE-MOD-003`); lock-free `crane_supports_probe_fn` signature probing; fuzz tests across every registered modifier and `SafeAttributes` (`NaN`/`±Inf`, inverted ranges, `javascript:` URLs → `FYRE-ATTR-001`, zero crashes).
- [ ] **Extensibility & Fault Isolation (§5 & §7):** Custom view registration + fault isolation (`FYRE-VIEW-001`), structural constraint fallback (`FYRE-VIEW-002`), unknown tag fallback (`FYRE-TAG-001`), O(1) typo hint (`FYRE-TAG-002`), missing slot (`FYRE-TAG-003`), LIFO custom modifier override, `$binding` (`AttributeMutation` + `<attr>Changed`), and `CustomEvent` JSON validation (`FYRE-EVT-001`).
- [ ] **Navigation, Dialogs & 4-Tier `<head>` Lifecycle (§9):** `goHistory` clamped `±1024`, distinct `sheet` vs `fullScreenCover`, 16-entry LRU frozen back-stack snapshots + `FYRE-EVT-002` event suppression, FIFO `pendingDialogs` matched by `requestID`, deep-link scheme/traversal rejection, 64 KiB `FyreRestorableSessionState`, and 4-tier lifecycle cascade + SHA-256 per-origin disk JSON cache (`schemaVersion = 1`, `<= 128 KiB/origin`, `<= 32` origins LRU, corrupt recovery `FYRE-LIFECYCLE-001`).
- [ ] **Media, Fonts, WAI-ARIA, Focus, Scroll & DevTools/MCP (§10–§11):** All 13 WAI-ARIA attributes, bidirectional `SetFocus`/`Focus`, `ScrollTo`/`ScrollIntoView` + live `GeometrySnapshot`, remote fonts (GUI `16 MiB` cap, `FYRE-FONT-001`/`002`; TUI explicit skip), async images (downsampling or TUI half-block `▀`/`▄`), reduced-motion sync, 1,024-key diagnostic dedup ring across all 22 `FYRE-*` codes, and DevTools/MCP C ABI/JNI lifecycle.

## 3. Showcase & Visual Verification (§12.2)
- [ ] **16-Route Zero-Diagnostic Sweep:** All 16 canonical showcase routes load, render, and switch cleanly with **0 unexpected `FYRE-*` warnings or errors** (excluding intentional triggers on `/resiliency`).
- [ ] `/device-native` (or `/desktop-native` / `/terminal-native`) updates dynamically from real RFC 9110 `Accept` negotiation across every supported device family / preset.
- [ ] `/vss` renders external `text/<dialect>+vss` + `@import /styles/tokens.vss` (`text/vss`) + inline `<style>` with live incremental style diffs.
- [ ] Live 3-tab syntax-highlighted Source Inspector (`VML` · `<dialect>.vss` · `tokens.vss`) + Copy button opens, switches tabs, copies, and dismisses cleanly.
- [ ] `--route /path` launches directly into any route via `./scripts/run-showcase.sh`, and `./scripts/benchmark.sh` runs cleanly in Release mode.
- [ ] **Live Visual Verification:** Real running window/simulator/emulator/terminal inspected with eyes (not just unit tests).

## 4. Release Hardening, Branding & Repository Polish (§11.4 & §12.2)
- [ ] **0 compiler warnings** and **0 linter warnings** under strict flags.
- [ ] **0 DEBUG / DevTools / MCP symbol leaks** in Release binaries (verified via `nm` / `strings` / R8 rules).
- [ ] **Race & memory safety clean** (`-race`, sanitizers, strict concurrency, or leak assertions).
- [ ] `README.md` features the adaptive dark/light Fyre lockup `<picture>` header (`fyre-project/fyre-brand`), quick start, runner & benchmark commands, and links to `SPEC.md`, `vml-spec`, `vss-spec`, `crane-mock`, and `crane`.
- [ ] Native platform app/window icons & TV banners generated from `fyre-project/fyre-brand` (Faceted Glass Planes mark) + clean `.gitignore`.
