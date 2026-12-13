# Fyre Native Client Specification

**Version:** 1.0 (Draft)  
**Companion Specifications:** [VML 2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) · [VSS 1.0](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md) · [Crane Mock C ABI](https://github.com/fyre-project/crane-mock/blob/main/include/crane_mock.h)

---

## 1. Purpose & Core Architecture

A **Fyre Native Client** is a thin, idiomatic native UI rendering runtime that connects **Crane** (or the shared Zig **[`crane-mock`](https://github.com/fyre-project/crane-mock)** engine during development and testing) to a real native UI toolkit (SwiftUI, Jetpack Compose, Qt Quick, Ratatui, Bubble Tea, WinUI 3, GTK 4, Slint, Flutter, etc.).

Every conformant Fyre client splits into three clean layers:

```text
┌────────────────────────────────────────────────────────────────────┐
│ 1. Bridge Adapter (`fyre-bridge`)                                  │
│    Thin FFI/JNI binding over `fyre-project/crane-mock`             │
│    • Zero hand-written VML/VSS parsers or mock hosts               │
│    • Encodes/decodes FYRE_WIRE_V1 binary commits & events          │
│    • Exposes idiomatic `FyreEngineHost` interface so real Crane    │
│      swaps in cleanly without changing upper runtime layers        │
├────────────────────────────────────────────────────────────────────┤
│ 2. Native Runtime (`fyre-<dialect>`)                               │
│    • `FyreEngine`, `FyreTabSession`, `FyreNodeStore`, `FyreNode`   │
│    • `FyreElementRegistry` (exact case-sensitive PascalCase tags)  │
│    • Native `ModifierParser` (LRU-cached, bounds/NaN-safe, §11)    │
│    • `NavigationCoordinator`, Dialogs, Focus/A11y, Fonts & Media   │
│    • 4-tier `<head>` Lifecycle Templates & Offline PWA UX          │
│    • Structured `FyreDiagnostics` (zero crashes on malformed VML)  │
├────────────────────────────────────────────────────────────────────┤
│ 3. Showcase & Tooling (`fyre-showcase-kit` + app + scripts/)       │
│    • 14–16 interactive showcase screens + Device-Native demos      │
│    • Live 3-tab Source Inspector (`VML` · `<dialect>.vss` · tokens)│
│    • `--route /path` deep-link CLI flag & `scripts/run-showcase.sh`│
│    • Faceted Glass Planes brand assets from `fyre-project/fyre-brand`│
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. Dialect Normalization Rule

Every Fyre client MUST normalize under **one single lowercase `<dialect>` token** across all wire contracts, media types, doctypes, and package names:

| Artifact | Canonical Form | Example (`winui`) |
| --- | --- | --- |
| Repository & Package | `fyre-<dialect>` | `fyre-winui` |
| VML Media Type (RFC 6839) | `text/<dialect>+vml` | `text/winui+vml` |
| Legacy Alias (Accepted on parse) | `application/<dialect>+vml` | `application/winui+vml` |
| Doctype Preamble | `<!doctype <dialect>+vml>` | `<!doctype winui+vml>` |
| VSS Dialect Media Type | `text/<dialect>+vss` | `text/winui+vss` |
| Shared Token Stylesheet | `text/vss` | `text/vss` |
| Capability `dialect` ID | `"<dialect>"` | `"winui"` |

NEVER mix two names for the same ecosystem (e.g., `jetpack` vs `compose` — everything normalizes under `jetpack`).

---

## 3. Bridge Contract (`fyre-bridge` over `crane-mock`)

Clients MUST NOT re-implement VML XML parsing, VSS 1.0 Core parsing/cascading, RFC 9110 `Accept` parsing, `GeometrySnapshot` hit-testing, or mock host state machines in the client language. Instead:

1. Link the pre-built compiled binary from **[`fyre-project/crane-mock`](https://github.com/fyre-project/crane-mock)** (`dist/` or GitHub Release) and ship a `scripts/sync-crane-mock.sh` refresh script.
2. Implement the deterministic **`FYRE_WIRE_V1`** binary encoder/decoder (zero third-party serialization dependencies; iterative pre-order `SubtreeNode` decode safe to 2,000+ depth; exact `uint64` / `f64` fidelity).
3. Define an idiomatic `FyreEngineHost` protocol/trait/interface so both `LocalVMLMockHost` (backed by `crane_mock_host_t *` mode 0), `ProgrammaticMockHost` (mode 1), and future real Crane share one client contract.
4. Always free owned buffers via `crane_bytes_free` and never call back into `crane_mock_host_*` re-entrantly from inside an `on_event` callback if your language runtime holds an outer lock.

---

## 4. Runtime & Rendering Requirements

### 4.1 Atomic Tree Store (`FyreNodeStore`)
- Apply sequenced `RenderCommit` batches atomically (`sequence == 0` rejected; `u64.max -> 1` wraparound supported).
- Handle all 13 `RenderOp` mutations (`resetDocument`, `insertSubtree`, `removeNode`, `setAttribute`, `removeAttribute`, `setText`, `setControlState`, `setFocus`, `setInteractionStates`, `scrollTo`, `scrollIntoView`, `setResolvedStyles`, `setInternedStyles`).
- Use iterative DFS teardown so dropping 2,000-deep trees never overflows the call stack.
- Maintain fine-grained reactive invalidation (only affected native widgets/nodes re-render on incremental commits).

### 4.2 Exact Case-Sensitive Elements & Graceful Degradation
- Element tag names MUST match the target UI framework's canonical **PascalCase** names (`<VStack>`, `<Column>`, `<Button>`, `<TextField>`, `<Table>`).
- Unregistered tags MUST NOT crash: emit `FYRE-TAG-001` (or `FYRE-TAG-002` with a case-insensitive suggestion like `"Did you mean <VStack>?"`) and render children transparently.
- Throwing/panicking view builders MUST be isolated (`FYRE-VIEW-001`).

### 4.3 Native Modifier Parser & VSS §11 Conformance
- Parse the target toolkit's real native modifier syntax (`style="..."` and VSS resolved statements) with a zero-dependency lexer/parser + bounded LRU cache (reject oversized >32 KB styles before caching).
- Sanitize `NaN`, `±Infinity`, negative extents, and inverted numeric ranges (`FYRE-ATTR-001`).
- Publish `FyreDialectCapabilities` (`dialect`, `supportedElements`, `supportedModifiers`, and optional `supportsModifierSignature` probe) to the host at startup so VSS `@supports (...)` evaluates accurately.
- Apply dialect-specific post-processing (VSS 1.0 §11) where required by the UI toolkit (e.g., SwiftUI Text/Image/Shape modifiers before View modifiers; Material 3 container/text props extracted before Compose `Modifier` chains).

### 4.4 Bidirectional Form Controls & Interactive Events
- Treat `FyreNode` (`controlState` + `attributes`) as the authoritative host-synced state; keep transient local editing drafts (cursor/IME composition) synchronized and reconcile server rollbacks cleanly.
- Dispatch `FyreInputEvent` (`activate`, `editControl`, `key`, `ime`, `focus`, `hover`, `customEvent`, `attributeMutation`) back to `FyreEngineHost`.
- Support all primary input modalities of the target devices (touch, mouse/pointer click + scroll wheel, keyboard tab/arrow navigation, TV D-pad focus ring, watch crown, or spatial gaze/pinch).

### 4.5 RFC 9110 `Accept` Device Negotiation & Live Environment Sync
- Serialize live device/environment metadata into `Accept: text/<dialect>+vml; ...`:
  - **Universal parameters:** `target`, `os`, `locale`, `dir` (`ltr|rtl`), `color-scheme` (`light|dark|system`), `contrast` (`standard|increased`), `reduced-motion`, `input`, `scale`, `width`, `height`.
  - **Device-family parameters (as applicable):** `orientation`, `h-size`, `v-size`, `gamut`, `dynamic-type`, `bold-text`, `spatial`, `tz`, `calendar`, `measure`, `hour-cycle` (mobile/spatial); `compositor`, `theme`, `tiling` (desktop/WM); `cols`, `rows`, `color-depth`, `unicode`, `mouse` (TUI).
- Re-sync live changes at runtime via `setClientProfile` & `setViewport` so VSS `@media` rules update incrementally without reloading the page.

### 4.6 4-Tier `<head>` Lifecycle Templates & Offline PWA UX
Implement the VML 2.0 §5 cascade for `launch`, `connecting`, `disconnected`, and `error` states:
1. **Tier 1:** Live `<head>` template extracted from the current document.
2. **Tier 2:** Per-origin persisted `<head>` cache (bounded ≤ 128 KB per origin).
3. **Tier 3:** App-bundled lifecycle templates.
4. **Tier 4:** Built-in toolkit fallback UI.

Support `presentation="automatic|overlay|replace"`, zero-JS `<Button action="retry|reload|back">`, and `<Text context="errorMessage|statusCode|failedURL" />`.

### 4.7 Navigation, Modals, Dialogs, Accessibility & Media
- Session history (`navigate`, `reload`, `goBack`, `goForward`, `goHistory(delta)`, `popToRoot`) and presentation hints (`push`, `replace`, `sheet`, `fullScreenCover`, `popToRoot`).
- Modal dialogs (`alert`, `confirm`, `prompt`) matched by `requestID`.
- WAI-ARIA role/label/state bridging and programmatic focus sync.
- Remote fonts (`@font-face` / `<FontFace>`) and async images (`<AsyncImage>` with `loading`/`error` slots) where supported by the target platform.

### 4.8 Stable `FyreDiagnostics` Error Taxonomy
Every client emits structured diagnostics using consistent codes:
- `FYRE-TAG-001` / `FYRE-TAG-002`: Unknown tag / casing typo suggestion
- `FYRE-MOD-001`..`004`: Unknown modifier, invalid arg, context ordering violation, syntax/budget cap
- `FYRE-ATTR-001`: Invalid/non-finite attribute sanitized
- `FYRE-VIEW-001`: View builder fault isolated
- `FYRE-EVT-001` / `FYRE-EVT-002`: Event payload error or stale node activation
- `FYRE-NAV-003`: Non-blocking navigation failure banner with Retry/Dismiss

---

## 5. Showcase, Tooling & Brand Requirements

1. **Interactive Showcase (`14–16` screens):** Covers Overview, Device Native (`Accept` live negotiation + form-factor demos), Layout, Typography & Fonts, Forms & Controls, Lists & Collections, Navigation & Modals, Visual & Shapes, Motion & Animations (or Canvas/Graphics for TUI), VSS 1.0 (external dialect `.vss` + `@import` `tokens.vss` + inline `<style>`), Lifecycle & Offline, Accessibility & Focus, Diagnostics & Resiliency, and Benchmark / Diff Stress.
2. **Live Source Inspector:** Displays the active screen's raw `VML`, dialect `.vss`, and shared `tokens.vss` (with syntax highlighting where appropriate).
3. **Direct Route Deep-Link (`--route /path`):** Enables instant launch and automated screenshot capture of any showcase screen.
4. **Multi-Device Runner (`scripts/run-showcase.sh`):** One-command build, test, and device-family launch script.
5. **Brand Identity (`fyre-project/fyre-brand`):** Adaptive dark/light `<picture>` README lockup header + native platform icons/banners/window icons using the Faceted Glass Planes mark.

---

## 6. Release Verification Gates

Before publishing a new Fyre client to `fyre-project`:
- **0 compiler warnings** and **0 linter warnings** (strict concurrency / `-D warnings` / `allWarningsAsErrors` / `-Wall -Wextra`).
- **Full automated test suite green** covering bridge FFI parity, node store, modifier parser, adversarial fuzzing, VSS 1.0 conformance, lifecycle templates, navigation, and every showcase route rendering with zero unexpected diagnostics.
- **Race/memory safety verified** (`-race`, sanitizers, or leak assertions).
- **Live visual verification** on real simulator/emulator/window/terminal across primary device targets.
- Clean greenfield `README.md` linking `vml-spec`, `vss-spec`, `crane-mock`, and `client-spec`.
