# Fyre Native Client Specification

**Version:** 1.1.0  
**Status:** Living Normative Specification (supersedes `CLIENT_SPEC.md` v1.0 Draft)  
**Media Types:** `text/<dialect>+vml` · `text/<dialect>+vss` · `text/vss`  
**Wire Protocol:** `FYRE_WIRE_V1` (`0x46595201`) · `crane-mock` C ABI `v0.2.0`  
**Companion Specifications:** [View Markup Language (VML) 2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) · [View Style Sheets (VSS) 1.0](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md) · [Crane Mock C ABI (`crane_mock.h`)](https://github.com/fyre-project/crane-mock/blob/main/include/crane_mock.h) · [Crane Platform Protocol](https://github.com/fyre-project/crane)

---

## Abstract

A **Fyre Native Client** is a thin, idiomatic native UI rendering runtime that connects the **Crane** web engine (or the shared Zig **[`crane-mock`](https://github.com/fyre-project/crane-mock)** core engine during development, testing, and showcase execution) to a real native UI toolkit — such as SwiftUI, Jetpack Compose, Qt 6 Quick, Ratatui, Bubble Tea, WinUI 3, GTK 4, Slint, or Flutter.

Whereas [VML 2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) defines the document markup and [VSS 1.0](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md) defines the stylesheet cascade, **this specification defines the complete engineering contract of the native client itself**:

1. How a client boots, registers its truthful native UI vocabulary as first-class **Custom Elements** in Crane (`DialectManifest`), and negotiates device profiles over RFC 9110 `Accept`.
2. How the `fyre-bridge` layer exchanges atomic `RenderCommit` batches, bidirectional `FyreInputEvent`s, and live `GeometrySnapshot` measurements over `FYRE_WIRE_V1` with zero-unwind FFI safety, non-blocking UI threads, deterministic resource hygiene, and in-place incremental widget reconciliation.
3. How the client separates engine-owned VML/VSS parsing from truthful native modifier execution (`@supports`), custom view/modifier/function extensibility, and live **privacy-isolated opt-in capability modules**.
4. How navigation stacks, frozen snapshots, modal dialogs, genuinely rendered 4-tier `<head>` offline lifecycle templates, media/fonts, native OS/HiDPI display craft, WAI-ARIA accessibility, `FYRE-*` diagnostics, DevTools/MCP, release hardening gates, and multi-frame interactive conformance tests + the 16-route showcase guarantee uniform quality across every platform family from Apple Vision Pro to monochrome SSH terminals.

### Document Status & Conformance Keywords

This document is a **Living Specification** evolved alongside Fyre reference clients and Crane (see [§12.3 Living Specification Evolution Governance](#123-living-specification-evolution-governance)).

The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `NOT RECOMMENDED`, `MAY`, and `OPTIONAL` in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174).

---

## Table of Contents

1. [Architecture, Layering & Conformance Profiles](#1-architecture-layering--conformance-profiles)
   - [1.1 Four-Layer Client Architecture](#11-four-layer-client-architecture)
   - [1.2 Conformance Classes](#12-conformance-classes)
   - [1.3 Unsupported-Feature Skip Rule & Graceful Degradation](#13-unsupported-feature-skip-rule--graceful-degradation)
   - [1.4 Reference 5-Client Conformance Matrix](#14-reference-5-client-conformance-matrix)
2. [Dialect Normalization, Media Types & RFC 9110 Content Negotiation](#2-dialect-normalization-media-types--rfc-9110-content-negotiation)
   - [2.1 Single-Token Dialect Normalization](#21-single-token-dialect-normalization)
   - [2.2 Normative RFC 9110 `Accept` Parameter Catalog](#22-normative-rfc-9110-accept-parameter-catalog)
   - [2.3 Live Runtime Environment Synchronization](#23-live-runtime-environment-synchronization)
3. [Boot-Time Crane Registration & Custom Element Protocol](#3-boot-time-crane-registration--custom-element-protocol)
   - [3.1 Process, Browser & Dialect Boot Sequence](#31-process-browser--dialect-boot-sequence)
   - [3.2 Content-Type Classification & Case-Preserving XML/VML Parsing in Crane](#32-content-type-classification--case-preserving-xmlvml-parsing-in-crane)
   - [3.3 Dialect-Scoped `CustomElementRegistry` Semantics](#33-dialect-scoped-customelementregistry-semantics)
   - [3.4 Normative `DialectManifest` Schema, C ABI & `FYRE_WIRE_V1` Binary Format](#34-normative-dialectmanifest-schema-c-abi--fyre_wire_v1-binary-format)
   - [3.5 Boot-Time Immutability & Pre-Start Registration Contract](#35-boot-time-immutability--pre-start-registration-contract)
   - [3.6 Layout & Geometry Coupling (`platform-protocol.md` §6.9)](#36-layout--geometry-coupling-platform-protocolmd-69)
4. [Engine, Session, Tree Store & Wire Bridge API](#4-engine-session-tree-store--wire-bridge-api)
   - [4.1 Core Runtime Object Contracts](#41-core-runtime-object-contracts)
   - [4.2 Normative Wire Enumerations & Payloads (`FYRE_WIRE_V1`)](#42-normative-wire-enumerations--payloads-fyre_wire_v1)
   - [4.3 Threading, Locking, FFI & Resource Safety Invariants](#43-threading-locking-ffi--resource-safety-invariants)
   - [4.4 Atomic Commits, Incremental Reconciliation, Stack Safety, Memory Pressure & Application Lifecycle](#44-atomic-commits-incremental-reconciliation-stack-safety-memory-pressure--application-lifecycle)
5. [VML 2.0 Client-Side Parsing, Sanitization & Responsibility Boundary](#5-vml-20-client-side-parsing-sanitization--responsibility-boundary)
   - [5.1 Crane Core vs. Native Client Parsing Boundary](#51-crane-core-vs-native-client-parsing-boundary)
   - [5.2 Cold-Start `<head>` Envelope Extraction](#52-cold-start-head-envelope-extraction)
   - [5.3 `SafeAttributes` Sanitization Contract](#53-safeattributes-sanitization-contract)
   - [5.4 Case-Sensitive Tag Lookup, Fault Isolation & Frozen Snapshots](#54-case-sensitive-tag-lookup-fault-isolation--frozen-snapshots)
6. [VSS 1.0 Dialect Parsing, Modifier Engine & `@supports` Contract](#6-vss-10-dialect-parsing-modifier-engine--supports-contract)
   - [6.1 Crane VSS Core vs. Native Dialect `ModifierParser` Boundary](#61-crane-vss-core-vs-native-dialect-modifierparser-boundary)
   - [6.2 Lexer/Parser Architecture, LRU Cache & Security Budgets](#62-lexerparser-architecture-lru-cache--security-budgets)
   - [6.3 Value Resolution (`SyntaxConvertible`) & VSS §11 Partitioning](#63-value-resolution-syntaxconvertible--vss-11-partitioning)
   - [6.4 Lock-Free `@supports` Probe Callback & Memoization](#64-lock-free-supports-probe-callback--memoization)
7. [Client Extensibility APIs (Custom Views, Modifiers, Styles & JS Bindings)](#7-client-extensibility-apis-custom-views-modifiers-styles--js-bindings)
   - [7.1 Custom Views & Elements](#71-custom-views--elements)
   - [7.2 Custom Modifiers](#72-custom-modifiers)
   - [7.3 Custom Stylesheets & Token Overlays](#73-custom-stylesheets--token-overlays)
   - [7.4 Two-Way Native Bindings (`$binding`), `attr()`, `CustomEvent` & `NativeFunction`](#74-two-way-native-bindings-binding-attr-customevent--nativefunction)
8. [Client Capabilities & Privacy-Isolated Module Architecture](#8-client-capabilities--privacy-isolated-module-architecture)
   - [8.1 Capability Registry & Host Invocation Bridge](#81-capability-registry--host-invocation-bridge)
   - [8.2 Standard Capability IDs & Resource Fetchers](#82-standard-capability-ids--resource-fetchers)
   - [8.3 Reference 5-Client Capability Support Matrix](#83-reference-5-client-capability-support-matrix)
   - [8.4 Mandatory Build-Time Privacy Isolation Audit Gate](#84-mandatory-build-time-privacy-isolation-audit-gate)
9. [Navigation, History, Modals, Dialogs & 4-Tier Lifecycle / PWA Offline](#9-navigation-history-modals-dialogs--4-tier-lifecycle--pwa-offline)
   - [9.1 `NavigationCoordinator`, History & Frozen Back-Stack Snapshots](#91-navigationcoordinator-history--frozen-back-stack-snapshots)
   - [9.2 Modal Presentations & FIFO Dialogs](#92-modal-presentations--fifo-dialogs)
   - [9.3 4-Tier `<head>` Lifecycle Template Cascade & Per-Origin Disk Cache](#93-4-tier-head-lifecycle-template-cascade--per-origin-disk-cache)
   - [9.4 PWA-Aware Connectivity, Reachability & Zero-JS Offline Actions](#94-pwa-aware-connectivity-reachability--zero-js-offline-actions)
10. [Media, Remote Fonts, Animations, Accessibility, Focus, Scroll & Geometry](#10-media-remote-fonts-animations-accessibility-focus-scroll--geometry)
    - [10.1 Remote Web Fonts (`FyreFontRegistry`)](#101-remote-web-fonts-fyrefontregistry)
    - [10.2 Asynchronous Media (`FyreImageLoader` & `<AsyncImage>`)](#102-asynchronous-media-fyreimageloader--asyncimage)
    - [10.3 Declarative Animations & Reduced Motion](#103-declarative-animations--reduced-motion)
    - [10.4 WAI-ARIA Accessibility, Bidirectional Focus, Scroll & Live Geometry](#104-wai-aria-accessibility-bidirectional-focus-scroll--live-geometry)
    - [10.5 Native OS & Display Craft Contract](#105-native-os--display-craft-contract)
11. [Diagnostics Taxonomy, DevTools, MCP & Release Hardening](#11-diagnostics-taxonomy-devtools-mcp--release-hardening)
    - [11.1 Normative `FYRE-*` Diagnostic Catalog](#111-normative-fyre--diagnostic-catalog)
    - [11.2 Deduplication Ring, Logging Sink & `stderr` Mirroring](#112-deduplication-ring-logging-sink--stderr-mirroring)
    - [11.3 DevTools, MCP Server & Debug-Only Inspection Overlays](#113-devtools-mcp-server--debug-only-inspection-overlays)
    - [11.4 Mandatory Release Hardening Gates](#114-mandatory-release-hardening-gates)
12. [Conformance Test Suite, Showcase Standard & Evolution Governance](#12-conformance-test-suite-showcase-standard--evolution-governance)
    - [12.1 Mandatory Conformance Test Categories](#121-mandatory-conformance-test-categories)
    - [12.2 16-Route Showcase Standard, Tooling, Starter App & Branding](#122-16-route-showcase-standard-tooling-starter-app--branding)
    - [12.3 Living Specification Evolution Governance](#123-living-specification-evolution-governance)

---

## 1. Architecture, Layering & Conformance Profiles

### 1.1 Four-Layer Client Architecture

Every conformant Fyre client MUST organize its codebase and package/target graph into **four strictly separated layers** so that the browser engine can be swapped (from `crane-mock` to real Crane) without modifying upper runtime layers, and so that privacy-sensitive OS frameworks are never pulled into applications that do not opt in:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 4: Showcase & Developer Tooling                                        │
│   `fyre-showcase-kit` · Showcase App · `Example/FyreStarter` · `scripts/`    │
│   • 16 interactive VML 2.0 + VSS 1.0 showcase screens                        │
│   • 3-tab syntax-highlighted Source Inspector (`VML` · `<d>.vss` · tokens)   │
│   • `--route /path` deep-link CLI flag · `run-showcase.sh` · `benchmark.sh`  │
│   • Faceted Glass Planes brand assets (`fyre-project/fyre-brand`)            │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 3: Privacy-Isolated Opt-In Capability Modules (Separate Targets)       │
│   `fyre-location` · `fyre-motion` · `fyre-notifications` · (camera/bio/...)  │
│   • NEVER linked by Layer 1 or Layer 2                                       │
│   • Registered explicitly by host app via `engine.registerCapability(...)`   │
│   • Audited in Release builds (`otool -L` / `aapt2` / CMake link checks)     │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 2: Native Runtime (`fyre-<dialect>`)                                   │
│   • `FyreEngine`, `FyreTabSession`, `FyreNodeStore`, `FyreNode`              │
│   • `FyreElementRegistry` (exact case-sensitive PascalCase tags + manifest)  │
│   • Native `ModifierParser` (LRU-cached, bounded DoS caps, VSS §11)          │
│   • `NavigationCoordinator`, Dialogs, Focus/A11y, Fonts & Async Media        │
│   • 4-Tier `<head>` Lifecycle Templates & Offline PWA UX                     │
│   • Built-in privacy-safe capabilities (`clipboard`, `filePicker`, `share`,  │
│     `haptics`) + structured `FyreDiagnostics` (`FYRE-*`)                     │
├──────────────────────────────────────────────────────────────────────────────┤
│ Layer 1: Bridge Adapter (`fyre-bridge`)                                      │
│   Thin FFI/JNI/cgo binding over `fyre-project/crane-mock` (or real `crane`)  │
│   • ZERO hand-written VML XML parsers, VSS Core cascades, or mock hosts      │
│   • Lossless iterative `FYRE_WIRE_V1` encoder/decoder                        │
│   • Idiomatic `FyreEngineHost` interface + `GeometrySnapshot` wrapper        │
└──────────────────────────────────────────────────────────────────────────────┘
```

Layer dependency direction MUST be strictly acyclic:
- **Layer 1 (`fyre-bridge`)** depends ONLY on the native engine binary (`libcrane_mock` / `CraneMock.xcframework` / `libcrane`) and host language standard library.
- **Layer 2 (`fyre-<dialect>`)** depends on Layer 1 and the target UI toolkit. Layer 2 MUST NOT depend on Layer 3 or Layer 4.
- **Layer 3 (`fyre-location`, `fyre-motion`, `fyre-notifications`, ...)** depends on Layer 1 (capability protocols/interfaces) and OS privacy frameworks (`CoreLocation`, `CoreMotion`, `UserNotifications`, Android `FusedLocationProviderClient` / `SensorManager` / `NotificationManagerCompat`, Qt Positioning / Sensors / DBus).
- **Layer 4 (`fyre-showcase-kit`, showcase executable, `Example/FyreStarter`)** depends on Layer 2 (and MAY optionally depend on Layer 3 for showcase demos if isolated from the core library target).

### 1.2 Conformance Classes

Fyre clients declare one or more **Conformance Classes** corresponding to their physical device families and toolkit capabilities:

| Conformance Class | Representative Targets | Primary Input Modalities | Visual / Media Characteristics |
|---|---|---|---|
| **GUI Mobile / Desktop** | `ios`, `ipados`, `macos`, `android`, `omarchy`, `linux`, `windows` | Touch, pointer/mouse, trackpad, scroll wheel, keyboard shortcuts | Full vector graphics, remote TTF/OTF fonts, async bitmap decoding, native sheets/dialogs, multi-window (desktop/tablet) |
| **Spatial / XR** | `visionos`, `android-xr` | Gaze, indirect/direct pinch, hand tracking, pointer | Spatial volumes (`spatial=window\|volume\|immersive`), 3D scenes (`<RealityView>`, `<Model3D>`), glass materials, depth ornaments |
| **TV / Wearable** | `tvos`, `watchos`, `android-tv`, `wear-os` | 10-foot D-pad focus engine, Siri Remote, rotary crown/bezel, compact touch | Focus-first navigation rings (TV), single-window constraint (no multi-window popups), compact vertical stacks (watch), no arbitrary file picker |
| **TUI / Terminal** | `ratatui`, `bubbletea` (`terminal`, `ssh`, `narrow`, `mono`) | Keyboard (`Tab`, arrows, shortcuts), optional SGR mouse click & scroll wheel | Character-cell grid (`cols` × `rows`), ANSI/256/truecolor degradation, Braille/Unicode block graphics, OSC 52/9/99 terminal escape capabilities |

### 1.3 Unsupported-Feature Skip Rule & Graceful Degradation

Because Fyre spans every native UI ecosystem from spatial headsets to headless SSH terminals, clients MUST follow the **Unsupported-Feature Skip Rule**:

1. **Permitted Skips (Hardware / OS / Toolkit Absent):** A conformant client MAY skip implementing a specific feature or capability **only** when the underlying OS, hardware, or UI toolkit genuinely lacks the primitive (for example: runtime SFNT font installation in a terminal emulator, rotary-crown input on a desktop PC, multi-window scenes on tvOS/watchOS, or hardware haptics/accelerometer sensors on a headless Linux desktop).
2. **Mandatory Graceful Degradation (NEVER Crash):** Whenever a VML document or VSS stylesheet invokes an element, modifier, attribute, capability, or media format that is skipped or unsupported on the active target:
   - The client MUST NOT crash, abort, panic, or drop sibling subtrees.
   - Unknown elements MUST emit `FYRE-TAG-001` (or `FYRE-TAG-002` when a case-insensitive match exists) and render their child elements transparently.
   - Unsupported modifiers MUST emit `FYRE-MOD-001` (or evaluate to `false` in `@supports (...)`) and skip only the unsupported modifier statement.
   - Unsupported capabilities MUST NOT be listed in `DialectManifest.capability_ids` and, if invoked via JS/RPC, MUST return a structured JSON error payload (never terminate the process).
   - Unsupported media/font directives MUST degrade to safe text/alt fallbacks (`<AsyncImage>` renders its `phase.failure` slot or `alt` text; `<FontFace>` on TUI logs informational skip or no-ops cleanly).
3. **Mandatory Cross-Class Core (NEVER Skippable):** Every conformant client — regardless of Conformance Class — MUST implement:
   - Single-token dialect normalization (§2)
   - Boot-time truthful `DialectManifest` registration & exact case-preserving tag lookup (§3)
   - All 13 `RenderOp`s, all 8 `FyreInputEvent`s, all 8 `ControlState` schemas, atomic commit sequencing, iterative 2,000-depth stack safety, in-place incremental widget reconciliation with cursor/IME preservation, durable bindings, zero-unwind FFI safety, and non-blocking UI threads (§4)
   - `SafeAttributes` sanitization (`FYRE-ATTR-001`, including `<Link>` URL validation) and view fault isolation (`FYRE-VIEW-001`) (§5)
   - Bounded, LRU-cached native `ModifierParser` + truthful lock-free `@supports` probe callback (§6)
   - Extensibility APIs for custom views, custom modifiers, custom stylesheets, `$binding`, `CustomEvent`, and `NativeFunction` (§7)
   - Live capability registry using canonical `fyre.*` IDs wired to real OS/terminal I/O and the host invocation hook (§8)
   - `NavigationCoordinator`, history traversal, dialogs, and genuinely rendered 4-tier `<head>` lifecycle templates with async per-origin disk cache (§9)
   - WAI-ARIA metadata preservation, bidirectional focus, scroll metrics, live `GeometrySnapshot` updates, and Native OS & Display Craft standards (§10)
   - Structured `FYRE-*` diagnostics + DevTools/MCP bridge + Release hardening gates (§11)
   - 11-category conformance test suite (including multi-frame interactive UI verification) + 16-route showcase + starter app (§12)

### 1.4 Reference 5-Client Conformance Matrix

The five reference Fyre clients establish the verified baseline across all Conformance Classes:

| Feature Area | `fyre-swiftui` (Swift 6) | `fyre-jetpack` (Kotlin) | `fyre-qt` (C++20 / QML) | `fyre-ratatui` (Rust) | `fyre-bubbletea` (Go) |
|---|---|---|---|---|---|
| **Dialect Token** | `swiftui` | `jetpack` | `qt` | `ratatui` | `bubbletea` |
| **Conformance Classes** | GUI Mobile/Desktop, Spatial/XR, TV, Wearable | GUI Mobile/Desktop, Spatial/XR, TV, Wearable | GUI Desktop / Embedded | TUI / Terminal | TUI / Terminal |
| **`crane-mock` Binding** | `CraneMock.xcframework` (Swift C-interop) | Pure-Zig JNI (`libcrane_mock.so` / `.dylib`) | Static `libcrane_mock.a` (CMake) | Static `libcrane_mock.a` (`extern "C"`) | Static `libcrane_mock.a` (`cgo`) |
| **Boot `DialectManifest`** | Full (`crane_mock_host_register_dialect_manifest`) | Full (JNI `nativeHostRegisterDialectManifest`) | Full (`crane_mock_host_register_dialect_manifest`) | Full (`crane_mock_host_register_dialect_manifest`) | Full (`crane_mock_host_register_dialect_manifest`) |
| **Remote Web Fonts** | CoreText (`FyreFontRegistry`, TTF/OTF/TTC) | Android `Typeface.createFromFile` (TTF/OTF) | `QFontDatabase::addApplicationFont` (TTF/OTF) | Skipped (terminal emulator owns fonts) | Skipped (terminal emulator owns fonts) |
| **Async Images** | `FyreImageLoader` + CGImage downsampling | `FyreImageLoader` + Coil/BitmapFactory | `FyreImageLoader` + `QImage` scaling | Half-block `▀`/`▄` truecolor + ASCII/alt fallback | Half-block `▀`/`▄` truecolor + ASCII/alt fallback |
| **Declarative Motion** | Native springs, keyframes, phases, reduced-motion | Coroutine `AnimatedBox`/Keyframe/Phase, reduced-motion | Qt Quick transitions/easings, reduced-motion | Frame-tick transitions/spinners, reduced-motion | Tea `Tick` transitions/spinners, reduced-motion |
| **Multi-Window** | macOS/iPadOS/iOS/visionOS (`FyreWindowCoordinator`); fallback on tvOS/watchOS | Tablet/Foldable/XR; fallback on Wear/TV | Full multi-window (`FyreWindowCoordinator`) | Skipped (single terminal surface; tab fallback) | Skipped (single terminal surface; tab fallback) |
| **Opt-In Privacy Modules** | `FyreLocation`, `FyreMotion`, `FyreNotifications` | `:fyre-location`, `:fyre-motion`, `:fyre-notifications` | `fyre-location`, `fyre-motion`, `fyre-notifications` | N/A (terminal escape-sequence capabilities only) | N/A (terminal escape-sequence capabilities only) |
| **Showcase / Starter** | 16 routes + `Example/FyreStarter` | 16 routes + `Example/FyreStarter` | 16 routes + `Example/FyreStarter` | 16 routes + `examples/fyre_starter.rs` | 16 routes + `examples/fyre-starter` |

---

## 2. Dialect Normalization, Media Types & RFC 9110 Content Negotiation

### 2.1 Single-Token Dialect Normalization

Every Fyre client MUST normalize under **one single lowercase `<dialect>` token** matching `^[a-z][a-z0-9-]*$`. Clients MUST NOT mix ecosystem names and view-toolkit names (for example, Android uses `jetpack` uniformly across every artifact and never mixes `jetpack` with `compose`).

| Artifact | Canonical Form | Valid Example (`winui`) |
|---|---|---|
| Repository & Core Package | `fyre-<dialect>` | `fyre-winui` |
| VML Media Type (RFC 6838 / 6839) | `text/<dialect>+vml` | `text/winui+vml` |
| Legacy VML Alias (MUST accept on parse) | `application/<dialect>+vml` | `application/winui+vml` |
| VML Doctype Preamble | `<!doctype <dialect>+vml>` | `<!doctype winui+vml>` |
| Dialect VSS Media Type | `text/<dialect>+vss` | `text/winui+vss` |
| Shared Dialect-Agnostic Token Sheet | `text/vss` | `text/vss` |
| `DialectManifest.dialect` / Capability ID | `"<dialect>"` | `"winui"` |

When parsing incoming `Accept` or `Content-Type` headers, both Crane and client bridges MUST treat `application/<dialect>+vml` as an alias for `text/<dialect>+vml` (VML 2.0 §4.1), while ALWAYS emitting `text/<dialect>+vml` in outbound requests.

### 2.2 Normative RFC 9110 `Accept` Parameter Catalog

Clients MUST construct their live `FyreClientProfile` and serialize it through `crane_accept_format` (RFC 9110 §5.6.4 parameter quoting — values containing non-token characters such as `/` in `America/New_York` MUST be double-quoted).

#### Universal Parameters (ALL Clients)

| Parameter | Format / Allowed Values | Runtime Mutable? | Notes |
|---|---|---|---|
| `target` | Device target token (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`, `android`, `androidtv`, `wearos`, `androidxr`, `omarchy`, `linux`, `windows`, `terminal`, ...) | No (or preset override) | Primary device/OS target identifier |
| `os` | `<major>.<minor>` (e.g., `26.0`, `15.0`, `6.12`) | No | OS or runtime version |
| `input` | `touch` \| `pointer` \| `focus` \| `crown` \| `gaze` \| `keyboard` | Yes | Primary active input modality |
| `color-scheme` | `light` \| `dark` \| `system` | Yes | Maps to VSS `@media (prefers-color-scheme: ...)` |
| `contrast` | `standard` \| `increased` | Yes | Maps to VSS `@media (prefers-contrast: ...)` |
| `reduced-motion` | `true` \| `false` | Yes | Maps to VSS `@media (prefers-reduced-motion: ...)` |
| `locale` | BCP 47 tag (e.g., `en-US`, `ja-JP`, `ar-SA`) | Yes | Active user locale |
| `dir` | `ltr` \| `rtl` | Yes | Layout direction |
| `scale` | Positive decimal scale factor (e.g., `1`, `2`, `3`) | Yes | Display backing scale / DPR |
| `width` | Non-negative logical width (points/dp/cols) | Yes | Current viewport width |
| `height` | Non-negative logical height (points/dp/rows) | Yes | Current viewport height |

#### Mobile, Tablet, Wearable & Spatial Parameters (As Applicable)

| Parameter | Format / Allowed Values | Runtime Mutable? | Notes |
|---|---|---|---|
| `orientation` | `portrait` \| `landscape` | Yes | Current viewport orientation |
| `h-size` | `compact` \| `regular` | Yes | Horizontal size class |
| `v-size` | `compact` \| `regular` | Yes | Vertical size class |
| `gamut` | `srgb` \| `p3` \| `rec2020` | Yes | Display color gamut |
| `reduced-transparency` | `true` \| `false` | Yes | Accessibility reduced transparency |
| `dynamic-type` | `xSmall`..`xxxLarge`, `accessibility1`..`accessibility5` | Yes | User preferred text size category |
| `bold-text` | `true` \| `false` | Yes | Accessibility bold text preference |
| `spatial` | `window` \| `volume` \| `immersive` | Yes | Omitted on non-spatial targets |
| `tz` | Quoted IANA time zone (e.g., `"America/New_York"`) | Yes | Local time zone |
| `calendar` | BCP 47 calendar identifier (`gregorian`, `japanese`, ...) | Yes | User calendar |
| `measure` | `metric` \| `us` \| `uk` | Yes | Measurement system |
| `hour-cycle` | `h12` \| `h23` | Yes | 12-hour vs 24-hour clock |

#### Desktop Window Manager Parameters (Desktop / Linux / Qt Clients)

| Parameter | Format / Allowed Values | Runtime Mutable? | Notes |
|---|---|---|---|
| `compositor` | `hyprland` \| `kwin` \| `mutter` \| `sway` \| `quartz` \| `dwm` \| `x11` | No | Active display server / compositor |
| `theme` | Lowercase theme token (e.g., `tokyo-night`, `catppuccin`, `gruvbox`, `nord`, `rose-pine`, `kanagawa`) | Yes | Active desktop/compositor theme |
| `tiling` | `true` \| `false` | Yes | Whether window is managed by a tiling WM |

#### Terminal UI Parameters (TUI Clients)

| Parameter | Format / Allowed Values | Runtime Mutable? | Notes |
|---|---|---|---|
| `cols` | Positive integer column count (e.g., `120`) | Yes | Live terminal width in character cells |
| `rows` | Positive integer row count (e.g., `40`) | Yes | Live terminal height in character cells |
| `color-depth` | `truecolor` \| `256` \| `ansi16` \| `mono` | Yes | Active terminal color capability |
| `unicode` | `true` \| `false` | Yes | Box-drawing & Braille Unicode support |
| `mouse` | `true` \| `false` | Yes | SGR mouse tracking active |

### 2.3 Live Runtime Environment Synchronization

Whenever any runtime-mutable OS, window, terminal, or accessibility property changes (window resize, orientation change, dark mode toggle, Dynamic Type change, safe-area/keyboard inset change, desktop theme switch, or tab foreground/background transition), the client MUST push the update to the engine host without forcing a full page reload:

1. **`setClientProfile(profile)`** — Re-serializes the RFC 9110 `Accept` header for all subsequent HTTP/XHR/fetch requests and triggers incremental VSS `@media` recomputation on active tabs.
2. **`setViewport(tabID, viewportMetrics)`** — Updates `{ width, height, scale_factor, refresh_rate_hz }` for CSSOM View, `ResizeObserver`, and `width`/`height` media queries.
3. **`setCSSEnv(tabID, cssEnv)`** — Updates `{ safe_area_top, safe_area_bottom, safe_area_leading, safe_area_trailing, keyboard_inset_bottom, preferred_text_scale }` (advancing Crane's `cssEnvironmentRevision`).
4. **`setPreferences(userPreferences)`** — Updates `{ color_scheme, reduced_motion, high_contrast }` for `prefers-color-scheme`, `prefers-reduced-motion`, and `prefers-contrast`.
5. **`setVisibility(tabID, visible)`** — Updates document system visibility (`document.visibilityState` / `visibilitychange`).

> **Non-Clobbering Resize Invariant (§10.5):** Pushing live OS resize updates (`setViewport` + `setClientProfile`) MUST preserve any active user-selected Light/Dark theme override rather than resetting `color-scheme` back to system/default values.

---

## 3. Boot-Time Crane Registration & Custom Element Protocol

This section specifies the exact, normative protocol by which a Fyre native client registers its UI dialect and native view vocabulary with **Crane** (and `crane-mock` `v0.2.0`) at boot time — turning every built-in and custom native view into a first-class, case-preserving **Custom Element** in Crane's DOM and JavaScript runtime.

### 3.1 Process, Browser & Dialect Boot Sequence

A Fyre client MUST register its `DialectManifest` **after** creating the Crane `Browser` / host instance and **before** navigating any tab to a VML document, so that every native view tag is already bound in the dialect's `CustomElementRegistry` before `CRANE_EVENT_DOCUMENT_START` fires and before any `<script>` executes.

```mermaid
sequenceDiagram
    participant App as Native Client - FyreEngine
    participant Reg as FyreElementRegistry
    participant Host as Crane / crane-mock Host
    participant Parser as Crane VML/XML Parser
    participant JS as JS Realm and DOM

    App->>Host: 1. crane_process_init (real Crane)
    App->>Host: 2. crane_browser_create / crane_mock_host_create
    App->>Reg: 3. Register built-in and custom views, modifiers, functions, capabilities
    Reg->>App: 4. Build DialectManifest (FYRE_WIRE_V1)
    App->>Host: 5. registerDialectManifest(manifest) + setDialectCapabilities(caps, probe_fn)
    App->>Host: 6. setClientProfile(profile) + setPreferences(prefs) + install hooks
    App->>Host: 7. crane_tab_create(browser, initial_url)
    Host-->>App: 8. CRANE_EVENT_NAVIGATION_STARTED
    Host->>Host: 9. Fetch response (Accept text/dialect+vml)
    Host->>Host: 10. Classify Content-Type to VML Document Class (Section 3.2)
    Host-->>App: 11. CRANE_EVENT_NAVIGATION_COMMITTED
    Host->>JS: 12. Bind dialect-scoped CustomElementRegistry from DialectManifest
    Host-->>App: 13. CRANE_EVENT_DOCUMENT_START (realm ready, zero page script run)
    Host->>Parser: 14. Case-preserving XML/VML parse and construct VmlElement instances
    Parser->>JS: 15. Execute scripts and evaluate VSS 1.0 cascade (@supports probe)
    Host-->>App: 16. CRANE_EVENT_RENDER_COMMIT (ResetDocument + styleTable)
    App->>Host: 17. Native layout pass -> crane_geometry_update_node + notifyLayoutUpdated
```

**Ordered Boot Invariants:**
1. **Step 1–2 (Process & Browser Initialization):** In real Crane (`include/crane.h`), the host process calls `crane_process_init` once on startup before creating any Browser threads, then creates an isolated Browser via `crane_browser_create` (providing `on_event`, `profile_dir`, `answers_dialogs`, `focus_mode`, `color_scheme`). Against `crane-mock`, the bridge calls `crane_mock_host_create` followed by `crane_mock_host_start`.
2. **Step 3–5 (Dialect Manifest & Capability Publication):** Before opening or navigating tabs, `FyreEngine` MUST serialize its complete `DialectManifest` (containing every built-in and app-registered view `ElementDefinitionSpec`, supported modifier names, native function names, and registered capability IDs) and register it via `crane_mock_host_register_dialect_manifest` (real Crane equivalent: `crane_browser_register_dialect_manifest`). It MUST also publish `DialectCapabilities` and its lock-free `crane_supports_probe_fn` callback via `setDialectCapabilities`.
3. **Step 6 (Environment & Hooks):** Before navigation, the client MUST install its capability invocation hook (`setCapabilityHook`), native function hook (`setNativeFunctionHook`), initial `ClientProfile`, and `UserPreferences`.
4. **Step 7–17 (Tab Creation, Commit & Geometry):** Once the tab navigates, Crane uses the registered `DialectManifest` to construct custom elements during parsing, emits the initial `RenderCommit`, and receives measured frames back via `GeometrySnapshot`.

### 3.2 Content-Type Classification & Case-Preserving XML/VML Parsing in Crane

In standard HTML navigation (`src/html/navigation/document_type.zig`), Crane implements HTML Standard §7.4.6 `DocumentClass` classification over the computed MIME essence (`essence()`):

- `text/html` → `.html` (HTML5 parser — ASCII-lowercases tag & attribute names)
- `text/xml`, `application/xml`, `*+xml` → `.xml` (case-preserving XML parser)
- JavaScript / JSON / `text/css` / `text/plain` / `text/vtt` → `.text`
- `image/*` / `video/*` / `audio/*` → `.media`
- `multipart/x-mixed-replace` → `.multipart`
- `application/pdf` / `text/pdf` (when supported) → `.pdf_viewer`
- Everything else → `.external` (download; no DOM created)

Without dialect registration, `text/swiftui+vml` or `text/jetpack+vml` would fall through to `.external`! Therefore, a VML-enabled Crane Browser MUST extend document classification as follows:

1. **VML Document Classification:** When a `DialectManifest` has been registered on the Browser for `<dialect>`, `document_type.classifyWith` MUST classify any response whose MIME essence equals `text/<dialect>+vml` or the legacy alias `application/<dialect>+vml` (or matches `manifest.content_type`) as a **VML document class** (`.vml` bound to `<dialect>`), NEVER `.external` and NEVER `.html`.
2. **Case-Preserving XML/VML Tree Builder:** A `.vml` document MUST dispatch through Crane's case-preserving XML parsing pipeline (`src/html/xml_document_parser.zig` + `xml.Parser`) configured with:
   - Default VML XML namespace `https://fyre.dev/vml` (VML 2.0 §3.2) when no explicit `xmlns` is specified on the root `<vml>` element.
   - Exact case preservation for all element local names (`<VStack>`, `<NavigationStack>`, `<LazyColumn>`, `<Button>`, `<Link>`) and all attribute local names (`systemName`, `isOn`, `cornerRadius`).
   - Strict VML 2.0 §2.3 parser security: permit at most ONE leading subset-free `<!doctype <dialect>+vml>` or `<!doctype vml>` preamble, and reject DTD internal/external subsets (`[...]`, `SYSTEM`, `PUBLIC`), `<!ENTITY>`, `<!ATTLIST>`, `<!ELEMENT>`, and `<!NOTATION>`.
   - XML scripting support enabled (`Options.scripting = true`) so `<script>` elements inside `<head>` and `<body>` prepare and execute per standard web semantics.

#### Normative Case-Sensitivity Rule for Reserved Envelope Tags

Because VML is strictly case-sensitive XML, **ONLY the eight exact lowercase VML Core envelope tags are reserved** (verified in `crane-mock/src/vml_custom_elements.zig`):

```text
RESERVED_ENVELOPE_TAGS = { "vml", "head", "body", "script", "style", "link", "title", "meta" }
```

- A `DialectManifest` MUST NOT register any `ElementDefinitionSpec` whose `tag_name` exactly equals one of the 8 lowercase reserved envelope tags. Attempting to do so MUST fail with `CRANE_MOCK_ERR_INVALID_ARGUMENT`.
- **PascalCase UI elements that share an ASCII-case-folded spelling with an envelope tag — specifically `<Link>`, `<Title>`, `<Body>`, `<Head>`, `<Meta>`, `<Style>`, `<Script>`, `<Vml>` — MUST BE ACCEPTED as valid dialect Custom Elements.** For example, SwiftUI's `<Link destination="https://example.com">` is a first-class UI view element, distinct from lowercase `<link rel="stylesheet" href="/styles/app.vss"/>` in `<head>`.
- Case-insensitive typo suggestion (`suggest(name)`) returns the canonical registered PascalCase tag name in O(1) time (e.g., `suggest("link") -> "Link"`, `suggest("vstack") -> "VStack"`), whereas exact `lookup("link")` returns `null` (not a UI view; handled as an envelope tag).

### 3.3 Dialect-Scoped `CustomElementRegistry` Semantics

In standard HTML (`src/webidl/impls/CustomElementRegistry.zig` and `src/dom/names.zig`), HTML §4.13.3 imposes three constraints that conflict with native UI vocabularies:

1. `dom.names.isValidCustomElementName` requires the 0th code point to be ASCII lowercase (`a-z`), forbids all ASCII uppercase letters (`A-Z`), and requires at least one hyphen (`-`).
2. `CustomElementRegistry.lookUpCustomElementDefinition` rejects every namespace other than `"http://www.w3.org/1999/xhtml"`.
3. Every custom element must be registered imperatively from JavaScript via `customElements.define(...)` after script execution begins.

To unify native UI elements with Crane's real Custom Element & `ElementInternals` architecture without breaking HTML/WPT compliance for `text/html` documents, Crane creates a **dialect-scoped `CustomElementRegistry`** for each VML document bound to `text/<dialect>+vml`:

1. **Namespace & Naming Relaxation (VML Documents Only):**
   - For documents in the VML namespace (`https://fyre.dev/vml`), `lookUpCustomElementDefinition` matches definitions registered in the document's dialect-scoped registry using exact byte-wise `local_name` equality.
   - Dialect element names MUST be non-empty, MUST NOT start with an ASCII digit (`0`–`9`), MUST NOT contain ASCII control characters or whitespace (`<= 0x20` or `0x7F`), and MUST NOT match the 8 exact lowercase `RESERVED_ENVELOPE_TAGS`. Hyphens are permitted (`my-widget`) but NOT required (`VStack`, `Button`, `H1Card`).
   - Standard `text/html` documents continue to enforce strict HTML §4.13.3 (`isValidCustomElementName` + `http://www.w3.org/1999/xhtml`) with zero behavioral change.
2. **Pre-Registration Before `DOCUMENT_START`:**
   - Every `ElementDefinitionSpec` in the active `DialectManifest` is pre-registered as a native-backed Custom Element definition (`VmlElement` subclassing `HTMLElement` / `Element`) on the dialect-scoped `CustomElementRegistry` before `CRANE_EVENT_DOCUMENT_START` fires and before the XML/VML parser constructs the root node.
   - `document.createElement(tagName)` on a VML document MUST preserve exact case (unlike HTML documents which ASCII-lowercase the argument) and consult the dialect-scoped `CustomElementRegistry`.
3. **Direct Mapping from `ElementDefinitionSpec` to Crane Internals:**

| `ElementDefinitionSpec` Field | Crane Custom Element Mechanism | Runtime / Wire Effect |
|---|---|---|
| `tag_name` | `CustomElementDefinition.name` & `local_name` (exact case) | O(1) exact lookup during XML parse & `createElement`; O(1) case-insensitive typo index (`FYRE-TAG-002`) |
| `observed_attributes[]` | `CustomElementDefinition.observed_attributes` + `attributeChangedCallback` | Incremental `RenderOp.SetAttribute` (`3`) / `RemoveAttribute` (`4`) emitted only for observed/DOM-reflected attributes |
| `form_associated` | `CustomElementDefinition.form_associated = true` + `dom.form_controls` + `ElementInternals.refreshForm` | Enqueues `formAssociatedCallback`, `formResetCallback`, `formDisabledCallback`, `formStateRestoreCallback`; participates in `<form>` submission & `ValidityState` |
| `control_state_schema` (`0..7`) | Control truth codec bound to `ElementInternals` submission/form state | Synchronizes typed `ControlState` (`none`, `text`, `checked`, `selection`, `numeric`, `date`, `multi_date`, `color`) via `RenderOp.SetControlState` (`6`) & `InputEvent.EditControl` (`1`) |
| `default_aria_role` | `ElementInternals` default role (`dom.element_references.installInternalsAria`) + `CustomStateSet` (`:state(...)`) | Sets internal default ARIA role without mutating author `role="..."` content attribute; exposes `:state(...)` custom states to VSS selectors |
| `template_slots[]` | Slot descriptor table on `VmlElement` definition | Enables `::slot(<name>)` VSS selector targeting (VSS §5.2) and missing-slot diagnostics (`FYRE-TAG-003`) |
| `context_specific_modifiers` | VSS §11 dialect hint flag | Signals elements (e.g., SwiftUI `<Text>`, `<Image>`, `Shape`) requiring context-specific modifier partitioning ahead of generic view modifiers |
| `js_properties[]` | Generated JS prototype accessor descriptors on `VmlElement` constructor | Mirrors attribute/control-state reads and writes ergonomically in JS (`el.value`, `el.isOn`) without custom glue |
| `js_methods[]` | Generated JS prototype RPC methods on `VmlElement` constructor | Invokes the client's `NativeFunction` bridge (`crane_mock_host_invoke_native_function`) scoped to `(tab_id, node_id, method_name, args_json)` |
| `dispatched_events[]` | Documented/typed `CustomEvent` catalog for the element | Allows JS frameworks, DevTools, and MCP introspection to discover events emitted via `InputEvent.CustomEvent` (`6`) and `InputEvent.AttributeMutation` (`7`) |

### 3.4 Normative `DialectManifest` Schema, C ABI & `FYRE_WIRE_V1` Binary Format

#### C ABI & JNI Entry Points (`crane-mock` `v0.2.0` & Real Crane Alignment)

```c
/* crane_mock.h (v0.2.0) */
#define CRANE_MOCK_WIRE_MAGIC            0x46595201u /* "FYR\x01" */
#define CRANE_WIRE_KIND_DIALECT_MANIFEST 6u
#define CRANE_QUERY_DIALECT_MANIFEST     14u

/* Register or atomically replace the active DialectManifest (FYRE_WIRE_V1). */
crane_mock_status crane_mock_host_register_dialect_manifest(
    crane_mock_host_t *host,
    crane_bytes_t manifest_wire
);

/* Query the currently active DialectManifest as FYRE_WIRE_V1 bytes. */
crane_mock_status crane_mock_host_query(
    crane_mock_host_t *host,
    uint32_t query_kind,     /* CRANE_QUERY_DIALECT_MANIFEST (14) */
    crane_tab_id tab_id,     /* 0 for host-scoped queries */
    crane_owned_bytes_t *out_wire
);

/* Debug JSON serialization of a FYRE_WIRE_V1 DialectManifest. */
crane_mock_status crane_wire_to_json(
    uint32_t kind,           /* CRANE_WIRE_KIND_DIALECT_MANIFEST (6) */
    crane_bytes_t wire,
    crane_owned_bytes_t *out_json
);
```

- **JNI Binding (`dev.fyre.bridge.NativeCraneMock`):** `nativeHostRegisterDialectManifest(handle: Long, manifestWire: ByteArray): Int` (returns `crane_mock_status`).
- **Real Crane Alignment:** Real Crane's C ABI (`include/crane.h`) will expose `crane_browser_register_dialect_manifest(crane_browser_t *browser, crane_bytes_t manifest_wire)` accepting the **identical `FYRE_WIRE_V1` binary payload**, allowing Layer 1 (`fyre-bridge`) to swap backends with zero changes to Layer 2.

#### Exact Byte-for-Byte `FYRE_WIRE_V1` Binary Layout

All multi-byte integers are **little-endian**. `str` is `u32 len` + `len` UTF-8 bytes; `str_list` is `u32 count` + `count * str`; `bool` is `u8` (`0` = false, non-zero = true).

```text
DialectManifest :=
  u32                       magic            // MUST be 0x46595201 ("FYR\x01")
  str                       dialect          // Non-empty lowercase dialect token (e.g. "swiftui")
  str                       content_type     // Canonical VML media type (e.g. "text/swiftui+vml")
  str                       vss_media_type   // Canonical VSS media type (e.g. "text/swiftui+vss")
  u32                       element_count    // <= MAX_LIST_ITEMS (500,000)
  ElementDefinitionSpec[element_count]
  str_list                  modifiers        // Supported native modifier names
  str_list                  native_functions // Registered native RPC function names
  str_list                  capability_ids   // Registered capability IDs (merged into host)

ElementDefinitionSpec :=
  str                       tag_name                   // Exact PascalCase tag name
  str_list                  observed_attributes        // Observed attribute names
  bool                      form_associated            // Participates in HTML/VML forms
  u8                        control_state_schema       // 0=none..7=color (ControlStateSchema)
  str                       default_aria_role          // Default ElementInternals ARIA role
  str_list                  template_slots             // Supported named slot identifiers
  bool                      context_specific_modifiers // VSS §11 context-modifier hint
  str_list                  js_properties              // Reflected JS prototype properties
  str_list                  js_methods                 // Reflected JS prototype RPC methods
  str_list                  dispatched_events          // Emitted CustomEvent names
```

#### Validation Rules & Exact Error Status Codes

`crane_mock_host_register_dialect_manifest` MUST validate the payload strictly and leave any previously registered manifest intact on error:

| Condition | Returned Status Code | Notes |
|---|---|---|
| `host == NULL` or invalid byte slice | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | Guard check before decode |
| Bad magic (`!= 0x46595201`), truncated payload (`UnexpectedEof`), invalid `control_state_schema` (`> 7`), or length `> MAX_LIST_ITEMS` / `MAX_STRING_BYTES` | `CRANE_MOCK_ERR_PARSE_FAILED (4)` | Wire decode error; zero leaked memory |
| Empty/whitespace-only `dialect`, or control chars (`< 0x20` or `0x7F`) in `dialect` | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | Semantic manifest validation failure |
| Any `tag_name` is empty, begins with an ASCII digit (`0`–`9`), contains whitespace/control chars (`<= 0x20` or `0x7F`), or matches any of the 8 exact lowercase `RESERVED_ENVELOPE_TAGS` | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | PascalCase `<Link>` / `<Title>` MUST pass |
| Allocation failure | `CRANE_MOCK_ERR_OUT_OF_MEMORY (3)` | Previous manifest remains active |
| Host already shut down | `CRANE_MOCK_ERR_SHUTDOWN (6)` | No state mutation |
| Valid manifest accepted | `CRANE_MOCK_OK (0)` | Atomic replacement + VSS cache invalidation |

**Duplicate Tag Precedence:** If a manifest contains multiple `ElementDefinitionSpec` entries with the **same exact** `tag_name`, the **latest** entry wins in exact `lookup(name)` (supporting app-level overrides of built-in elements). In the O(1) ASCII case-insensitive `suggest(name)` index, the **first** canonical casing wins when distinct-cased tags exist (e.g., `"CustomInput"` before `"custominput"`).

#### 1:1 Manifest Truth & Anti-Stub Contract
Every `ElementDefinitionSpec` published in `DialectManifest.elements` and every modifier listed in `DialectManifest.modifiers` MUST correspond 1:1 to a genuinely implemented native view builder or modifier handler that visibly renders or applies its behavior on the target UI toolkit:

1. **No Unimplemented Stubs:** Clients MUST NOT register placeholder/no-op view builders or stub modifier handlers in `DialectManifest` solely to inflate dialect parity or silence diagnostics.
2. **No Silent Parser↔Renderer Key Drift:** Every style/property key emitted by a client's native `ModifierParser` or backend layer (e.g., C++ `ModifierParser` property maps consumed by QML `FyreNodeRenderer`, or Rust style tokens consumed by the renderer) MUST be read and applied by the native view renderer. Advertising a parsed key that the renderer silently ignores is a spec violation.
3. **Truthful Omission Rule:** If an element or modifier is not implemented on the target toolkit or active OS version, it MUST NOT be registered in `DialectManifest` and MUST return `false` from `crane_supports_probe_fn` (§6.4), allowing VML/VSS authors to degrade cleanly via `@supports (...)` and `FYRE-TAG-001` / `FYRE-MOD-001`.
4. **Canonical Capability Honesty:** Every entry in `DialectManifest.capability_ids` MUST use the exact canonical dot-separated ID (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`) and MUST be backed by live OS/terminal I/O in production/showcase builds (§8.1).

### 3.5 Boot-Time Immutability & Pre-Start Registration Contract

Native Fyre clients are compiled binaries: adding new native UI views, native modifiers, or compiled OS capability bridges requires compiling and shipping a client build rather than hot-reloading code at runtime. Consequently, the dialect vocabulary is **fixed at boot time**:

1. **Register Before `start()`:** All built-in and host-application custom views (`registerView`), custom modifiers (`registerModifier`), native functions (`registerFunction`), and capability providers (`registerCapability`) MUST be registered on `FyreElementRegistry` **before** calling `FyreEngine.start()`.
2. **Single Atomic Publication at Boot:** During `FyreEngine.start()`, before creating any tabs or parsing any VML/VSS documents, the client constructs its complete `DialectManifest` and publishes it once via `registerDialectManifest(manifest)` (alongside `setDialectCapabilities(...)`).
3. **Immutable Browser-Lifetime Registry:** Once `FyreEngine.start()` completes, the dialect's Custom Element definitions and modifier vocabulary are **immutable for the lifetime of that browser/engine instance**.
   - In real Crane, this lets `crane_browser_t` freeze its dialect-scoped `CustomElementRegistry` and `@supports` capability table once at boot — eliminating mid-session `enqueueCandidates` upgrade storms, cross-tab style invalidation races, and dynamic lock contention.
   - *(Test Harness Note: `crane-mock` accepts subsequent `registerDialectManifest` calls with atomic refcounted `RegistryBox` replacement strictly for unit test harnesses verifying multiple dialect configurations; conformant production clients MUST NOT rely on hot-reloading views or modifiers after `start()`.)*

### 3.6 Layout & Geometry Coupling (`platform-protocol.md` §6.9)

Per Crane's Platform Protocol §6.9 (`docs/platform-protocol.md`), **Crane never computes a layout box itself**; layout and painting belong exclusively to the native client renderer. Fyre bridges native toolkit geometry to Crane's layout backend interface:

| Crane Platform Protocol §6.9 Operation | `crane-mock` C ABI Equivalent | Client Responsibility |
|---|---|---|
| `layoutBox(browser, doc, node)` | `crane_geometry_get_layout_box(g, node_id, &rect)` | Report measured frame `{ x, y, width, height }` in viewport logical coordinates |
| `clientRects(browser, doc, node)` | `crane_geometry_get_layout_box` (single-box native views) | Return bounding rect(s); empty when node is not rendered |
| `scrollPosition` / `setScrollPosition` | `crane_geometry_get_scroll` / `crane_geometry_update_scroll` + `RenderOp.ScrollTo` (`9`) | Publish `{ offset_x, offset_y, content_width, content_height, viewport_width, viewport_height }` on scroll and honor programmatic scroll ops |
| `hitTest(browser, doc, point)` | `crane_geometry_hit_test(g, x, y, &out_node_id)` | Maintain accurate `z_order` & frames so top-most rendered node containing `(x, y)` is returned (finite bounds, `width > 0 && height > 0`) |
| `isRendered(browser, doc, node)` | `crane_geometry_is_rendered(g, node_id)` | Report `true` iff node is mounted and visible in the active layout tree |
| `renderedText(browser, doc, node)` | `crane_geometry_get_rendered_text(g, node_id, &out_text)` | Report flattened visible text for `innerText` |
| `viewport(browser, tab)` | `crane_geometry_update_viewport` / `get_viewport` | Report `{ width, height, scale_factor, refresh_rate_hz }` |
| `invalidateLayout(browser, doc, node, reason)` | `RenderCommit` application on `FyreNodeStore` | Trigger fine-grained native layout invalidation for `.tree`, `.style`, `.attribute`, or `.text` mutations |
| `forceLayout(browser, document)` | `crane_mock_host_notify_layout_updated(host, tab_id)` | Flush pending native layout measurements into `GeometrySnapshot` before layout-dependent JS queries (`getBoundingClientRect`, `elementFromPoint`, `ResizeObserver`) |
| `cssEnvironmentVariable` / `cssEnvironmentRevision` | `crane_mock_host_set_css_env(host, tab_id, css_env_wire)` | Push finite safe-area insets, keyboard inset, and `preferred_text_scale` whenever OS geometry changes |

**Node Identity Invariant:** `FyreNodeID` (`uint64_t`, non-zero) maps 1:1 to Crane's `LayoutNode`. Raw native view/widget pointers MUST NEVER cross the engine ABI boundary.

---

## 4. Engine, Session, Tree Store & Wire Bridge API

### 4.1 Core Runtime Object Contracts

Every Fyre client MUST expose the following six core abstractions (adapted to host-language naming conventions, e.g., `FyreEngineHost` in Swift/Kotlin/C++, `FyreEngineHost` trait in Rust, `EngineHost` interface in Go):

1. **`FyreEngineHost` (Layer 1 — `fyre-bridge`):**
   - Abstracts the underlying engine (`LocalVMLMockHost` in mode 0, `ProgrammaticMockHost` in mode 1, or real Crane).
   - Required operations: `start()`, `shutdown()`, `setDelegate(...)`, `createTab(initialURL)`, `closeTab(tabID)`, `navigate(tabID, url)`, `reload(tabID)`, `goHistory(tabID, delta)`, `requestResync(tabID)`, `dispatchInput(tabID, event)`, `respondDialog(requestID, response)`, `setClientProfile(profile)`, `setDialectCapabilities(caps, probe)`, `registerDialectManifest(manifest)`, `setNetworkReachability(state)`, `setVisibility(tabID, visible)`, `setViewport(tabID, metrics)`, `setCSSEnv(tabID, env)`, `setPreferences(prefs)`, `notifyLayoutUpdated(tabID)`, `notifyMemoryPressure(level)`, `flushStorage()`, `registerCapabilityID(id)`, `unregisterCapabilityID(id)`, `setCapabilityHook(...)`, `invokeCapability(...)`, `setNativeFunctionHook(...)`, `invokeNativeFunction(...)`, `startDevTools(options)`, `stopDevTools()`, plus `geometrySnapshot(for: tabID)`.
2. **`FyreEngine` (Layer 2 — Lifecycle & Shared Services):**
   - Owns one `FyreEngineHost`, one `FyreElementRegistry`, one `FyreFontRegistry` (if GUI), one `FyreImageLoader`, one `FyreLifecycleTemplateStore`, one `FyreCapabilityRegistry`, one `FyreReachabilityMonitor`, and the table of active `FyreTabSession`s.
   - Publishes `DialectManifest` and `DialectCapabilities` at startup and whenever registries mutate.
   - Routes host delegate callbacks to the target `FyreTabSession` on the UI/main thread (or actor/event loop).
3. **`FyreTabSession` (Layer 2 — Per-Tab State):**
   - Owns one `FyreNodeStore`, one `NavigationCoordinator`, one `GeometrySnapshot`, one `ConnectionState`, one FIFO `pendingDialogs` queue, and an optional active `frozenSnapshot` / error banner.
   - Dispatches user interactions (`activate`, `editControl`, `key`, `ime`, `focus`, `hover`, `dispatchCustomEvent`, `mutateBoundAttribute`) to `FyreEngineHost` while suppressing interactive events when rendering a frozen snapshot (`FYRE-EVT-002`).
   - MUST route form control edits exclusively through `InputEvent.EditControl` / `InputEvent.AttributeMutation` (NEVER triggering `navigate()` or a full `ResetDocument` on form input changes — see §4.4).
4. **`FyreNodeStore` (Layer 2 — Reactive Document Mirror):**
   - Maintains `rootID: NodeID?`, `nodes: Map<NodeID, FyreNode>`, `focusedNodeID: NodeID?`, and `lastAppliedSequence: UInt64`.
   - Applies sequenced `RenderCommit` batches atomically (all-or-nothing validation before mutation where possible, or rollback/resync on error).
   - MUST preserve existing `FyreNode` instances and native widget identities keyed by `FyreNodeID` across all incremental commits (`!documentReset`); full-tree native widget teardown on incremental commits, raw `Hover`/`Focus`/`Key` events, or shell UI state changes (such as Source Inspector tab switches) is strictly FORBIDDEN (§4.4).
5. **`FyreNode` (Layer 2 — Fine-Grained Observable Node):**
   - Stores `id`, `kind`, `tagName`, `textValue`, `attributes`, `controlState`, `interactionStates`, `resolvedStyleStatements`, `parentID`, `childIDs`, and cached parsed modifier representation invalidated when `resolvedStyleStatements`, `attributes["style"]`, or `modifierGeneration` changes.
   - MUST trigger fine-grained UI invalidation so updating one leaf node's text, control state, interaction bitmask, or attribute updates only that widget in place without rebuilding unrelated sibling subtrees or dropping active keyboard focus / IME composition.
6. **`FyreNodeSnapshot` (Layer 2 — Immutable Back-Stack Freeze):**
   - Deep, immutable value copy of the current `FyreNodeStore` root tree used for smooth swipe-back transitions without mutating or keeping live DOM bindings active.

### 4.2 Normative Wire Enumerations & Payloads (`FYRE_WIRE_V1`)

All `FYRE_WIRE_V1` payloads use little-endian encoding, magic `0x46595201` on `RenderCommit` and `DialectManifest`, and hard decoder caps: `MAX_TREE_NODES = 500,000`, `MAX_LIST_ITEMS = 500,000`, `MAX_STRING_BYTES = 32 MiB`.

#### `NodeKind` (`u8`)
`0 = document` · `1 = element` · `2 = text` · `3 = comment` · `4 = document_type` · `5 = document_fragment` · `6 = template`

#### `InteractionStates` (`u32` Bitmask)
`1 << 0 (0x01) = hover` · `1 << 1 (0x02) = active` · `1 << 2 (0x04) = focus` · `1 << 3 (0x08) = focus_visible` · `1 << 4 (0x10) = disabled` · `1 << 5 (0x20) = checked`

#### `ScrollAnchor` (`u8`)
`0 = top` · `1 = center` · `2 = bottom` · `3 = leading` · `4 = trailing` · `5 = nearest`

#### All 13 Normative `RenderOp` Mutations (`tag: u8`)

| Tag | Variant | Wire Fields | Required Client Tree Store Behavior |
|---|---|---|---|
| `0` | `reset_document` | `SubtreeNode root` | Iteratively teardown prior tree, validate unique IDs, install `root` as new document tree, clear stale focus if removed |
| `1` | `insert_subtree` | `u64 parent_id`, `opt_u64 prev_sib_id`, `SubtreeNode node` | Validate parent exists & no duplicate IDs in subtree or store; insert immediately after `prev_sib_id` (or at index `0` when `prev_sib_id == null`) |
| `2` | `remove_node` | `u64 node_id` | Detach from parent and iteratively remove entire descendant subtree from store & `GeometrySnapshot`; clear `focusedNodeID` if inside removed subtree |
| `3` | `set_attribute` | `u64 node_id`, `str name`, `str value` | Insert or update exact-cased attribute `name`; invalidate node style cache if `name == "style"` or `attr()` references `name` |
| `4` | `remove_attribute` | `u64 node_id`, `str name` | Remove exact-cased attribute `name`; invalidate style cache if affected |
| `5` | `set_text` | `u64 node_id`, `str text` | Replace `node.textValue`; notify only affected node / parent `<Text>` |
| `6` | `set_control_state` | `u64 node_id`, `ControlState state` | Reconcile authoritative control state while preserving active IME composition and matching in-flight local edits (`FyreTextDraftState`, §4.4); apply genuinely divergent server rollbacks cleanly |
| `7` | `set_focus` | `opt_u64 node_id` | Programmatically move native focus to `node_id` (or blur if `null`), suppressing echo feedback loops |
| `8` | `set_interaction_states` | `u64 node_id`, `u32 states` | Replace `InteractionStates` bitmask (drives `:hover`, `:active`, `:focus`, `:disabled`, `:checked`) |
| `9` | `scroll_to` | `u64 node_id`, `f64 x`, `f64 y`, `bool animated` | Scroll target container to `(x, y)` (sanitizing non-finite coordinates; suppressing animation when `reducedMotion == true`) |
| `10` | `scroll_into_view` | `u64 node_id`, `u8 anchor`, `bool animated` | Bring target node into visible scroll viewport aligned to `ScrollAnchor` |
| `11` | `set_resolved_styles` | `u64 node_id`, `opt_str_list statements` | Replace node's resolved VSS modifier statement list (`null` clears to fallback inline `style`) |
| `12` | `set_interned_styles` | `u64 node_id`, `u32 count`, `u32[count] indices` | Resolve each index against `RenderCommit.style_table[idx]` (skipping out-of-bounds indices safely with diagnostic) and set `resolvedStyleStatements` |

#### All 8 Normative `FyreInputEvent` Payloads (`tag: u8`)

| Tag | Variant | Wire Fields | When Dispatched |
|---|---|---|---|
| `0` | `activate` | `u64 node_id` | Button tap/click, Enter/Space activation, link click |
| `1` | `edit_control` | `u64 node_id`, `ControlState state` | User edits text field, toggles switch/checkbox, moves slider/stepper, selects picker/date/color |
| `2` | `key` | `opt_u64 node_id`, `str key`, `str code`, `bool is_down`, `u32 modifiers` | Hardware/software keyboard keydown/keyup |
| `3` | `ime` | `u64 node_id`, `u8 phase (0=start,1=update,2=end)`, `str text` | IME composition lifecycle (`compositionstart` / `compositionupdate` / `compositionend`) |
| `4` | `focus` | `opt_u64 node_id` | Native focus moved to `node_id` (or blurred when `null`) |
| `5` | `hover` | `u64 node_id`, `bool is_hovering` | Pointer entered/exited node hit area |
| `6` | `custom_event` | `u64 node_id`, `str name`, `opt_str detail_json` | Gesture, `<FontFace>` `load`/`error`, pull-to-refresh `refresh`, custom view events |
| `7` | `attribute_mutation` | `u64 node_id`, `str name`, `opt_str value`, `str event_name`, `opt_str detail_json` | Two-way `$binding` native state change (e.g., sheet dismissal sets `showSheet="false"` + emits `showSheetChanged`) |

#### All 8 Normative `ControlState` Schemas (`tag: u8`)

| Tag | Schema | Wire Fields | Representative Native Controls |
|---|---|---|---|
| `0` | `none` | *(none)* | Non-input views (`<VStack>`, `<Text>`, `<Button>`) |
| `1` | `text` | `str value`, `opt_i32 selection_start`, `opt_i32 selection_end` | `<TextField>`, `<SecureField>`, `<TextEditor>`, `<TextInput>` |
| `2` | `checked` | `bool value` | `<Toggle>`, `<Switch>`, `<Checkbox>`, `<DisclosureGroup>` |
| `3` | `selection` | `str_list values` | `<Picker>`, `<Select>`, `<TabView>`, `<List>`, `<Table>` |
| `4` | `numeric` | `f64 value`, `opt_f64 min`, `opt_f64 max`, `opt_f64 step` | `<Slider>`, `<Stepper>`, `<RatingSlider>` |
| `5` | `date` | `str iso8601` | `<DatePicker>` |
| `6` | `multi_date` | `str_list iso8601_values` | `<MultiDatePicker>` |
| `7` | `color` | `str css_value` | `<ColorPicker>` |

#### All 7 Normative Host Event Kinds (`crane_mock_event_kind`)

| Value | Kind | `FYRE_WIRE_V1` Payload |
|---|---|---|
| `1` | `CRANE_EVENT_RENDER_COMMIT` | `RenderCommit` (`magic`, `tab_id`, `sequence`, `timestamp_ns`, `style_table`, `ops[]`) |
| `2` | `CRANE_EVENT_NAVIGATION` | `u64 tab_id`, `u8 kind (0..3)`, `str url`, `opt_str title`, `i32 entry_index`, `str entry_key`, `u8 presentation_hint (0..5)` |
| `3` | `CRANE_EVENT_DIALOG_REQUEST` | `u64 id`, `u64 tab_id`, `u8 kind (0=alert,1=confirm,2=prompt)`, `str message`, `str default_text` |
| `4` | `CRANE_EVENT_CONSOLE` | `u8 level (0=debug,1=log,2=info,3=warning,4=error)`, `str message` |
| `5` | `CRANE_EVENT_NAVIGATION_FAILURE` | `u64 tab_id`, `str url`, `str message`, `opt_i32 status_code`, `bool is_offline` |
| `6` | `CRANE_EVENT_CONNECTION_STATE` | `u8 tag (0=launch,1=connecting,2=connected,3=disconnected(opt_str),4=error(NavigationFailure))` |
| `7` | `CRANE_EVENT_FONT_FACE` | `str family`, `opt_str source_url`, `u16 weight`, `u8 style (0..2)`, `u8 display (0..4)`, `opt_str data`, `opt_str file_extension` |

### 4.3 Threading, Locking, FFI & Resource Safety Invariants

1. **Lock-Free FIFO Callback Dispatch:** Engine hosts (`crane-mock` and Crane) ALWAYS deliver delegate events (`on_event`) and invoke hooks (`dynamic_route_fn`, `probe_fn`, `capability_invoke_fn`, `native_function_fn`, `input_hook`, `dialog_hook`, `profile_hook`, `destroy_ctx`) **after releasing internal engine locks**, in strict FIFO order.
2. **No Re-Entrant Calls Under Client Locks:** Native client bridges MUST NOT invoke `crane_mock_host_*` or `crane_tab_*` while holding an outer mutex that a synchronous callback (`on_event` or `probe_fn`) might acquire. Real Crane explicitly returns `CRANE_ERR_WRONG_THREAD` if a tab call is issued re-entrantly from its Browser event thread (with the documented exception of `crane_tab_answer_dialog`).
3. **Owned vs. Borrowed Buffers:**
   - Every `crane_bytes_t` slice passed into a callback is **borrowed** for the callback duration only; the bridge MUST decode or copy its bytes synchronously before returning.
   - Every `crane_owned_bytes_t` returned by `crane_*` MUST be freed with `crane_bytes_free(bytes)` (safe on `{NULL, 0}`).
   - Every embedder callback returning owned bytes back to Zig (`dynamic_route_fn`, `capability_invoke_fn`, `native_function_fn`) MUST allocate the returned buffer via `crane_alloc_bytes(len)`.
4. **Zero Unwind Across FFI / cgo / JNI Boundaries:**
   - Unwinding a host-language panic or exception across a C ABI frame is undefined behavior / process abort (and on TUI clients leaves the terminal stuck in raw/alternate-screen mode).
   - **Rust:** Every `unsafe extern "C"` callback trampoline (`on_event`, `probe_fn`, `dynamic_route_fn`, `capability_invoke_fn`, `native_function_fn`, `input_hook`, `dialog_hook`, `profile_hook`, `destroy_ctx`) MUST wrap its entire body in `std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| ...))`, converting any panic into a safe fallback return (`false`, empty/error `crane_owned_bytes_t`, or structured diagnostic).
   - **Go:** Every `//export` cgo callback trampoline MUST install `defer func() { if r := recover(); r != nil { ... } }()` so Go panics never unwind across C frames.
   - **C++ / JNI:** C++ `extern "C"` trampolines MUST wrap bodies in `try { ... } catch (...)`; JNI callbacks MUST check and clear pending JVM exceptions (`ExceptionCheck` / `ExceptionClear`) before returning to native code.
   - **TUI Raw-Mode Safety:** Terminal clients MUST pair raw-mode / alternate-screen entry with RAII drop guards, panic hooks, and signal cleanup so panics or exits always restore normal terminal state.
5. **UI-Thread Isolation & Zero Blocking I/O or `runBlocking` on UI / Render / Main Threads:**
   - All UI widget and `FyreNodeStore` mutations MUST execute on the toolkit's designated UI thread/actor (`@MainActor` in SwiftUI, Compose `Main` dispatcher, Qt GUI thread, Bubble Tea `Update` loop, Ratatui main loop).
   - **Strictly FORBIDDEN on UI / Render / Main Threads:** Clients MUST NEVER execute blocking network requests, synchronous disk I/O, or blocking bridge waits such as Kotlin `runBlocking` on a Main/UI/Render dispatcher or frame callback:
     - **Capability invoke hooks** (especially UI-interactive or sensor capabilities such as `fyre.filePicker`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`) MUST execute asynchronously / off-main without blocking the UI thread via `runBlocking` (avoiding permanent `FILE_PICKER`/`MOTION` main-thread deadlocks where an Android/OS callback waits on the very Main dispatcher being blocked).
     - **HTTP & disk media/font fetching** (`FyreImageLoader`, `FyreFontRegistry`) MUST execute on background worker threads/executors and deliver decoded results back to the UI thread asynchronously.
     - **Tier-2 `<head>` lifecycle disk cache I/O** (§9.3) MUST perform file reads/writes asynchronously off the UI/render thread so commit application never stalls 60/120 fps frame rendering.
6. **Handle Lifetime Read/Write Guards & GC-Cycle Teardown:**
   - **UAF-Safe Native Handle Locks:** Every wrapper around a native FFI/JNI/cgo handle (`crane_mock_host_t*`, `crane_geometry_t*`) MUST guard access with a lifecycle read/write lock (`ReentrantReadWriteLock`, `std::shared_mutex`, `sync.RWMutex`, `RwLock`) or equivalent atomic lifetime barrier: regular API calls acquire a shared/read lock and verify the handle is live, while `destroy()` / `Close()` / `shutdown()` acquires an exclusive write lock, atomically zeroes/invalidates the handle, and only then invokes `crane_mock_host_destroy` / `crane_geometry_destroy` — eliminating use-after-free races on concurrent teardown.
   - **GC-Cycle Breakage on `Close()` / `shutdown()`:** Before releasing or destroying the native handle, bridges MUST explicitly unregister/clear all registered engine callbacks (`setDelegate(null)`, `setCapabilityHook(null)`, `setNativeFunctionHook(null)`, `setDialectCapabilities(..., null)`, `setInputHook(null)`, etc.) so `destroy_ctx` fires deterministically and breaks cyclic references between native handles and host-language closures / GC roots.
7. **Deterministic GPU, Font, CSS & Network Resource Hygiene:**
   - Every dynamically allocated GPU texture (decoded `<AsyncImage>` textures), toolkit stylesheet object (e.g., GTK `CssProvider`), font atlas rebuild (`ImFontAtlas`, `CoreText` descriptors, `QFontDatabase` entries), and HTTP client session (`URLSession`, `OkHttpClient`, `QNetworkAccessManager`) MUST have bounded, deterministic eviction and deallocation.
   - Clients MUST reuse shared HTTP sessions (never creating an un-invalidated `URLSession` per request, which leaks delegate/socket state).
   - GPU texture uploads/evictions, `CssProvider` swaps, and `ImFontAtlas` rebuilds MUST occur strictly **outside** locked render / frame-recording passes (preventing GPU driver traps, texture leaks, and unbounded CSS provider accumulation).

### 4.4 Atomic Commits, Incremental Reconciliation, Stack Safety, Memory Pressure & Application Lifecycle

1. **Strict Commit Sequencing & Resync:**
   - `commit.sequence == 0` MUST be rejected as invalid (`FYRE-BRIDGE-001`).
   - Subsequent commits MUST expect `expected = (lastAppliedSequence == UInt64.max) ? 1 : (lastAppliedSequence + 1)` (supporting `u64::MAX -> 1` wraparound).
   - On any sequence gap or out-of-order commit, `FyreNodeStore` MUST reject the stale/gapped commit, emit `FYRE-BRIDGE-001`, and `FyreTabSession` MUST automatically call `host.requestResync(tabID)` to recover with a fresh `ResetDocument` snapshot.
2. **Iterative DFS Stack Safety (Depth >= 2,000):**
   - `FYRE_WIRE_V1` encoding/decoding, `SubtreeNode` cloning, `FyreNodeStore` insertion/teardown, and `FyreNodeSnapshot` construction MUST use **explicit heap stacks** — never unbounded call-stack recursion — so trees at depth **2,000+** succeed cleanly on mobile threads with small stack limits (512 KB–1 MB).
3. **Intra-Subtree Duplicate ID & DAG Rejection:**
   - Before inserting a `SubtreeNode` (in `ResetDocument` or `InsertSubtree`) or encoding a shared-reference in-memory tree to `FYRE_WIRE_V1`, clients MUST run an iterative `seenIDs` check. Duplicate `NodeID`s within a subtree or DAG cycles MUST be rejected in O(N) without exponential expansion or corrupting existing parent pointers (`FYRE-BRIDGE-001`).
4. **Incremental Reconciliation Invariants (No Full-Tree Teardown):**
   - Native UI widgets MUST be keyed by stable `FyreNodeID` and reconciled **in place** on every incremental commit (`!documentReset`).
   - Clients MUST **NEVER** tear down and recreate the native widget tree on:
     - Incremental `RenderCommit` batches (`InsertSubtree`, `RemoveNode`, `SetAttribute`, `RemoveAttribute`, `SetText`, `SetControlState`, `SetFocus`, `SetInteractionStates`, `SetResolvedStyles`, `SetInternedStyles`),
     - Raw `Hover`, `Focus`, or `Key` input events, or
     - Shell chrome state transitions such as switching Source Inspector tabs or toggling diagnostic overlays.
   - **No `navigate()` / Full `ResetDocument` on Form Control Edits:** Clients and showcase route handlers MUST **NEVER** call `navigate()` or emit a full `ResetDocument` in response to form control edits (`TextField`, `Toggle`, `Checkbox`, `Slider`, `Stepper`, `Picker`, `DatePicker`, `ColorPicker`). Doing so wipes active keyboard focus, destroys IME state, causes visual flicker, and pollutes back-stack history. Form edits MUST propagate via `InputEvent.EditControl` (`tag = 1`) or `InputEvent.AttributeMutation` (`tag = 7`) and reconcile via targeted incremental `RenderOp`s.
5. **Typing, Cursor & IME Draft Preservation (`FyreTextDraftState` Contract):**
   - Editable text controls (`<TextField>`, `<SecureField>`, `<TextEditor>`, `<TextInput>`) MUST guard local editing state using a per-node draft tracker modelled on `FyreTextDraftState`:
     - Record in-flight local edits (draft text, selection/caret range, pending echo value, and active IME composition flag).
     - When an incoming `RenderOp.SetControlState` echo matches the in-flight local edit OR arrives while an IME composition session (`compositionstart` through `compositionend`) is active, the client MUST **NEVER** reset the native widget's text buffer, abort IME composition, or jump the cursor/selection range.
     - Only apply a host `SetControlState` mutation to a focused text control when the incoming value genuinely diverges from the in-flight draft outside active IME composition (e.g., server-side formatting, validation rollback, or clear button).
     - Pure cursor or selection movement without a text value change MUST **NEVER** emit `InputEvent.EditControl` (`tag = 1`) as a spurious edit loop.
6. **Durable Two-Way Bindings on Retained Toolkits:**
   - Retained and declarative-property UI toolkits (e.g., Qt Quick / QML, GTK 4, WinUI 3, AppKit/UIKit) MUST synchronize host control state and modal visibility using **durable two-way bindings** or guarded change handlers (such as QML `Binding` objects or `onIncomingChanged` guards).
   - Clients MUST **NEVER** use destructive one-shot imperative assignments (e.g., QML `checked = ...`, `value = ...`, or `visible = ...` that silently overwrite and destroy a declarative binding expression), which bricks interactive controls or prevents modals/dialogs from reopening after the first interaction or `Escape` dismissal.
7. **Scoped Layout Isolation & Exact Key Event Consumption:**
   - **Scoped Layout Isolation:** Nested layout containers (`Box`/`ZStack`, `Row`/`HStack`, `Column`/`VStack`, `Grid`) MUST isolate their layout scopes cleanly so parent scope properties or receivers (such as Compose `BoxScope`, `RowScope`, `ColumnScope` alignment/weight modifiers) NEVER leak into nested descendant containers of a different layout type.
   - **Exact Key Event Consumption:** Native keyboard handlers MUST mark handled key events as consumed at the target control/scope and MUST NOT let a single keystroke bubble up through `N` ancestor container handlers — preventing `N×` duplicate character entry, `N×` shortcut firing, or `N×` `InputEvent.Key` amplification.
8. **Memory Pressure & Storage Flush:**
   - Clients MUST expose `handleMemoryPressure(level)` (`0 = warning`, `1 = critical`) forwarding `notifyMemoryPressure(level)` to the host AND trimming client-side caches (`ModifierParser` LRU, `FyreImageLoader` decoded cache, `NavigationCoordinator` frozen snapshots, and `FyreNodeStore.shrinkIfNeeded()`).
   - Clients MUST expose `flushStorage()` (wired to app backgrounding / termination hooks) calling `host.flushStorage()` and flushing pending Tier-2 `<head>` lifecycle cache writes.
9. **Multi-Window Coordination (`FyreWindowCoordinator`):**
   - On multi-window conformance classes (desktop, tablet, spatial), `FyreWindowCoordinator` tracks open secondary scenes/windows spawned via `window.open` / `CRANE_EVENT_WINDOW_OPEN`. On single-window targets (TV, wearable, TUI), window-open requests MUST degrade gracefully to in-place navigation or host delegate callback.
10. **Deep-Link Sanitization (`FyreDeepLinkConfiguration` & `FyreDeepLinkRouter`):**
    - Incoming Universal Links, App Links, and custom URL schemes MUST pass through `FyreDeepLinkConfiguration.resolve(url)`:
      - Always reject `javascript:`, `vbscript:`, `data:`, null bytes (`\0`, `%00`), ASCII control bytes (`< 0x20`, `0x7F`), backslashes (`\`, `%5c`), and dot-segment path traversal (`.`, `..`).
      - Reject userinfo (`user:pass@`) and port overrides on custom-scheme rewrites (`customSchemeToOrigin`).
      - Enforce `allowedSchemes` (default `["https", "http"]`) and optional `allowedHosts`.
      - Rejected deep links MUST emit `FYRE-NAV-003` and MUST NOT navigate.
11. **Bounded Restorable Session State (`FyreRestorableSessionState`):**
    - Clients MAY persist `{ schemaVersion, url, title, scrollOffsets }` for OS state restoration (e.g., `@SceneStorage`, `SavedStateHandle`, session JSON).
    - Encoded state MUST be hard-capped at **64 KiB (`65,536` bytes)**. On restore, clients MUST validate `schemaVersion` and re-run URL scheme allowlist validation (`http`/`https` only), dropping corrupt or oversized payloads cleanly with `FYRE-NAV-003`.

---

## 5. VML 2.0 Client-Side Parsing, Sanitization & Responsibility Boundary

### 5.1 Crane Core vs. Native Client Parsing Boundary

Conformant clients backed by Crane or `crane-mock` MUST NOT write a duplicate general-purpose VML XML parser. Responsibility is strictly partitioned:

| Parsing / Validation Concern | Owner | Notes |
|---|---|---|
| Full VML 2.0 XML 1.0 tokenization, entity decoding, XXE/DTD rejection, `<vml>`/`<head>`/`<body>` envelope parsing | **Crane / `crane-mock`** | Exposed via `crane_vml_parse_ex` and `LocalVMLMockHost` |
| Live DOM tree, `<script>` execution, incremental diff generation, `RenderCommit` emission | **Crane / `crane-mock`** | Native client only mirrors `RenderOp`s |
| Cold-start Tier-2 / Tier-3 `<head>` lifecycle template parsing before engine/network boot | **Client calling `crane_vml_parse_ex(..., extract_envelope = true)`** | Reuses `crane-mock`'s exact XML/VML parser — zero duplicate XML parser! |
| Attribute value typing & bounds sanitization (`NaN`, `±Inf`, ranges, URL schemes) | **Native Client (`SafeAttributes`)** | Emits `FYRE-ATTR-001` on invalid values |
| Exact case-sensitive tag lookup, typo suggestions, slot lookup, view fault isolation | **Native Client (`FyreElementRegistry` & Renderer)** | Emits `FYRE-TAG-001..003`, `FYRE-VIEW-001..002` |
| Native `style="..."` & resolved VSS statement modifier parsing | **Native Client (`ModifierParser`)** | See §6 |

### 5.2 Cold-Start `<head>` Envelope Extraction

To render branded `launch`, `connecting`, `disconnected`, and `error` templates before the network or Service Worker responds (Tiers 2–3 in §9.3), the client extracts lifecycle templates by invoking `crane_vml_parse_ex(vml, &next_id, /*extract_envelope=*/true, &wire, &err, &line, &col)` (or its bridge wrapper). Only **direct child elements of `<head>`** carrying `template="launch" | "connecting" | "disconnected" | "error"` are extracted as lifecycle templates (VML 2.0 §5.3). Extracted templates MUST be genuinely rendered through the client's VML/VSS renderer rather than discarded in favor of hardcoded native fallback cards (§9.3).

### 5.3 `SafeAttributes` Sanitization Contract

Native UI toolkits frequently assert, trap, or exhibit undefined layout behavior when handed `NaN`, `±Infinity`, negative dimensions, inverted ranges (`min > max`), or dangerous URLs. Every client MUST centralize attribute parsing behind a `SafeAttributes` helper enforcing:

1. **Finite Numbers:** Parse decimal numbers after trimming surrounding ASCII whitespace; reject `NaN`, `Infinity`, `-Infinity`, hex floats, and non-numeric strings with a `FYRE-ATTR-001` warning and safe default fallback.
2. **Non-Negative Extents:** Dimensions (`width`, `height`, `spacing`, `cornerRadius`, `lineWidth`, `padding`) MUST clamp or reject negative/non-finite values (`FYRE-ATTR-001`).
3. **Safe Closed Ranges:** Numeric range controls (`<Slider>`, `<Stepper>`, `<Gauge>`) MUST accept both dialect range syntax (e.g., `in="0...100"`) and explicit `min`/`max` attributes; inverted bounds (`min > max`) MUST be normalized safely (`min <= max`, or fallback default range) with a `FYRE-ATTR-001` warning.
4. **URL Scheme Allowlists & Mandatory `<Link>` Click Sanitization:** Navigation links, `<AsyncImage>`, `<Link>`, `<ShareLink>`, and `<FontFace>` MUST validate URLs via `SafeAttributes::sanitizeUrl()` against safe schemes (`http`, `https`; optional `data:` ONLY where explicitly permitted for images/fonts, and local bundle paths for bundled assets). Schemes `javascript:`, `vbscript:`, remote `file:`, null/control characters, and path-traversal segments MUST be rejected with `FYRE-ATTR-001`. Every `<Link>` click/activation handler MUST enforce `SafeAttributes::sanitizeUrl()` **before** invoking `navigate()` or launching an external OS `UriLauncher` / browser intent.
5. **Boolean Semantics (VML 2.0 §3.4):**
   - *Presence booleans* (`disabled`, `hidden`, `autofocus`, `decorative`): absent / `"false"` / `"0"` → `false`; `""` / matching attribute name / `"true"` / `"1"` → `true`.
   - *Explicit-value booleans* (`isOn`, `showsIndicators`, `isExpanded`, `aria-*`): require explicit `"true"` or `"false"` to override the element's default.

### 5.4 Case-Sensitive Tag Lookup, Fault Isolation & Frozen Snapshots

1. **Exact Case-Sensitive Lookup (`FYRE-TAG-001` & `FYRE-TAG-002`):**
   - `FyreElementRegistry` resolves `node.tagName` with exact byte-wise case sensitivity (`<VStack>` matches; `<vstack>` does not).
   - If no builder is registered for `node.tagName`:
     - Check the O(1) ASCII case-insensitive index (`suggest(tagName)`).
     - If a canonical casing match exists (e.g., `<vstack>` → `<VStack>`), emit `FYRE-TAG-002` with hint `"Did you mean <VStack>?"`.
     - Otherwise emit `FYRE-TAG-001`.
     - Render the node's child elements **transparently** inside a neutral group container without applying the unknown node's modifiers to unrelated children (VML 2.0 §15).
2. **Template Slot Lookup (`FYRE-TAG-003`):**
   - When a view or modifier references `:slotName` (e.g., `overlay(content: :badge)`) and no direct child element carries `template="slotName"`, emit `FYRE-TAG-003` and omit the missing slot cleanly.
3. **Fault-Isolated View Builders (`FYRE-VIEW-001` & `FYRE-VIEW-002`):**
   - Throwing or panicking custom/built-in view builders MUST be caught at the node boundary (`do/catch` in Swift/Kotlin, `try/catch` in C++, `std::panic::catch_unwind` + `Result` in Rust, `defer/recover` + `error` in Go), emit `FYRE-VIEW-001`, and degrade to an empty/placeholder view without disrupting sibling nodes.
   - Structural toolkit limits (e.g., `> 10` `<TableColumn>` children in SwiftUI `<Table>`, unsupported inline child inside `<Text>`, excessive `<Text>` nesting depth) MUST degrade cleanly and emit `FYRE-VIEW-002`.
4. **Frozen Snapshot Event Suppression (`isFrozenSnapshot`):**
   - When rendering a `FyreNodeSnapshot` during a swipe-back transition or offline preview, the render context MUST set `isFrozenSnapshot = true`.
   - Any non-navigation interactive input event (`activate`, `editControl`, `customEvent`, `attributeMutation`) originating from a frozen snapshot MUST be suppressed and emit `FYRE-EVT-002`, preventing duplicate actions against stale DOM node IDs.

---

## 6. VSS 1.0 Dialect Parsing, Modifier Engine & `@supports` Contract

### 6.1 Crane VSS Core vs. Native Dialect `ModifierParser` Boundary

Per [VSS 1.0 §1.4](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md#14-responsibility-boundary-vss-engine-vs-native-dialect-renderer), clients MUST NOT re-implement outer VSS stylesheet parsing or cascading:

| VSS 1.0 Stage | Owner | Notes |
|---|---|---|
| `<link rel="stylesheet">`, `<style>`, `@import` (max depth 8, cycle check), CORS, PWA caching, `Content-Type` dialect filtering | **Crane / `crane-mock` VSS Core** | Skips foreign `text/<other>+vss` sheets cleanly |
| Comment stripping, `@layer`, `@media`, `@font-face`, `&` nesting desugaring, brace disambiguation | **Crane / `crane-mock` VSS Core** | Framework-agnostic |
| Case-sensitive selector matching (CSS Selectors 4 + `::slot(...)`), specificity `(A,B,C)`, interactive pseudo-classes | **Crane / `crane-mock` VSS Core** | Incremental subtree invalidation |
| Two-pass cascade: Phase 1 `--*` inheritance/override; Phase 2 ordered modifier accumulation, `reset;`, `var()` & `attr()` expansion, inline `style="..."` folding | **Crane / `crane-mock` VSS Core** | Emits pre-split statements + interned `RenderCommit.style_table` |
| Parsing & executing native dialect modifier statements (e.g., `padding(16)`, `foregroundStyle(.primary)`, `fillMaxWidth()`) | **Native Client (`ModifierParser`)** | Zero-dependency, LRU-cached, DoS-bounded |
| VSS §11 context-specific modifier partitioning (when toolkit requires it) | **Native Client** | See §6.3 |
| Answering signature-level `@supports (...)` probes | **Native Client (`crane_supports_probe_fn`)** | Lock-free; memoized by engine |

### 6.2 Lexer/Parser Architecture, LRU Cache & Security Budgets

Every client's native `ModifierParser` MUST satisfy the following engineering and security invariants:

1. **Zero-Dependency Lexer/Parser:** Built in the host language with zero external parser-generator or scripting-engine dependencies. MUST accept both dot-chaining (`.padding(16).bold()`) and semicolon/newline separation (`padding(16); bold()`), permissive whitespace, single- and double-quoted strings, CSS color shorthands (`#RGB`, `#RRGGBB`, `#RRGGBBAA`, `rgb(...)`, `rgba(...)`, `hsl(...)`), and reject host-language declarations (`struct`, `func`, `let`, `var`, `if`, `for`, `switch`, trailing closures `{ ... }`) with `FYRE-MOD-004`.
2. **Hard Security & DoS Budgets (`FYRE-MOD-004`):**
   Every parser MUST enforce bounded resource limits BEFORE allocating unbounded ASTs or caching results:

   | Budget | Normative Default Limit | Behavior When Exceeded |
   |---|---|---|
   | **Input Style Byte Length** | `32,768` bytes (`32 KiB`) | Reject immediately before lexing & bypass LRU cache; emit `FYRE-MOD-004` |
   | **Modifiers per Node / Style** | `128` modifier calls | Cap execution at 128 modifiers; emit `FYRE-MOD-004` |
   | **Expression Nesting Depth** | `64` levels | Abort deeply nested expression iteratively/safely; emit `FYRE-MOD-004` |
   | **AST Node Budget** | `1,024` AST nodes per style | Stop parsing excess AST nodes; emit `FYRE-MOD-004` |
   | **Parse Issues Cap** | `32` issues per style | Suppress additional issues for that parse pass; emit `FYRE-MOD-004` |

3. **512-Entry Bounded LRU Cache + `modifierGeneration` Invalidation:**
   - Parsed modifier chains MUST be cached in a bounded LRU cache (RECOMMENDED capacity: **512 entries**) keyed by `(statementOrStyleString, modifierGeneration)`.
   - Whenever a custom modifier is registered or unregistered (§7.2), `FyreElementRegistry` MUST atomically increment `modifierGeneration`, instantaneously invalidating stale cache entries without requiring lock-heavy cache sweeps.
   - Statements containing dynamic `attr(...)` expressions evaluated natively (when not already expanded by Crane VSS Core) MUST bypass the static LRU cache so attribute mutations take effect immediately.
4. **Performance Target:** Cold parsing of a typical 4-modifier chain (e.g., `padding(16).background(#1e293b).cornerRadius(12).opacity(0.95)`) SHOULD complete in **< 50 µs** in Release builds, and LRU cache hits in **< 1 µs**.

### 6.3 Value Resolution (`SyntaxConvertible`) & VSS §11 Partitioning

1. **Typed Argument Resolution (`FYRE-MOD-001` & `FYRE-MOD-002`):**
   - Each modifier decodes typed arguments (colors, lengths, edges, alignments, fonts, shapes, animations, `$bindings`, `:slot` references) via idiomatic value converters (`SyntaxConvertible` / argument decoders).
   - An unrecognized modifier name emits `FYRE-MOD-001` and skips ONLY that modifier call.
   - A recognized modifier whose arguments fail type, arity, or bounds validation emits `FYRE-MOD-002` and skips ONLY that modifier call.
2. **VSS 1.0 §11 Cross-Statement Context-Specific Partitioning (`FYRE-MOD-003`):**
   - For toolkits with typed modifier return constraints (such as SwiftUI `Text`/`Image`/`Shape` modifiers returning `Text`/`Image`/`Shape` rather than `some View`, or Jetpack Compose separating Material 3 text/container properties from `Modifier` chains):
     - **Within a single statement** (or inline `style="..."` chain): strict author order applies; a context-specific modifier appearing *after* a generic `View` modifier acts as an intra-statement barrier violation, MUST emit `FYRE-MOD-003`, and MUST be skipped cleanly.
     - **Across separate VSS statements** (merged from multiple cascade rules in `RenderCommit`): the renderer MAY partition strictly context-specific modifier statements ahead of generic `View` modifier statements — preserving relative cascade order within each bucket — so utility classes (e.g., `.padded` + `.bold`) compose cleanly.
     - Applying a context-only modifier (e.g., `resizable()` on a `<VStack>`, or `fill(...)` on a `<Text>`) to an incompatible element type MUST emit `FYRE-MOD-003` and skip that modifier.

### 6.4 Lock-Free `@supports` Probe Callback & Memoization

To evaluate VSS `@supports (<modifier-call>)` signature queries accurately (e.g., `@supports (glassEffect())`, `@supports (tabViewStyle(.sidebarAdaptable))`), the client supplies a `crane_supports_probe_fn` callback when calling `setDialectCapabilities`:

```c
typedef bool (*crane_supports_probe_fn)(void *ctx, crane_bytes_t modifier_statement);
```

**Normative Probe Contract (1:1 `@supports` Truth Rule):**
1. **Lock-Free & Pure:** The callback MAY be invoked from any Crane engine thread during VSS stylesheet evaluation. It MUST NOT acquire UI-thread locks, MUST NOT call back into `crane_mock_host_*`, MUST NOT mutate DOM/view state, MUST NOT unwind across FFI (§4.3), and MUST NOT emit user-facing warnings for intentionally probed unsupported modifiers.
2. **Exact Visual/Behavioral Truth Semantics (Zero Ghost/Dead Modifiers):** Return `true` **if and only if**:
   - The client's `ModifierParser` recognizes the modifier name AND validates that exact signature/arity/argument types on the current platform & OS version, **AND**
   - The native toolkit renderer genuinely consumes and visually/behaviorally applies the modifier's effect (zero unimplemented stubs, zero no-op fallback returns, and zero silent parser↔renderer key drift such as a C++ `ModifierParser` producing a property key never read by QML `FyreNodeRenderer`).
   - Any modifier that is unimplemented, dead, or silently dropped by the renderer MUST NOT appear in `DialectManifest.modifiers` (§3.4) and MUST return `false` from `crane_supports_probe_fn`.
3. **Engine Memoization:** Crane / `crane-mock` memoizes probe results per `(capabilities_version, normalized_query)` against the boot-time immutable `DialectManifest` / `DialectCapabilities` (§3.5). (In test harnesses that replace the mock manifest, incrementing `capabilities_version` clears the memoization cache.)

---

## 7. Client Extensibility APIs (Custom Views, Modifiers, Styles & JS Bindings)

A core promise of Fyre is that applications can extend any native client with proprietary native views, custom modifiers, runtime stylesheets, and JS↔Native RPCs without forking the client library or modifying Crane.

### 7.1 Custom Views & Elements

Every client MUST allow host applications to register custom native UI views on `FyreElementRegistry` (and forward convenience wrappers on `FyreEngine`):

1. **Exact PascalCase Registration & Boot Manifest Inclusion:** Registering a custom view accepts the exact case-sensitive `tagName`, an optional `ElementDescriptor` (carrying `observedAttributes`, `formAssociated`, `controlStateSchema`, `defaultAriaRole`, `templateSlots`, `contextSpecificModifiers`, `jsProperties`, `jsMethods`, `dispatchedEvents`), and a native builder/renderer closure. Registration MUST occur before `FyreEngine.start()` (§3.5), MUST reject reserved lowercase envelope tags (§3.2), and MUST be included in the boot-time `DialectManifest` published to the engine host.
2. **Fault Isolation (`FYRE-VIEW-001`):** Throwing/panicking view builders MUST be caught at the node boundary and isolated (`FYRE-VIEW-001`).
3. **Pre-Boot Override:** Re-registering an existing tag name before `start()` replaces the active builder (latest wins), allowing applications to override built-in views cleanly before the dialect manifest is frozen at boot.

#### Verified Cross-Language Reference Signatures

| Client | Language | Custom View Registration API |
|---|---|---|
| **`fyre-swiftui`** | Swift 6 | `registry.registerView("BadgeCard") { node, ctx in ... }` · `registry.registerThrowingView("Chart", descriptor: ...) { node, ctx in ... }` |
| **`fyre-jetpack`** | Kotlin | `registry.registerElement("BadgeCard", descriptor, renderer)` · `registry.registerDescriptor(desc)` · `registry.registerThrowingPrep("Chart") { ... }` |
| **`fyre-qt`** | C++20 / QML | `registry.registerView("BadgeCard", descriptor, builder)` · `registry.unregisterView("BadgeCard")` |
| **`fyre-ratatui`** | Rust | `engine.register_widget("BadgeCard", descriptor, builder)` · `engine.register_throwing_widget("Chart", descriptor, builder)` |
| **`fyre-bubbletea`** | Go | `engine.RegisterElement("BadgeCard", descriptor, renderer)` |

### 7.2 Custom Modifiers

Every client MUST allow applications to register custom native modifiers usable in both inline `style="..."` and external/inline VSS stylesheets:

1. **LIFO Override & Fallback:** Multiple handlers registered for the same modifier name MUST evaluate in **LIFO order** (most recently registered handler first). If an override handler rejects a call's arguments (parse/type mismatch), evaluation SHOULD fall back to the next handler in the stack before emitting `FYRE-MOD-002`.
2. **Context Targeting:** Toolkits with context-specific modifier rules (§6.3) MUST expose context-typed registration (`registerViewModifier`, `registerTextModifier`, `registerImageModifier`, `registerShapeModifier` in SwiftUI; `register_context_modifier(name, allowed_tags, handler)` in Ratatui; `allowedTags` parameter in Bubble Tea) so VSS §11 partitioning and `FYRE-MOD-003` enforcement work identically for custom and built-in modifiers.
3. **Cache Invalidation & Boot `@supports` Visibility:** Registering custom modifiers MUST occur before `FyreEngine.start()` (§3.5) and MUST increment `modifierGeneration` (invalidating any pre-warmed LRU entries) so the boot-time `DialectManifest` / `DialectCapabilities` and `crane_supports_probe_fn` immediately report `@supports (myCustomModifier(...))` as `true`.

#### Verified Cross-Language Reference Signatures

| Client | Language | Custom Modifier Registration API |
|---|---|---|
| **`fyre-swiftui`** | Swift 6 | `registry.registerViewModifier(MyMod.self)` · `registerTextModifier(...)` · `registerImageModifier(...)` · `registerShapeModifier(...)` |
| **`fyre-jetpack`** | Kotlin | `registry.registerModifier("glowBorder") { call, node, chain -> ... }` |
| **`fyre-qt`** | C++20 | `registry.registerModifier("acrylicBlur", handler)` · `registry.unregisterModifier("acrylicBlur")` |
| **`fyre-ratatui`** | Rust | `engine.register_modifier("neonFrame", handler)` · `styleRegistry.register_context_modifier("sparkColor", &["Sparkline"], handler)` |
| **`fyre-bubbletea`** | Go | `engine.RegisterModifier("neonFrame", allowedTags, handler)` |

### 7.3 Custom Stylesheets & Token Overlays

Clients and servers compose styling through four standard VSS 1.0 layers (no proprietary `<Style url="..."/>` elements):

1. **External Dialect Stylesheets:** `<link rel="stylesheet" type="text/<dialect>+vss" href="/styles/app.vss"/>` fetched and PWA-cached by Crane.
2. **Shared Dialect-Agnostic Token Sheets:** `<link rel="stylesheet" type="text/vss" href="/styles/tokens.vss"/>` or `@import url("/styles/tokens.vss") layer(tokens);` defining `--*` custom properties, `@media` breakpoints, and `@font-face` rules shared across all 5 clients verbatim.
3. **Inline `<style>` Blocks:** `<style type="text/<dialect>+vss">...</style>` or `<style type="text/vss">...</style>` inside `<head>`.
4. **Host Stylesheet Registration & Runtime Token Overlays:** Against `LocalVMLMockHost` (or embedder host overrides), applications MAY register bundled/virtual stylesheets via `host.registerStylesheet(path, contentType, body, offlineCached)` and drive runtime theme overlays by updating `--*` tokens via `setClientProfile` (triggering `@media (prefers-color-scheme: ...)` / `@media (theme: ...)`) or emitting incremental `SetAttribute` / `SetResolvedStyles` commits.

### 7.4 Two-Way Native Bindings (`$binding`), `attr()`, `CustomEvent` & `NativeFunction`

#### 1. Two-Way Native Bindings (`$attrName`)
When a modifier binds native interactive or presentation state to an attribute on the same element (e.g., `sheet(isPresented: $showSheet, content: :details)`, `searchable(text: $query)`):
1. When the user mutates the native state (e.g., swiping down to dismiss a sheet or typing in a search bar), the client MAY optimistically update the local `FyreNode` attribute to prevent UI flicker, AND
2. MUST dispatch `InputEvent.AttributeMutation` (`tag = 7`) carrying `{ node_id, name: "<attrName>", value: "<serialized>", event_name: "<attrName>Changed", detail_json: "{\"value\":...}" }` so the DOM and JS remain the single source of truth (VML 2.0 §6.3).

#### 2. Reactive `attr(...)` Expressions
- When resolved by Crane VSS Core, `attr(name [type(<t>)][, fallback])` is expanded during Phase 2 cascade and re-emitted whenever the attribute changes.
- When evaluated natively inside inline `style="..."`, any statement containing `attr(...)` MUST bypass the static LRU cache and read strictly from the **same node's** attributes (never ancestors or siblings).

#### 3. Strict `CustomEvent` JSON Validation (`FYRE-EVT-001`)
Before dispatching `InputEvent.CustomEvent` (`tag = 6`) or `InputEvent.AttributeMutation` (`tag = 7`), the client MUST validate that `detail_json` (when present) is well-formed UTF-8 JSON containing only finite numbers (never `NaN` or `±Infinity`). Invalid payloads MUST be dropped cleanly and emit `FYRE-EVT-001`.

#### 4. `NativeFunction` JS↔Native RPC Bridge
Applications register named native handlers callable from page JavaScript or generated `VmlElement` methods (`ElementDefinitionSpec.js_methods`):

```c
/* crane_mock.h (v0.2.0) */
typedef crane_owned_bytes_t (*crane_native_function_fn)(
    void *ctx,
    crane_tab_id tab_id,
    crane_node_id node_id,
    crane_bytes_t function_name,
    crane_bytes_t argument_json
);

void crane_mock_host_set_native_function_hook(
    crane_mock_host_t *host,
    crane_native_function_fn hook,
    void *ctx,
    crane_destroy_ctx_fn destroy_ctx
);

crane_mock_status crane_mock_host_invoke_native_function(
    crane_mock_host_t *host,
    crane_tab_id tab_id,
    crane_node_id node_id,
    crane_bytes_t function_name,
    crane_bytes_t argument_json,
    crane_owned_bytes_t *out_result_json
);
```

- **JNI Binding:** `nativeHostSetNativeFunctionHook` / `nativeHostInvokeNativeFunction`.
- **Cross-Language API:** `registry.registerFunction("name", handler)` (Swift, Kotlin, C++), `engine.register_function("name", handler)` (Rust), `engine.RegisterFunction("name", fn)` (Go).
- Registering or unregistering a native function MUST synchronize `DialectManifest.native_functions` with the engine host. Calling an unknown function MUST return a structured JSON error payload without crashing.

---

## 8. Client Capabilities & Privacy-Isolated Module Architecture

### 8.1 Capability Registry & Host Invocation Bridge

Native OS services (clipboard, file picker, share sheet, haptics, geolocation, motion sensors, local notifications) are exposed uniformly through a **Capability Registry** (`registerCapability`, `unregisterCapability`, `capability(for:)`) wired directly into the engine host:

```c
/* crane_mock.h (v0.2.0) */
typedef crane_owned_bytes_t (*crane_capability_invoke_fn)(
    void *ctx,
    crane_bytes_t capability_id,
    crane_bytes_t method,
    crane_bytes_t payload_json
);

void crane_mock_host_register_capability_id(crane_mock_host_t *host, crane_bytes_t capability_id);
void crane_mock_host_unregister_capability_id(crane_mock_host_t *host, crane_bytes_t capability_id);

void crane_mock_host_set_capability_hook(
    crane_mock_host_t *host,
    crane_capability_invoke_fn hook,
    void *ctx,
    crane_destroy_ctx_fn destroy_ctx
);

crane_mock_status crane_mock_host_invoke_capability(
    crane_mock_host_t *host,
    crane_bytes_t capability_id,
    crane_bytes_t method,
    crane_bytes_t payload_json,
    crane_owned_bytes_t *out_result_json
);
```

- **JNI Binding:** `nativeHostRegisterCapabilityId`, `nativeHostUnregisterCapabilityId`, `nativeHostSetCapabilityHook`, `nativeHostInvokeCapability`.
- **Registration Lifecycle:**
  1. Applications register built-in and opt-in capabilities on `FyreElementRegistry` before `FyreEngine.start()` (§3.5).
  2. During `FyreEngine.start()`, each registered capability ID is registered via `host.registerCapabilityID(id)` and included in the boot-time `DialectManifest` (`capability_ids`).
  3. Incoming `crane_capability_invoke_fn` invocations route `(capability_id, method, payload_json)` to the registered provider and return owned UTF-8 JSON allocated with `crane_alloc_bytes` (or `{ "error": "..." }` if unregistered or denied).
- **Live Capability I/O Honesty & Canonical ID Mandate:**
  1. **Real OS / Terminal I/O Required in Live Apps:** Layer-2 built-in capabilities MUST be connected to real OS or terminal I/O in live applications and showcase runners. Clients MUST NOT ship disconnected/no-op default wirings that report fake success — specifically forbidding `writer == nil` silently printing `[Copied!]`, `emit_to_stdout: false` in live terminal apps, stubbed OS clipboard/haptics returning `{ "ok": true }` without executing OS/terminal I/O, or dropped `UriLauncher` / external URL open handlers. (Automated unit tests MAY inject an explicit in-memory test double, never as the live runtime default.)
  2. **Exact Canonical Dot-Separated Capability IDs:** Every client MUST register capabilities under the exact canonical dot-separated IDs: `fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, and `fyre.notifications`. Registering drifted or non-canonical identifiers (such as `file_picker` or `file-picker`) in `DialectManifest.capability_ids` is strictly FORBIDDEN.
  3. **Non-Blocking Execution & Zero-Unwind FFI Safety:** Per §4.3, `crane_capability_invoke_fn` trampolines MUST catch panics/exceptions (`std::panic::catch_unwind`, Go `recover()`, C++ `catch (...)`, JNI exception clear) so errors never unwind across FFI/cgo. Capability handlers MUST NEVER call `runBlocking` or block the UI/Main thread (preventing `FILE_PICKER` / `MOTION` deadlocks when OS activity/sensor callbacks deliver results on the Main dispatcher).

### 8.2 Standard Capability IDs & Resource Fetchers

Fyre standardizes **7 canonical capability IDs** partitioned strictly into two privacy tiers, plus **2 pluggable resource fetchers**:

#### Tier A — Built-In Privacy-Safe Capabilities (MAY Ship in Layer 2 Core)
These capabilities require zero static App Store / Play Store privacy usage-description keys (`Info.plist` / `AndroidManifest.xml` dangerous permissions) in the core library:

| Canonical ID | Methods / Operations | Privacy & Platform Notes |
|---|---|---|
| `fyre.clipboard` | `read` (`readString`), `write` (`writeString`) | `UIPasteboard` / `NSPasteboard` / `ClipboardManager` / `QClipboard` / OSC 52 terminal clipboard |
| `fyre.filePicker` | `pick` (`pickFiles(accept, multiple)`), `list`/`select` (TUI) | System user-initiated document picker (`UIDocumentPickerViewController`, `NSOpenPanel`, `ActivityResultContracts.OpenDocument`, `QFileDialog`, TUI directory selector) — requires no broad storage permission |
| `fyre.share` | `share(title, text, url)` | System share sheet (`UIActivityViewController`, `NSSharingServicePicker`, Android `Intent.ACTION_SEND`, Qt desktop share/portal) |
| `fyre.haptics` | `trigger(kind)` / `impact(style)` | `UIImpactFeedbackGenerator` / `NSHapticFeedbackManager` / `HapticFeedback` / terminal visual/BEL feedback |

#### Tier B — Mandatory Privacy-Isolated Opt-In Modules (MUST Ship in Layer 3 Separate Targets)
Core runtime targets (`FyreSwiftUI`, `fyre-jetpack`, `fyre-qt`, etc.) **MUST NEVER** statically link, dynamically link, or merge permissions for these frameworks. Each MUST live in a dedicated opt-in module:

| Canonical ID | Opt-In Module Name | Methods / Operations | Restricted OS Frameworks / Permissions Isolated |
|---|---|---|---|
| `fyre.geolocation` | `FyreLocation` / `:fyre-location` / `fyre-location` | `requestCurrentPosition()` → `{ latitude, longitude, accuracy, altitude?, altitudeAccuracy?, heading?, speed? }` | Apple `CoreLocation` (`NSLocationWhenInUseUsageDescription`), Android `ACCESS_COARSE_LOCATION` / `ACCESS_FINE_LOCATION`, Qt `Qt6::Positioning` |
| `fyre.motion` | `FyreMotion` / `:fyre-motion` / `fyre-motion` | `requestCurrentMotion()` → `{ acceleration{X,Y,Z}, rotationRate{Alpha,Beta,Gamma}, attitude{Roll,Pitch,Yaw}, timestamp }` | Apple `CoreMotion` (`NSMotionUsageDescription`), Android `SensorManager` / `BODY_SENSORS`, Qt `Qt6::Sensors` |
| `fyre.notifications` | `FyreNotifications` / `:fyre-notifications` / `fyre-notifications` | `requestPermission()`, `post(title, body)` | Apple `UserNotifications`, Android `POST_NOTIFICATIONS` (`NotificationManagerCompat`), Linux/Qt `org.freedesktop.Notifications` (DBus) |

> **Normative Canonical Capability ID Rule:** ALL Fyre clients — GUI, Spatial, TV, Wearable, and TUI alike — MUST register and publish the exact canonical dot-separated IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`) in `DialectManifest.capability_ids`. Drifted IDs such as `file_picker` or `file-picker` MUST NOT be registered or advertised. (TUI clients maintaining backward compatibility with legacy callers MAY accept short aliases internally on dispatch only after registering the canonical `fyre.*` IDs.)

#### Pluggable Authenticated Resource Fetchers
To ensure remote images and fonts inherit Crane's cookies, TLS trust store, Service Workers, and proxy settings when connected to real Crane (while working standalone via OS HTTP clients against `crane-mock`), GUI clients MUST define two injectable interfaces on `FyreEngine`:
1. **`FyreImageResourceFetcher`:** `fetchImageData(from: url, maxBytes: Int) -> { data, mimeType?, statusCode? }`
2. **`FyreFontResourceFetcher`:** `fetchFontData(from: url, maxBytes: Int) -> { data, mimeType?, statusCode?, eTag? }`

### 8.3 Reference 5-Client Capability Support Matrix

| Capability | `fyre-swiftui` | `fyre-jetpack` | `fyre-qt` | `fyre-ratatui` | `fyre-bubbletea` |
|---|---|---|---|---|---|
| **`fyre.clipboard`** | Built-in (`UIPasteboard` / `NSPasteboard`) | Built-in (`ClipboardManager`) | Built-in (`QClipboard`) | Built-in (OSC 52 + in-memory fallback) | Built-in (OSC 52 + in-memory fallback) |
| **`fyre.filePicker`** | Built-in (`UIDocumentPicker` / `NSOpenPanel`; skip on tvOS/watchOS) | Built-in (`OpenDocument`; skip on Wear/TV) | Built-in (`QFileDialog`) | Built-in (interactive TUI directory browser) | Built-in (interactive TUI directory browser) |
| **`fyre.share`** | Built-in (`UIActivityViewController` / `NSSharingService`) | Built-in (`Intent.ACTION_SEND`) | Built-in (XDG portal / desktop intent) | Skipped (no OS share sheet in terminal) | Skipped (no OS share sheet in terminal) |
| **`fyre.haptics`** | Built-in (`UIImpactFeedbackGenerator` / `NSHapticFeedbackManager` / `WKInterfaceDevice`) | Built-in (`HapticFeedback` / `Vibrator`) | Skipped (no desktop haptic motor) | Built-in (terminal BEL / visual flash) | Built-in (terminal BEL / visual flash) |
| **`fyre.geolocation`** | Opt-in `FyreLocation` (`CoreLocation`) | Opt-in `:fyre-location` (`FusedLocationProvider`) | Opt-in `fyre-location` (`QtPositioning` / mock) | Skipped (no GPS hardware in terminal) | Skipped (no GPS hardware in terminal) |
| **`fyre.motion`** | Opt-in `FyreMotion` (`CoreMotion`) | Opt-in `:fyre-motion` (`SensorManager`) | Opt-in `fyre-motion` (`QtSensors` / mock) | Skipped (no IMU hardware in terminal) | Skipped (no IMU hardware in terminal) |
| **`fyre.notifications`** | Opt-in `FyreNotifications` (`UserNotifications`) | Opt-in `:fyre-notifications` (`NotificationManagerCompat`) | Opt-in `fyre-notifications` (DBus / `QSystemTrayIcon`) | Built-in (OSC 9 / OSC 99 terminal toast — zero OS permission) | Built-in (OSC 9 / OSC 99 terminal toast — zero OS permission) |

### 8.4 Mandatory Build-Time Privacy Isolation Audit Gate

Every GUI Fyre client shipping opt-in privacy modules MUST enforce an automated **Privacy Isolation Audit** on Release builds of its core runtime & starter app:

- **Apple (`fyre-swiftui`):** Run `otool -L` on Release binaries linked only against `FyreSwiftUI` + `FyreBridge` and assert **ZERO** linkage against `CoreLocation.framework`, `CoreMotion.framework`, `UserNotifications.framework`, `AVFoundation.framework`, `Contacts.framework`, or `Photos.framework`, AND ship a valid `PrivacyInfo.xcprivacy` manifest.
- **Android (`fyre-jetpack`):** Run `aapt2 dump permissions` on the core AAR / starter APK built without opt-in modules and assert **ZERO** merged dangerous permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `POST_NOTIFICATIONS`, `BODY_SENSORS`, `CAMERA`, `READ_CONTACTS`).
- **Desktop / C++ (`fyre-qt`):** Inspect `CMakeLists.txt` target link libraries (`INTERFACE_LINK_LIBRARIES`) and `otool -L` / `ldd` on `libfyre-qt` and assert **ZERO** linkage against `Qt6Positioning`, `Qt6Sensors`, or DBus notification daemons unless the opt-in library target is explicitly linked.

---

## 9. Navigation, History, Modals, Dialogs & 4-Tier Lifecycle / PWA Offline

### 9.1 `NavigationCoordinator`, History & Frozen Back-Stack Snapshots

Every `FyreTabSession` owns a `NavigationCoordinator` synchronized with Crane's session history:

1. **Navigation Event Kinds (`NavigationKind` `0..3`):**
   - `0 = committed`: Full document navigation committed. Push or replace stack entry per `presentationHint`.
   - `1 = same_document_push`: `history.pushState` or fragment push — appends history entry without resetting document root.
   - `2 = same_document_replace`: `history.replaceState` — updates top history entry URL/title in place.
   - `3 = same_document_traverse`: Back/forward traversal (`popstate`) — moves cursor to matching `entry_index` / `entry_key`.
2. **History Traversal Bounds:**
   - `goBack()` dispatches `goHistory(-1)`; `goForward()` dispatches `goHistory(+1)`; `goHistory(delta)` MUST clamp `delta` to **`[-1024, +1024]`** (rejecting `0` as a no-op) to prevent integer overflow or pathological history walks.
   - `popToRoot()` computes the exact negative delta to index `0` and unwinds the native navigation stack cleanly.
3. **16-Entry LRU Frozen Back-Stack Snapshots:**
   - Before pushing a new screen onto the navigation stack, `NavigationCoordinator` SHOULD capture an immutable `FyreNodeSnapshot` of the outgoing tree keyed by `entry_key` in a bounded **16-entry LRU cache**.
   - During interactive swipe-back / pop transitions, the outgoing entry renders from its frozen snapshot with `isFrozenSnapshot = true` (suppressing stale interactive events with `FYRE-EVT-002`) so animations run at native 60/120 fps without mutating the live DOM prematurely.
4. **Navigation Watchdogs & Error Banner (`FYRE-NAV-001`..`003`):**
   - If a pushed navigation destination or modal sheet fails to mount within the watchdog timeout (e.g., blocked by a colliding host presentation), emit `FYRE-NAV-001`.
   - If a popped destination remains mounted after `pop` / `popToRoot`, emit `FYRE-NAV-002`.
   - When a navigation fails while a healthy `<body>` is already visible (`CRANE_EVENT_NAVIGATION_FAILURE`), surface a non-blocking error banner (with Retry and Dismiss actions) and emit `FYRE-NAV-003` instead of destroying the user's current screen.

### 9.2 Modal Presentations & FIFO Dialogs

1. **Presentation Hints (`PresentationHint` `0..5`):**
   - `0 = none` (default push or root replace)
   - `1 = push` (push onto native navigation stack)
   - `2 = replace` (replace current entry)
   - `3 = sheet` (present destination in a native modal sheet; dismissing via swipe/Escape syncs `history.back()` to the engine)
   - `4 = full_screen_cover` (present destination in an opaque full-screen cover distinct from `sheet`; dismissing syncs back to history)
   - `5 = pop_to_root` (unwind stack to root entry)
2. **FIFO Pending Dialog Queue (`alert`, `confirm`, `prompt`):**
   - Incoming `CRANE_EVENT_DIALOG_REQUEST` payloads (`kind: 0=alert, 1=confirm, 2=prompt`) MUST be enqueued in a strict FIFO `pendingDialogs` queue keyed by `requestID: u64`.
   - Only the head dialog is presented natively at a time. When the user confirms, cancels, or submits prompt text, the client invokes `host.respondDialog(requestID, DialogResponse{ accepted, text })`, dequeues the exact matching `requestID`, and advances to the next queued dialog.
   - Closing a tab MUST auto-cancel any pending dialogs belonging to that tab so Crane's JS execution thread never deadlocks waiting for a response.

### 9.3 4-Tier `<head>` Lifecycle Template Cascade & Per-Origin Disk Cache

Per [VML 2.0 §5.4](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#54-four-tier-resolution-cascade), clients MUST resolve lifecycle templates for `(kind: launch | connecting | disconnected | error, origin)` in strict priority order:

1. **Tier 1 (`liveRemoteHead`):** Extracted from the most recent VML `<head>` committed for `origin` in the current process session.
2. **Tier 2 (`persistedRemoteHead` — Per-Origin Disk Cache):**
   - Persisted per normalized origin (`scheme://host[:port]`) using a deterministic **SHA-256** hex filename hash inside the app's cache/application-support directory.
   - JSON envelope MUST carry `schemaVersion = 1`, `origin`, `updatedAt`, and serialized `<head>` lifecycle templates (`launch`, `connecting`, `disconnected`, `error`).
   - Hard disk budgets: **`<= 128 KiB` (`131,072` bytes) per origin** and **`<= 32` origins LRU** (evicting least-recently-used origins atomically).
   - **Asynchronous Off-UI-Thread I/O:** Tier-2 disk reads and writes MUST execute asynchronously off the UI/render thread (§4.3) so writing updated `<head>` caches never causes 60/120 fps frame hitches.
   - **Non-Destructive Merge Rule:** A page whose `<head>` omits lifecycle templates MUST NOT wipe previously cached Tier-2 templates for that origin. Corrupt, oversized, or wrong-schema cache files MUST be discarded silently with `FYRE-LIFECYCLE-001` (never crashing cold start).
3. **Tier 3 (`bundled`):** App-bundled VML file registered via `registerBundledVML(...)` / `Bundle.main` / Android `assets`, guaranteeing branded offline UX on a fresh install with zero connectivity.
4. **Tier 4 (`builtIn`):** Minimal native toolkit fallback UI used **ONLY** when Tiers 1–3 do not supply `kind`.

**Real Lifecycle Template Rendering Rule (Anti-Stub):** When a lifecycle template is resolved from Tiers 1–3, the client MUST genuinely render that template's parsed VML node tree through the client's real VML/VSS native renderer (preserving its elements, VSS styles, `<Text context="...">` substitutions, and `<Button action="retry|reload|back">` triggers). Clients MUST **NEVER** parse or extract `<head>` lifecycle VML templates only to discard their node tree and display a hardcoded native fallback card in their place.

### 9.4 PWA-Aware Connectivity, Reachability & Zero-JS Offline Actions

1. **Reachability vs. Session Connection State:**
   - `FyreReachabilityMonitor` (`NWPathMonitor`, Android `ConnectivityManager`, Qt `QNetworkInformation`, TUI reachability hook) MUST forward OS connectivity changes to the host via `setNetworkReachability({ is_connected, is_expensive, is_constrained, interface_kind })`.
   - `ConnectionState` (`launch`, `connecting`, `connected`, `disconnected(reason?)`, `error(NavigationFailure)`) is owned by the engine session — NEVER conflated with OS reachability!
   - If a route loads successfully from Crane's PWA Service Worker / Cache API while the device is offline, `ConnectionState` remains **`connected`** (`hasRenderedBody == true`). Clients MUST NOT display a `disconnected` screen over a functioning offline PWA page.
2. **`presentation="automatic | overlay | replace"` Semantics:**
   - **Cold start (`hasRenderedBody == false`):** All three values render full-screen.
   - **Live session (`hasRenderedBody == true`):**
     - `automatic` (default) and `overlay` render as a non-blocking overlay while keeping `<body>` visible underneath.
     - `replace` renders an opaque full-screen cover **while keeping `FyreNodeStore` alive in memory underneath**, so scroll position and form state snap back intact on recovery or `action="back"`.
3. **Zero-JS Declarative Offline Hooks (Active ONLY Inside Lifecycle Templates):**
   - `<Button action="retry">` — Retries the last failed navigation URL (or reloads/re-opens tab).
   - `<Button action="reload">` — Reloads the active tab session.
   - `<Button action="back">` — Dismisses an uncommitted failure cover over an intact `<body>`, or traverses history backward if no `<body>` is rendered.
   - `<Text context="errorMessage | statusCode | failedURL">fallback</Text>` — Substitutes the live runtime error string, HTTP status code, or failed URL when non-null; otherwise renders the element's static child text.
4. **PWA `autoReloadOnReconnect` Policy:**
   - When `FyreReachabilityMonitor` transitions from offline to online:
     - If `ConnectionState` is `disconnected` or `error` (or a navigation failed while offline), the session SHOULD automatically retry the failed route (when `autoReloadOnReconnect` is enabled, default `true` for failed/disconnected states).
     - If `ConnectionState` is already `connected` (e.g., an active offline PWA page), the client MUST NOT blindly force-reload the page unless the host application explicitly opts in.

---

## 10. Media, Remote Fonts, Animations, Accessibility, Focus, Scroll & Geometry

### 10.1 Remote Web Fonts (`FyreFontRegistry`)

GUI conformance classes MUST implement `FyreFontRegistry` to support both VML `<FontFace>` elements and VSS `@font-face` rules delivered via `CRANE_EVENT_FONT_FACE`:

1. **CSS Fonts Level 4 Matching:** Match requested `(family, weight 100–900, slant normal|italic|oblique)` to the closest registered face per CSS Fonts Level 4 weight-distance and slant fallback rules (case-insensitive family match).
2. **`font-display` Support:** Honor `auto`, `block`, `swap`, `fallback`, and `optional` (`FontDisplay` `0..4`).
3. **Size Cap & Format Validation (`FYRE-FONT-001` & `FYRE-FONT-002`):**
   - Enforce a hard **16 MiB (`16,777,216` bytes)** per-font download/payload cap (`FYRE-FONT-001` if exceeded, corrupt, missing, or non-SFNT).
   - Where the native platform font engine (`CoreText`, Android `Typeface`, `QFontDatabase`) requires raw SFNT containers (`.ttf`, `.otf`, `.ttc`) and receives un-decoded WOFF (`wOFF`) or WOFF2 (`wOF2`) bytes directly, the client MUST reject the container cleanly with **`FYRE-FONT-002`** (instructing Crane / server to decode WOFF/WOFF2 to SFNT first).
4. **Lifecycle Events & Off-UI Resource Hygiene:** Upon registering or failing a `<FontFace>` node, dispatch `InputEvent.CustomEvent` (`"load"` or `"error"`) on the originating node ID so page scripts can await font readiness. Font downloads and decoding MUST run off the UI/render thread reusing a shared HTTP session (never leaking per-request `URLSession` instances), and GPU/font atlas rebuilds (such as `ImFontAtlas`) MUST execute strictly outside locked render passes (§4.3).
5. **TUI Skip Rule (§1.3):** Terminal clients MAY skip OS font registration (as the host terminal emulator owns typography), while preserving font weight/style attributes (`bold`, `italic`, `dim`, `underline`) in cell styling.

### 10.2 Asynchronous Media (`FyreImageLoader` & `<AsyncImage>`)

1. **GUI Clients (`FyreImageLoader`):**
   - Bounded in-memory decoded image LRU cache + bounded disk cache (cleared on `handleMemoryPressure`).
   - Network fetches, disk cache I/O, and bitmap decoding MUST execute off the UI/render thread reusing a shared HTTP client/session (§4.3). Every GPU texture uploaded for `<AsyncImage>` MUST have deterministic eviction/destruction performed strictly outside locked render passes.
   - Safe pixel downsampling cap (RECOMMENDED: max **`4,096` px** longest edge on desktop/mobile, **`1,024` px** on watchOS/Wear OS/low-memory targets) using image-header metadata before full bitmap decode to prevent OOM image bombs.
   - URL sanitization via `SafeAttributes::sanitizeUrl()` (`http`/`https`, plus bounded `data:image/*` when explicitly enabled; rejects `javascript:` / `file:` with `FYRE-ATTR-001`).
   - `<AsyncImage src="...">` MUST support named template slots: `phase.empty` (loading), `phase.success` (loaded image), and `phase.failure` (error/fallback).
2. **TUI Clients:**
   - Render `<Image>` / `<AsyncImage>` using **Unicode half-block (`▀` / `▄`) truecolor ANSI cells** when `color-depth=truecolor` and pixel data is available, degrading cleanly to 256-color/ASCII art or `[alt]` text (and `phase.failure` slot) on monochrome or text-only terminals.

### 10.3 Declarative Animations & Reduced Motion

1. **System `reducedMotion` Synchronization:**
   - Clients MUST observe OS reduced-motion settings, mirror them into `ClientProfile` (`reduced-motion=true|false`) and `UserPreferences.reduced_motion`, and expose them to all animation views and scroll transitions.
2. **Reduced-Motion Suppression Contract:**
   - When `reducedMotion == true`, continuous/spring/keyframe/phase animations (`<PhaseAnimator>`, `<KeyframeAnimator>`, `<AnimatedBox>`, animated `scrollTo`/`scrollIntoView`, transition bounces) MUST either jump directly to their settled target state or cross-fade gently without parallax/scaling/bouncing motion.

### 10.4 WAI-ARIA Accessibility, Bidirectional Focus, Scroll & Live Geometry

#### 1. Mandatory 13-Attribute WAI-ARIA Mapping
Every client MUST parse and bridge all **13 standard WAI-ARIA attributes** from `FyreNode.attributes` onto the platform's native accessibility tree (`Accessibility` modifiers in SwiftUI, `Modifier.semantics` in Jetpack Compose, `QAccessible` / Qt Quick `Accessible` in Qt, and structured screen-reader / focus metadata in TUI):

| # | Attribute | Required Mapping |
|---|---|---|
| 1 | `role` | Semantic role (`button`, `link`, `heading`, `header`, `img`, `alert`, `status`, `search`, `tab`, `tablist`, `dialog`, `list`, `listitem`, `region`, `none`/`presentation`) |
| 2 | `aria-label` | Accessible label overriding or supplementing visual text |
| 3 | `aria-hint` / `aria-description` | Accessible usage hint / extended description |
| 4 | `aria-hidden` | `"true"` hides element and descendants from assistive technology |
| 5 | `aria-level` | Heading rank `1..6` (paired with `role="heading"`) |
| 6 | `aria-checked` | `"true"` \| `"false"` \| `"mixed"` toggle/checkbox state |
| 7 | `aria-selected` | `"true"` \| `"false"` selection trait (tabs, list rows, table rows) |
| 8 | `aria-expanded` | `"true"` \| `"false"` disclosure/accordion expansion trait |
| 9 | `aria-disabled` | `"true"` \| `"false"` disabled interaction trait |
| 10 | `aria-valuenow` | Current finite numeric range value |
| 11 | `aria-valuemin` | Minimum finite numeric range bound |
| 12 | `aria-valuemax` | Maximum finite numeric range bound |
| 13 | `aria-valuetext` | Human-readable formatted range value (e.g., `"75 percent"`) |
| *(+)* | `aria-live` | `"off"` \| `"polite"` \| `"assertive"` live-region announcements (`role="alert"` implies `assertive`; `role="status"` implies `polite`) |

#### 2. Bidirectional Programmatic Focus
- Incoming `RenderOp.SetFocus(nodeID?)` (`tag = 7`) MUST move native keyboard/accessibility focus to `nodeID` (or blur if `null`).
- Native user focus transitions (Tab, Shift-Tab, D-pad, tap on text input) MUST emit `InputEvent.Focus(nodeID?)` (`tag = 4`).
- Clients MUST guard synchronous focus hand-off between two inputs so an outgoing blur never overwrites an incoming focus target or causes infinite ping-pong loops.

#### 3. Scroll Metrics & Live `GeometrySnapshot` (`crane_geometry_*`)
- During layout/render passes, clients MUST update `crane_geometry_update_node`, `crane_geometry_update_scroll`, `crane_geometry_remove_node`, and `crane_geometry_update_viewport` with finite logical coordinates (pixels/points on GUI; cell coordinates on TUI) and notify the host via `notifyLayoutUpdated(tabID)`.
- Incoming `RenderOp.ScrollTo(nodeID, x, y, animated)` (`9`) and `RenderOp.ScrollIntoView(nodeID, anchor, animated)` (`10`) MUST scroll the target container smoothly (respecting `reducedMotion`) and publish updated `ScrollMetrics` back to `GeometrySnapshot`.

### 10.5 Native OS & Display Craft Contract

A Fyre client MUST feel genuinely native on its target OS and display hardware rather than like a generic canvas demo. Every GUI Desktop / Mobile conformance class client (and TUI where noted) MUST satisfy all three craft pillars:

#### 1. Desktop Window Chrome, Menus & Clean Quit Lifecycle
Desktop windowed clients (macOS, Linux, Windows — including GPUI, Slint, Iced, GTK 4, Qt 6, WinUI 3, Flutter, Dear ImGui, and SwiftUI macOS) MUST implement:
- **Live Window Titlebar:** Configure proper native window chrome (`TitlebarOptions.title` / OS window title) and update it dynamically whenever navigation commits a route `<title>` (falling back to the application display name).
- **Minimum Window Size (`window_min_size`):** Enforce a sensible minimum window size so sidebars, toolbars, forms, and dialogs never collapse or clip into unusable geometry.
- **Native macOS Menu Bar & Standard Shortcuts:** On macOS, desktop applications MUST install a standard native menu bar containing **`App`**, **`File`**, **`Edit`**, **`View`**, and **`History`** menus wired to standard shortcuts: **`⌘Q`** (Quit), **`⌘W`** (Close Window), **`⌘C`** (Copy), **`⌘X`** (Cut), **`⌘V`** (Paste), **`⌘A`** (Select All), **`⌘R`** (Reload), and **`⌘I`** (Toggle Source Inspector) — with equivalent platform-standard accelerators (`Ctrl+Q`/`Ctrl+W`/`Ctrl+C`/`Ctrl+X`/`Ctrl+V`/`Ctrl+A`/`Ctrl+R`/`Ctrl+I`) on Linux and Windows.
- **Clean Quit-on-Last-Window-Close:** Closing the last desktop window (or triggering Quit) MUST invoke `flushStorage()` and `shutdown()` cleanly, release native handles/threads, and terminate the process with **zero zombie processes** or hung background tasks.

#### 2. HiDPI / Retina Typography & Monospace Source Inspector
- **Crisp Scaled Vector/TTF Fonts:** GUI clients MUST render crisp vector/TTF/OTF system or bundled fonts rasterized at the display's true `DisplayFramebufferScale` / device pixel ratio (`scale_factor`).
- **Explicit Prohibition of Blurry 1x Bitmap Fonts:** Rendering 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults (such as an unscaled default Dear ImGui raster font atlas) on HiDPI / Retina displays is strictly **FORBIDDEN**.
- **True Monospace Font Family:** Source Inspectors (`VML`, `<dialect>.vss`, `tokens.vss`), code blocks, and diagnostic log views MUST load and render using a genuine monospace font family rather than falling back to proportional body text.

#### 3. Live Resize, Dual-Theme Contrast & Native Wheel Scrolling
- **Live OS Resize Synchronization (Non-Clobbering):** Every desktop/mobile/TUI client MUST attach a live OS window/terminal resize observer wired to BOTH `setViewport(tabID, metrics)` and `setClientProfile(profile)` (updating `width`, `height`, `scale`, `orientation`, size classes, or `cols`/`rows`). Handling a resize MUST preserve any explicit user-selected Light/Dark theme or preset override and MUST **NEVER** clobber user theme state back to defaults.
- **Live OS Light/Dark Sync & Mandatory Dual-Theme WCAG AA Contrast:**
  - Clients MUST observe live OS Light/Dark appearance changes and synchronize `setPreferences` + `setClientProfile` when following system appearance.
  - All UI surfaces, cards, inputs, labels, badges, and Source Inspector views MUST maintain **WCAG AA text contrast (`>= 4.5:1` normal text, `>= 3:1` large text and interactive control borders)** in **BOTH Light and Dark themes**.
  - Hardcoding light-only or dark-only hex colors (e.g., `#ffffff` cards or `#111827` text) on themed cards, containers, or body text is strictly **FORBIDDEN**; colors MUST resolve through semantic palette tokens or VSS `--*` custom properties responding to `@media (prefers-color-scheme: light | dark)`.
- **Working Native Mouse-Wheel & Trackpad Scrolling:** Every scrollable container (`<ScrollView>`, `<List>`, `<Table>`, long form views, and Source Inspector panes) MUST respond smoothly to native mouse-wheel and trackpad scroll gestures (plus SGR mouse wheel on TUI) and publish updated scroll offsets to `GeometrySnapshot`.

---

## 11. Diagnostics Taxonomy, DevTools, MCP & Release Hardening

### 11.1 Normative `FYRE-*` Diagnostic Catalog

Every conformant Fyre client MUST emit structured diagnostics (`FyreDiagnosticEvent`: `{ id, timestamp, severity, category, code, nodeSummary?, message, hint? }`) using the **22 canonical `FYRE-*` codes** below:

| Code | Severity | Category | Trigger Condition | Required Recovery Behavior |
|---|---|---|---|---|
| **`FYRE-TAG-001`** | `warning` | `tag` | Unregistered element tag name encountered in VML tree | Render child elements transparently inside neutral group; do NOT apply parent modifiers to unrelated children |
| **`FYRE-TAG-002`** | `warning` | `tag` | Unregistered tag name matches a registered tag ASCII case-insensitively (e.g., `<vstack>` vs `<VStack>`) | Same transparent child fallback + include canonical `"Did you mean <VStack>?"` hint |
| **`FYRE-TAG-003`** | `warning` | `tag` | Referenced `:slotName` template child missing, OR attempt to register a reserved lowercase envelope tag | Omit missing slot cleanly / reject reserved tag registration |
| **`FYRE-MOD-001`** | `warning` | `modifier` | Unknown / unrecognized modifier name in `style="..."` or VSS | Skip ONLY the unknown modifier statement; apply all valid remaining modifiers |
| **`FYRE-MOD-002`** | `warning` | `modifier` | Known modifier called with invalid argument count, type, or value (including invalid `attr(...)` arg) | Skip ONLY the invalid modifier call (after trying fallback overloads); keep valid modifiers |
| **`FYRE-MOD-003`** | `warning` | `modifier` | Context-specific modifier (`Text`/`Image`/`Shape`) placed after a generic `View` modifier within a single statement, or applied to an incompatible element type | Skip ONLY the out-of-context modifier statement without crashing |
| **`FYRE-MOD-004`** | `warning` | `modifier` | Modifier syntax error, disallowed host-language construct (`struct`/`func`/trailing `{}`), or DoS budget exceeded (`>32 KiB`, `>128` mods, `>64` depth, `>1024` AST nodes, `>32` issues) | Abort/cap offending parse cleanly; bypass LRU cache for oversized inputs |
| **`FYRE-ATTR-001`** | `warning` | `attribute` | Invalid/non-finite numeric attribute (`NaN`, `±Inf`), negative extent, inverted range (`min > max`), or forbidden URL scheme (`javascript:`, `vbscript:`, path traversal) | Substitute safe default / clamp range / drop unsafe URL cleanly |
| **`FYRE-VIEW-001`** | `error` | `view` | Custom or built-in view builder threw an exception or panicked | Catch at node boundary and substitute isolated empty/placeholder view; keep siblings intact |
| **`FYRE-VIEW-002`** | `warning` | `view` | Toolkit structural constraint exceeded (e.g., `>10` `<TableColumn>`s, `<TableRow>` with 0 columns, invalid inline `<Text>` child, excessive `<Text>` nesting) | Truncate/flatten/fallback gracefully without crashing |
| **`FYRE-EVT-001`** | `warning` | `event` | Custom event or `$binding` detail payload failed JSON validation (e.g., non-finite float or malformed JSON) | Drop malformed event cleanly; never emit corrupt JSON across wire |
| **`FYRE-EVT-002`** | `info` / `warning` | `event` | Interactive input event suppressed because node is disabled, stale/unmounted, or rendered inside a frozen navigation snapshot (`isFrozenSnapshot == true`) | Drop event cleanly without forwarding to engine host |
| **`FYRE-BRIDGE-001`** | `error` | `bridge` | `RenderCommit` sequence `== 0`, sequence gap/out-of-order commit, malformed `FYRE_WIRE_V1` frame, duplicate `NodeID`/DAG cycle, or out-of-bounds `style_table` index | Reject corrupt commit/op and automatically call `host.requestResync(tabID)` |
| **`FYRE-ENV-001`** | `warning` | `environment` | View or `ViewReference` rendered outside an active `FyreTabSession` / `FyreRenderContext` environment | No-op detached interaction safely without trapping |
| **`FYRE-NAV-001`** | `warning` | `navigation` | Navigation destination or modal sheet failed to mount within watchdog timeout | Log actionable layout/presenter collision hint; keep session responsive |
| **`FYRE-NAV-002`** | `warning` | `navigation` | Popped navigation destination remained mounted after `pop` / `popToRoot` | Reconcile navigation path and log presenter-hierarchy hint |
| **`FYRE-NAV-003`** | `warning` / `error` | `navigation` | Navigation load failure, rejected unsafe deep link, or corrupt/oversized `FyreRestorableSessionState` (`> 64 KiB`) | Display non-blocking Retry/Dismiss error banner (if `<body>` exists) or lifecycle `error` template; drop unsafe deep link / stale restore state |
| **`FYRE-LIFECYCLE-001`** | `warning` | `network` / `general` | Tier-2 per-origin `<head>` disk cache corrupted, oversized (`> 128 KiB`), schema mismatch, or I/O read/write failure | Discard corrupt cache entry and fall back seamlessly to Tier 3 (`bundled`) / Tier 4 (`builtIn`) |
| **`FYRE-FONT-001`** | `warning` | `media` | Font URL invalid/missing, download failed, payload `> 16 MiB`, or corrupt SFNT font descriptors | Emit `<FontFace>` `"error"` event; fall back to system font |
| **`FYRE-FONT-002`** | `warning` | `media` | Platform font engine received un-decoded WOFF/WOFF2 container bytes directly | Emit `<FontFace>` `"error"` event with hint to serve SFNT (`.ttf`/`.otf`/`.ttc`) or decode in Crane |
| **`FYRE-CONSOLE-001`** | `info`..`error` | `console` | JavaScript `console.*` / engine warning/error forwarded via `CRANE_EVENT_CONSOLE` | Route to structured diagnostics sink and DevTools console |
| **`FYRE-DEVTOOLS-001`** | `warning` | `general` | Embedded DevTools or MCP server failed to bind port or start | Keep application running normally; suggest ephemeral `port = 0` |

### 11.2 Deduplication Ring, Logging Sink & `stderr` Mirroring

To avoid flooding logs at 60–120 fps when a malformed node re-renders repeatedly:
1. **1,024-Key Deduplication Ring:** `FyreDiagnostics` MUST maintain a bounded FIFO deduplication ring of **1,024 keys** (keyed by `(code, nodeSummary, message)`), emitting each distinct diagnostic at most once until evicted or `resetDeduplication()` is called (e.g., on hot reload or between test cases).
2. **Severity & `stderr` Mirroring Defaults:**
   - **Debug builds:** `minimumSeverity = .warning`, `mirrorToStderr = true` (formatted line: `[Fyre WARNING][FYRE-TAG-002][tag] <vstack#12>: ...`).
   - **Release builds:** `minimumSeverity = .error`, `mirrorToStderr = false` (routed exclusively to platform structured logging: `os.Logger`, Android `Log`, Qt `qCWarning`, `tracing`, `slog`).
3. **Observer Hub:** Expose `addObserver(...)` / `removeObserver(token)` so host apps, DevTools, and conformance tests can assert exact diagnostic counts (including zero-diagnostic sweeps).

### 11.3 DevTools, MCP Server & Debug-Only Inspection Overlays

#### Wire Contract (`crane-mock` `v0.2.0` & Real Crane Alignment)

```c
/* crane_mock.h (v0.2.0) */
#define CRANE_QUERY_DEVTOOLS_INFO 15u

crane_mock_status crane_mock_host_start_devtools(
    crane_mock_host_t *host,
    crane_bytes_t options_wire,      /* FYRE_WIRE_V1 DevToolsOptions */
    crane_owned_bytes_t *out_info_wire /* FYRE_WIRE_V1 DevToolsInfo */
);
void crane_mock_host_stop_devtools(crane_mock_host_t *host);
```

- **JNI Binding:** `nativeHostStartDevtools` / `nativeHostStopDevtools`.
- **`FYRE_WIRE_V1` Layouts:**
  - `DevToolsOptions`: `bool enabled` · `str host` (default `"127.0.0.1"`) · `u16 port` (default `9222`, `0` = ephemeral) · `bool enable_mcp` · `u16 mcp_port` (`0` = ephemeral).
  - `DevToolsInfo`: `bool active` · `str inspector_url` · `str frontend_url` · `str mcp_url` · `u16 port`.
- **MCP Integration (Aligned with `crane_browser_start_mcp` in `include/crane.h`):**
  When `enable_mcp = true`, the embedded loopback Streamable HTTP / JSON-RPC MCP endpoint exposes Fyre inspection tools:
  - `fyre.getManifest` — Inspect active `DialectManifest`
  - `fyre.getTree` — Inspect active tab VML node tree
  - `fyre.getGeometry` — Inspect live `GeometrySnapshot` frames & scroll metrics
  - `fyre.getDiagnostics` — Inspect recent `FYRE-*` diagnostic events
  - `fyre.highlightNode` — Toggle visual highlight box on a `NodeID`
  - `fyre.invokeCapability` — Invoke a registered capability for testing/automation
  - `fyre.invokeFunction` — Invoke a registered `NativeFunction`
- **Debug-Only Visual Overlays:**
  Clients SHOULD ship **`FyreDiagnosticsOverlay`** (compact pill + expandable log drawer) and **`FyreNodeHighlightOverlay`** (bounding box + tag/size badge driven by `GeometrySnapshot` / `fyre.highlightNode`) compiled strictly under debug flags (`#if DEBUG`, `BuildConfig.DEBUG`, `NDEBUG` guards, Rust `cfg(debug_assertions)`, or explicit debug build tag).

### 11.4 Mandatory Release Hardening Gates

Before releasing or merging a Fyre client, **ALL FOUR** hardening gates MUST pass:

1. **Zero Compiler Warnings:** Build in strict mode (`SWIFT_TREAT_WARNINGS_AS_ERRORS` / strict Swift 6 concurrency; Kotlin `allWarningsAsErrors = true`; C++ `-Wall -Wextra -Werror`; Rust `RUSTFLAGS="-D warnings"`; Go `go vet ./...`).
2. **Zero Linter / Static Analysis Warnings:** Platform linters (`swiftlint` / Android Lint / `clang-tidy` / `cargo clippy --all-targets -- -D warnings` / `golangci-lint` or `staticcheck`) clean.
3. **Zero DEBUG / DevTools Symbol Leaks in Release Binaries:**
   - DevTools server listeners, MCP HTTP endpoints, `FyreDiagnosticsOverlay`, and `FyreNodeHighlightOverlay` MUST NOT be linked or active in production Release builds unless explicitly opted into by a developer-only flag.
   - Verify via `nm` / `strings` (Apple/C++/Rust/Go) or R8/ProGuard verification rules (Android) that debug-only DevTools overlays and localhost listener code are stripped in Release builds.
4. **Zero Privacy Framework / Permission Leaks:** Pass the Build-Time Privacy Isolation Audit Gate (§8.4) via `otool -L`, `aapt2 dump permissions`, or CMake/ldd verification.

---

## 12. Conformance Test Suite, Showcase Standard & Evolution Governance

### 12.1 Mandatory Conformance Test Categories

Every conformant Fyre client MUST ship an automated test suite covering all **11 mandatory categories**.

> [!IMPORTANT]
> **Prohibition of Hollow Conformance Tests:** Tests that only assert `node_count > 0`, `pixels > 1000` (or non-blank pixel counts), hidden/internal controller fields, or a single `reconcile()` pass are strictly **FORBIDDEN** as conformance evidence. Every client MUST prove real multi-frame interactive widget mutation, preserved native widget identity, non-zero rendered geometry bounds, and dual-theme visual fidelity (Category 11).

1. **`FYRE_WIRE_V1` & Bridge Parity:** Round-trip tests for all 13 `RenderOp`s, all 8 `ControlState`s, all 8 `InputEvent`s, all 7 Host Events, `UInt64.max` node IDs, IEEE-754 floats, `GeometrySnapshot` hit-testing, and RFC 9110 `Accept` parse/format.
2. **`DialectManifest` Boot Registration, Case Sensitivity & 1:1 Manifest Truth:** Round-trip `registerDialectManifest` + `CRANE_QUERY_DIALECT_MANIFEST (14)` + `crane_wire_to_json (6)`; verify pre-start custom views & modifiers appear in the boot manifest, rejection of all 8 lowercase reserved envelope tags (`vml`, `head`, `body`, `script`, `style`, `link`, `title`, `meta`) with `CRANE_MOCK_ERR_INVALID_ARGUMENT`, acceptance of PascalCase `<Link>` and `<Title>`, exact case lookup vs. O(1) case-insensitive suggestion (`FYRE-TAG-002`), manifest-driven `formAssociated` control-state inference, and **1:1 truth parity** confirming every advertised element and every modifier returning `true` from `crane_supports_probe_fn` genuinely renders/applies on the native toolkit (zero unimplemented stubs, zero parser↔renderer key drift, zero ghost modifiers — §3.4 & §6.4).
3. **Capability & `NativeFunction` Invocation Hooks:** End-to-end tests exercising `crane_mock_host_invoke_capability` and `crane_mock_host_invoke_native_function` through the host C ABI / JNI hook, verifying exact canonical dot-separated capability IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`, etc. — zero `file_picker`/`file-picker` drift), live OS/terminal I/O wiring (no `writer == nil` lying `[Copied!]` or `emit_to_stdout: false` in live mode), non-blocking execution off the UI thread, and unregistered capability/function error handling.
4. **2,000-Depth Iterative Stack Safety & DAG Rejection:** Construct, wire-encode, wire-decode, apply (`ResetDocument`), snapshot, and teardown a **2,000-deep** chain without stack overflow; verify intra-subtree duplicate IDs and shared-reference binary DAGs are rejected cleanly (`FYRE-BRIDGE-001`) in O(N).
5. **Adversarial VML & Modifier Fuzz Matrix:** Fuzz every registered modifier and `SafeAttributes` parser with `> 32 KiB` inputs, `> 128` chained modifiers, `> 64` nested parens, `> 1,024` AST nodes, `NaN`/`±Infinity`, inverted ranges, unbalanced quotes, `javascript:` URLs (including `<Link>` click enforcement via `SafeAttributes::sanitizeUrl()`), and disallowed host-language tokens (`struct`, `func`, trailing `{}`) — asserting **zero crashes** and expected `FYRE-MOD-*` / `FYRE-ATTR-001` diagnostics.
6. **VSS 1.0 Conformance:** External `text/<dialect>+vss` + `@import` `text/vss` + inline `<style>`, `@layer` precedence, `@media` live reactivity via `setClientProfile`, truthful `@supports` with real `crane_supports_probe_fn` signature probing (returning `false` for unimplemented/ghost modifiers), `&` nesting, `--*` inheritance & `var()` fallback, `attr()`, `reset;`, VSS §11 context partitioning (`FYRE-MOD-003`), and interned `style_table` diffs.
7. **4-Tier `<head>` Lifecycle & Per-Origin Disk Cache:** Verify Tier 1 → Tier 2 → Tier 3 → Tier 4 priority, **real VML/VSS rendering of Tiers 1–3 lifecycle templates** (asserting parsed `<head>` templates are actually rendered via the client's renderer rather than discarded for hardcoded fallback cards), SHA-256 async off-UI-thread disk persistence (`schemaVersion = 1`, `<= 128 KiB`, `<= 32` origins LRU), non-destructive merge when a page omits lifecycle templates, corrupt cache recovery (`FYRE-LIFECYCLE-001`), `overlay` vs `replace` preserving `FyreNodeStore`, `<Button action="retry|reload|back">`, `<Text context="...">`, and PWA offline-connected non-interference.
8. **Navigation, Modals, Dialogs & Deep Links:** Stack push/replace/pop/popToRoot, `goHistory` clamping (`±1024`), distinct `sheet` vs `fullScreenCover`, 16-entry LRU frozen back-stack snapshots + `FYRE-EVT-002` suppression, FIFO `pendingDialogs` matched by `requestID`, `<Link>` + deep-link path-traversal/scheme rejection, and 64 KiB `FyreRestorableSessionState` round-trip.
9. **16-Route Zero-Diagnostic Showcase Sweep:** Programmatically boot the full showcase controller, navigate through all 16 routes (except intentional resiliency triggers on `/resiliency`), render real frames across every route, and assert **0 unexpected `FYRE-*` warnings or errors** and non-empty rendered native trees with valid `GeometrySnapshot` frames.
10. **Concurrency, FFI Safety, Race & Resource Hygiene:** Run under the host ecosystem's race/memory verification tools (`go test -race ./...`, Swift 6 strict concurrency + leak assertions, AddressSanitizer / LeakSanitizer on C++/Rust/Zig, JVM/Android coroutine leak checks), verifying zero-unwind FFI/cgo/JNI callback trampolines (`catch_unwind` / `recover()`), read/write handle lifetime locks against concurrent `destroy()` UAF, GC-cycle callback teardown on `Close()`, off-UI-thread I/O (zero `runBlocking` on Main), and deterministic GPU texture / `CssProvider` / `ImFontAtlas` / `URLSession` cleanup.
11. **Real Multi-Frame Interactive UI Verification (MANDATORY — Anti-Hollow-Test Gate):** Drive the real native UI tree / frame loop across multiple interactive frames (NEVER asserting only `node_count > 0`, `pixels > 1000`, hidden controller fields, or a single `reconcile()` pass):
    - **Real UI Activation & Rendered Widget Mutation:** Simulate real UI activation/clicks on native controls (e.g., `/counter` increment/decrement, `/buttons` toggles) and assert the **rendered native widget text/state** mutated — NOT hidden controller or store internals alone.
    - **Multi-Character Typing, Cursor/IME & Native Widget Identity Preservation:** Simulate multi-character typing into text controls — including **Backspace**, **Enter**, mid-string cursor positioning, active IME composition, and host `RenderOp.SetControlState` echoes — and assert:
      1. Exact rendered native widget text,
      2. Preserved cursor/selection position and intact IME composition (zero cursor reset on matching echo, zero `EditControl` emitted on pure cursor movement),
      3. **Exact preserved native widget identity** (same native widget/object instance/handle) across incremental commits — proving **zero full-tree teardown** on keystrokes, focus changes, hover events, or Source Inspector tab switches, and zero `navigate()` / `ResetDocument` triggered by form edits, and
      4. Exact single-key consumption (zero `N×` ancestor bubbling duplication).
    - **Scroll, Tabs, Modal Reopen, Lifecycle & Live Resize Geometry:**
      - Exercise native mouse-wheel / trackpad scrolling on scrollable containers and assert scroll offset progression and updated `GeometrySnapshot` scroll metrics.
      - Exercise tab switching (including Source Inspector tabs without rebuilding the document tree).
      - Exercise modal/sheet/dialog **open → `Escape`/dismiss → reopen** cycles, proving durable two-way bindings never brick controls or popups after first dismissal (§4.4).
      - Exercise lifecycle overlay rendering (`launch`, `connecting`, `disconnected`, `error`) and interactive recovery (`retry`/`reload`/`back`).
      - Exercise **live OS window resize** wired to `setViewport()` + `setClientProfile()` (preserving user-selected Light/Dark theme) and assert `GeometrySnapshot` updates with **non-zero finite width/height bounds** (`width > 0 && height > 0`) for mounted interactive controls.
    - **Dual-Theme Visual Inspection:** Capture and visually inspect real rendered screenshots/frames in **BOTH Light and Dark themes**, verifying zero layout clipping, WCAG AA text contrast (`>= 4.5:1`), crisp HiDPI/Retina vector typography (zero 1x blurry bitmap fonts), and true monospace Source Inspector rendering (§10.5).

### 12.2 16-Route Showcase Standard, Tooling, Starter App & Branding

Every conformant Fyre client ships a **16-route interactive showcase** driven end-to-end by `crane-mock` (NEVER hardcoded mock views bypassing VML/VSS), paired with developer scripts and a minimal starter app:

#### Canonical 16-Route Showcase Matrix

| # | Canonical Route Path | Screen | Required End-to-End Demonstrations |
|---|---|---|---|
| 01 | `/counter` | **Counter & Overview** | Live interactive counter via `RenderOp` diffs, dialect & `crane-mock` version badge, quick architecture overview |
| 02 | `/device-native` *(Desktop: `/desktop-native`; TUI: `/terminal-native`)* | **Device-Native (`Accept`)** | Dynamic negotiated route inspecting live RFC 9110 `Accept: text/<dialect>+vml; ...`; renders tailored device/form-factor/theme presets live |
| 03 | `/vss` | **View Style Sheets (VSS 1.0)** | External `text/<dialect>+vss` + `@import /styles/tokens.vss` (`text/vss`) + inline `<style>`: `@layer`, `@media`, `@supports`, `&` nesting, `var()`, `attr()`, `reset;`, live incremental style diffs |
| 04 | `/typography` | **Typography & Fonts** | Text hierarchy, weights, truncation, rich inline spans/Markdown, remote `@font-face`/`<FontFace>` loading (or terminal styles on TUI) |
| 05 | `/buttons` *(or `/controls`)* | **Buttons, Menus & Actions** | Button styles/roles, menus, context actions, activation events, disabled/hover states |
| 06 | `/forms` | **Forms & Controls** | Bidirectional `TextField`/`TextInput`, `Toggle`/`Switch`, `Checkbox`, `Slider`, `Stepper`, `Picker`, `DatePicker`/`ColorPicker` syncing via `EditControl` (NEVER `navigate()` / `ResetDocument`) |
| 07 | `/indicators` | **Indicators & Feedback** | Progress bars, indeterminate spinners, gauges, badges, live status/alert regions |
| 08 | `/layout` | **Layout & Grids** | Stacks (`VStack`/`HStack` or `Column`/`Row`), grids, spacers, dividers, cards, responsive breakpoints, isolated nested layout scopes |
| 09 | `/collections` | **Lists, Tables & Collections** | Scrollable lists (with working mouse-wheel/trackpad scrolling), grouped sections, multi-column `Table`, selection, search/filter, dynamic insert/remove |
| 10 | `/graphics` *(TUI: `/charts`)* | **Graphics, Shapes & Charts** | Shapes (`Rectangle`, `RoundedRectangle`, `Circle`, `Capsule`), gradients, borders, shadows, or Braille `<Canvas>`/`<Sparkline>`/`<BarChart>` on TUI |
| 11 | `/animations` | **Motion & Animations** | Declarative springs, transitions, keyframe/phase loops (or tick-driven TUI animations) honoring `reducedMotion` |
| 12 | `/media` | **Images & Symbols** | Native icons/symbols, `<AsyncImage>` with `phase.empty`/`phase.success`/`phase.failure` slots (or half-block truecolor/ASCII fallback on TUI) |
| 13 | `/navigation` | **Navigation, Sheets & Dialogs** | Push/pop stack (`/navigation/detail-1`, `/navigation/detail-2`), `goBack`/`goForward`/`popToRoot`, distinct `sheet` vs `fullScreenCover` (verifying open → Escape/dismiss → reopen), `alert`/`confirm`/`prompt` |
| 14 | `/lifecycle` | **Lifecycle Templates & Offline** | Live triggers for `launch`, `connecting`, `disconnected`, `error` genuinely rendered from `<head>` VML templates across `overlay` & `replace`, offline-cached vs uncached routes, `action="retry\|reload\|back"`, `context="..."` |
| 15 | `/resiliency` | **Resiliency & Diagnostics Lab** | Intentional unknown tags (`FYRE-TAG-001`), casing typos (`FYRE-TAG-002`), malformed modifiers (`FYRE-MOD-001..004`), `NaN`/unsafe URL (`FYRE-ATTR-001`), throwing view (`FYRE-VIEW-001`), WAI-ARIA & focus tests + live diagnostic feed |
| 16 | `/benchmark` | **Benchmark & Diff Stress** | Rapid incremental `RenderOp` diff burst (100–500 nodes) reporting live commit-to-frame latency |

#### Required Shell Chrome, Native Craft, Tooling, Starter App & Branding
1. **3-Tab Syntax-Highlighted Source Inspector + Real Clipboard Copy:** Toggleable pane/drawer displaying the active route's live **VML**, **`<dialect>.vss`**, and **`tokens.vss`** in a **true monospace font family** with syntax highlighting, working mouse-wheel/trackpad scrolling, tab switching that **never tears down the document widget tree**, and a one-click Copy button wired to **live `fyre.clipboard` OS/terminal I/O** (§8.1).
2. **Native Desktop Chrome, HiDPI Fonts & Dual-Theme Craft (§10.5):**
   - Desktop showcase apps MUST set a live window titlebar (`TitlebarOptions.title` / OS window title updated on route navigation), enforce `window_min_size`, install the native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), and quit cleanly on last window close (`flushStorage()` + `shutdown()`, zero zombie processes).
   - GUI showcase apps MUST use crisp HiDPI/Retina vector/TTF typography scaled for `DisplayFramebufferScale` / device pixel ratio (zero 1x blurry bitmap fonts), maintain WCAG AA contrast in **BOTH Light and Dark themes** (zero hardcoded light/dark hex colors on themed cards or text), sync live OS window resize without clobbering user-selected Light/Dark theme, and support mouse-wheel/trackpad scrolling on every scrollable container.
3. **Direct Route Deep-Link CLI (`--route /path`):** Showcase binaries MUST accept `--route /path` (and `--route=/path`) for instant launch and automated visual inspection of any screen (including dual-theme Light/Dark captures).
4. **Standard Scripts (`scripts/`):**
   - `scripts/sync-crane-mock.sh` — Syncs compiled `libcrane_mock` / `CraneMock.xcframework` from sibling `../crane-mock/dist/` or GitHub Releases.
   - `scripts/run-showcase.sh` — One-command build, test, and device/route launcher.
   - `scripts/benchmark.sh` — Reproducible headless Release benchmark reporting modifier cold-parse (µs), LRU hit (µs), commit apply (µs), and 2,000-depth wire round-trip timings.
5. **Minimal Starter App (`Example/FyreStarter`, `examples/fyre_starter.rs`, or `examples/fyre-starter`):** A clean, self-contained ~50–150 line starter app demonstrating `FyreEngine` boot, custom view/modifier registration, and mounting a live `FyreView` without pulling in showcase bloat or opt-in privacy modules.
6. **Brand Identity (`fyre-project/fyre-brand`):**
   - `README.md` MUST display the adaptive dark/light `<picture>` Fyre lockup header.
   - Native app icons, window icons, and TV banners MUST derive from the canonical **Faceted Glass Planes** mark in `fyre-project/fyre-brand`.

### 12.3 Living Specification Evolution Governance

This specification is governed as a **Living Specification** under Semantic Versioning (`MAJOR.MINOR.PATCH`) so Fyre clients can push new native capabilities forward without fragmenting the ecosystem:

1. **Versioning Policy:**
   - **`PATCH` (`1.0.x`):** Editorial clarifications, errata, expanded cross-language examples, and updated conformance matrices with zero normative changes.
   - **`MINOR` (`1.x.0`):** Backward-compatible additive changes — new optional `fyre.*` capability IDs, new optional `Accept` parameters, new `FYRE-*` diagnostic codes, new additive `ElementDefinitionSpec` metadata fields (gated by wire version or optional trailing fields), or new Conformance Classes.
   - **`MAJOR` (`2.0.0`):** Breaking changes to `FYRE_WIRE_V1` binary layout, `DialectManifest` schema, `RenderOp` / `InputEvent` tags, or mandatory core requirements.
2. **Proposal & Cross-Client Evolution Process:**
   - Any Fyre client proposing a new cross-platform capability, `RenderOp`, `ControlState`, or `FYRE-*` diagnostic code submits a PR updating:
     1. `crane-mock` (C ABI / JNI + `FYRE_WIRE_V1` + Zig unit tests) and, where applicable, `crane`,
     2. `client-spec/SPEC.md` (normative contract + Unsupported-Feature Skip applicability), and
     3. `client-spec/skills/create-fyre-client/` (keeping the interactive client generator skill synchronized).
   - Reference clients adopt additive `MINOR` features progressively; any client whose platform genuinely lacks the underlying primitive records an explicit skip in its Conformance Matrix (§1.4 / §8.3) rather than stubbing silently.

---

**End of Specification**
