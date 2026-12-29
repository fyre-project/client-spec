# Fyre Native Client Specification

**Version:** 2.0.0  
**Status:** Living Normative Specification (supersedes `SPEC.md` v1.2.0)  
**Media Types:** `text/<dialect>+vml` · `text/<dialect>+vss` · `text/vss`  
**Wire Protocol:** `FYRE_WIRE_V2` (`0x46595202`, on-wire little-endian bytes `02 52 59 46`) · `crane-mock` C ABI  
**Companion Specifications:** [View Markup Language (VML) 2.2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) · [View Style Sheets (VSS) 1.2.0](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md) · [Crane Mock C ABI (`crane_mock.h`)](https://github.com/fyre-project/crane-mock/blob/main/include/crane_mock.h) · [Crane Platform Protocol](https://github.com/crane-casa/crane)

---

## Abstract

A **Fyre Native Client** is a thin, idiomatic native UI rendering runtime that connects the **[Crane](https://github.com/crane-casa/crane)** web engine (or the shared Zig **[`crane-mock`](https://github.com/fyre-project/crane-mock)** core engine during development, testing, and showcase execution) to a real native UI toolkit — such as SwiftUI, Jetpack Compose, Qt 6 Quick, GTK 4, Iced, GPUI, Dear ImGui, LVGL, Ratatui, Bubble Tea, WinUI 3, Slint, or Flutter.

Whereas [VML](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) defines the document markup and [VSS](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md) defines the stylesheet cascade, **this specification defines the complete engineering contract of the native client itself**:

1. How a client boots, registers its truthful native UI vocabulary as first-class **Custom Elements** in Crane (frozen at `engine.start()` via `DialectManifest`), and negotiates device profiles over RFC 9110 `Accept`.
2. How the `fyre-bridge` layer exchanges strictly **unidirectional** atomic `RenderCommit` batches (downward), DOM `FyreInputEvent`s (`0..7`, upward — two-way client-side data binding is **FORBIDDEN**), and live `GeometrySnapshot` measurements over `FYRE_WIRE_V2` with zero-unwind FFI safety, non-blocking UI threads, deterministic resource hygiene, and in-place incremental widget reconciliation with `edit_revision` editing preservation.
3. How the client separates engine-owned VML/VSS parsing from truthful native modifier execution (`@supports`), custom view/modifier/function extensibility, and live **privacy-isolated opt-in capability modules** adhering to locked canonical JSON schemas.
4. How navigation stacks, covered pages, modal dialogs, canonical-origin-partitioned 4-tier `<head>` offline lifecycle templates, pre-decode-bounded media/fonts, 10k-row virtualized collections, native OS/HiDPI display craft, standard WAI-ARIA accessibility, 28-code `FYRE-*` diagnostics, hardened loopback/Bearer/Origin DevTools/MCP, release hardening gates, and multi-frame interactive conformance tests (`fyre-tck`) + a first-class showcase application guarantee uniform quality across every platform family from Apple Vision Pro to embedded kiosks and monochrome SSH terminals.

### Document Status & Conformance Keywords

This document is a **Living Specification** evolved alongside Fyre reference clients and Crane (see [§12.3 How This Spec Changes](#123-how-this-spec-changes)).

The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `NOT RECOMMENDED`, `MAY`, and `OPTIONAL` in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174).

---

## Table of Contents

1. [Architecture, Layering & Conformance Profiles](#1-architecture-layering--conformance-profiles)
   - [1.1 Four-Layer Client Architecture](#11-four-layer-client-architecture)
   - [1.2 Conformance Classes](#12-conformance-classes)
   - [1.3 Unsupported-Feature Skip Rule & Graceful Degradation](#13-unsupported-feature-skip-rule--graceful-degradation)
   - [1.4 The Clients](#14-the-clients)
2. [Dialect Normalization, Media Types & RFC 9110 Content Negotiation](#2-dialect-normalization-media-types--rfc-9110-content-negotiation)
   - [2.1 Single-Token Dialect Normalization](#21-single-token-dialect-normalization)
   - [2.2 The Client Profile](#22-the-client-profile)
   - [2.3 Live Runtime Environment Synchronization](#23-live-runtime-environment-synchronization)
3. [Boot-Time Crane Registration & Custom Element Protocol](#3-boot-time-crane-registration--custom-element-protocol)
   - [3.1 Process, Browser & Dialect Boot Sequence](#31-process-browser--dialect-boot-sequence)
   - [3.2 Content-Type Classification & VML Parsing in Crane](#32-content-type-classification--vml-parsing-in-crane)
   - [3.3 Dialect-Scoped `CustomElementRegistry` Semantics](#33-dialect-scoped-customelementregistry-semantics)
   - [3.4 Normative `DialectManifest` Schema, C ABI & `FYRE_WIRE_V2` Binary Format](#34-normative-dialectmanifest-schema-c-abi--fyre_wire_v2-binary-format)
   - [3.5 Boot-Time Immutability vs. Runtime Capability Availability](#35-boot-time-immutability-vs-runtime-capability-availability)
   - [3.6 Layout & Geometry Coupling (`platform-protocol.md` §6.9)](#36-layout--geometry-coupling-platform-protocolmd-69)
4. [Engine, Session, Tree Store & Wire Bridge API](#4-engine-session-tree-store--wire-bridge-api)
   - [4.1 Core Runtime Object Contracts](#41-core-runtime-object-contracts)
   - [4.2 Normative Wire Enumerations & Payloads (`FYRE_WIRE_V2`)](#42-normative-wire-enumerations--payloads-fyre_wire_v2)
   - [4.3 Threading, Locking, FFI & Resource Safety Invariants](#43-threading-locking-ffi--resource-safety-invariants)
   - [4.4 Atomic Commits, Incremental Reconciliation, Stack Safety, Memory Pressure & Application Lifecycle](#44-atomic-commits-incremental-reconciliation-stack-safety-memory-pressure--application-lifecycle)
   - [4.5 Forms](#45-forms)
5. [VML Client-Side Parsing, Sanitization & Responsibility Boundary](#5-vml-client-side-parsing-sanitization--responsibility-boundary)
   - [5.1 Crane Core vs. Native Client Parsing Boundary](#51-crane-core-vs-native-client-parsing-boundary)
   - [5.2 Cold-Start `<head>` Envelope Extraction](#52-cold-start-head-envelope-extraction)
   - [5.3 `SafeAttributes` Sanitization Contract](#53-safeattributes-sanitization-contract)
   - [5.4 Case-Sensitive Tag Lookup, Fault Isolation & Covered Pages](#54-case-sensitive-tag-lookup-fault-isolation--covered-pages)
   - [5.5 Passwords](#55-passwords)
6. [VSS Dialect Parsing, Modifier Engine & `@supports` Contract](#6-vss-dialect-parsing-modifier-engine--supports-contract)
   - [6.1 Crane VSS Core vs. Native Dialect `ModifierParser` Boundary](#61-crane-vss-core-vs-native-dialect-modifierparser-boundary)
   - [6.2 Lexer/Parser Architecture, LRU Cache & Security Budgets](#62-lexerparser-architecture-lru-cache--security-budgets)
   - [6.3 Value Resolution (`SyntaxConvertible`) & VSS §11 Partitioning](#63-value-resolution-syntaxconvertible--vss-11-partitioning)
   - [6.4 Lock-Free `@supports` Probe Callback & Memoization](#64-lock-free-supports-probe-callback--memoization)
7. [Client Extensibility APIs (Custom Views, Modifiers, Styles & JS Bindings)](#7-client-extensibility-apis-custom-views-modifiers-styles--js-bindings)
   - [7.1 Custom Views & Elements](#71-custom-views--elements)
   - [7.2 Custom Modifiers](#72-custom-modifiers)
   - [7.3 Custom Stylesheets & Token Overlays](#73-custom-stylesheets--token-overlays)
   - [7.4 Strict Unidirectional Data Flow, `attr()`, `CustomEvent` & `NativeFunction`](#74-strict-unidirectional-data-flow-attr-customevent--nativefunction)
8. [Client Capabilities & Privacy-Isolated Module Architecture](#8-client-capabilities--privacy-isolated-module-architecture)
   - [8.1 Capability Registry & Host Invocation Bridge](#81-capability-registry--host-invocation-bridge)
   - [8.2 Standard Capability IDs, Canonical JSON Schemas & Resource Fetchers](#82-standard-capability-ids-canonical-json-schemas--resource-fetchers)
   - [8.3 Reference Client Capability Support Matrix](#83-reference-client-capability-support-matrix)
   - [8.4 Mandatory Build-Time Privacy Isolation Audit Gate](#84-mandatory-build-time-privacy-isolation-audit-gate)
9. [Navigation, History, Modals, Dialogs & 4-Tier Lifecycle / PWA Offline](#9-navigation-history-modals-dialogs--4-tier-lifecycle--pwa-offline)
   - [9.1 `NavigationCoordinator`, History & Covered Pages](#91-navigationcoordinator-history--covered-pages)
   - [9.2 Modal Presentations & FIFO Dialogs](#92-modal-presentations--fifo-dialogs)
   - [9.3 4-Tier `<head>` Lifecycle Template Cascade & Per-Origin Disk Cache](#93-4-tier-head-lifecycle-template-cascade--per-origin-disk-cache)
   - [9.4 PWA-Aware Connectivity, Reachability & Zero-JS Offline Actions](#94-pwa-aware-connectivity-reachability--zero-js-offline-actions)
   - [9.5 Leaving a Page](#95-leaving-a-page)
   - [9.6 Files From a Server](#96-files-from-a-server)
10. [Media, Remote Fonts, Animations, Accessibility, Focus, Scroll & Geometry](#10-media-remote-fonts-animations-accessibility-focus-scroll--geometry)
    - [10.1 Remote Web Fonts (`FyreFontRegistry`)](#101-remote-web-fonts-fyrefontregistry)
    - [10.2 Asynchronous Media (`FyreImageLoader` & `<AsyncImage>`)](#102-asynchronous-media-fyreimageloader--asyncimage)
    - [10.3 Declarative Animations & Reduced Motion](#103-declarative-animations--reduced-motion)
    - [10.4 WAI-ARIA Accessibility, Focus Sync, Scroll & Live Geometry](#104-wai-aria-accessibility-focus-sync-scroll--live-geometry)
    - [10.5 Native OS & Display Craft Contract](#105-native-os--display-craft-contract)
11. [Diagnostics Taxonomy, DevTools, MCP & Release Hardening](#11-diagnostics-taxonomy-devtools-mcp--release-hardening)
    - [11.1 Normative `FYRE-*` Diagnostic Catalog](#111-normative-fyre--diagnostic-catalog)
    - [11.2 Deduplication Ring, Logging Sink & `stderr` Mirroring](#112-deduplication-ring-logging-sink--stderr-mirroring)
    - [11.3 DevTools, MCP Server & Debug-Only Inspection Overlays](#113-devtools-mcp-server--debug-only-inspection-overlays)
    - [11.4 Mandatory Release Hardening Gates](#114-mandatory-release-hardening-gates)
12. [Conformance Test Suite, Showcase Standard & Evolution Governance](#12-conformance-test-suite-showcase-standard--evolution-governance)
    - [12.1 Mandatory Conformance Test Categories](#121-mandatory-conformance-test-categories)
    - [12.2 Showcase Application Standard, Tooling, Starter App & Branding](#122-showcase-application-standard-tooling-starter-app--branding)
    - [12.3 How This Spec Changes](#123-how-this-spec-changes)

---

## 1. Architecture, Layering & Conformance Profiles

### 1.1 Four-Layer Client Architecture

Every conformant Fyre client MUST organize its codebase and package/target graph into **four strictly separated layers** so that the browser engine can be swapped (from `crane-mock` to real Crane) without modifying upper runtime layers, and so that privacy-sensitive OS frameworks are never pulled into applications that do not opt in:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 4: Showcase & Developer Tooling                                        │
│   `fyre-showcase-kit` · Showcase App · `Example/FyreStarter` · `scripts/`    │
│   • Realistic interactive VML + VSS showcase app (live theme switching)      │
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
│ Layer 1: Bridge Adapter (`fyre-bridge` / `fyre-bridge-rs` / `fyre-bridge-cpp`)│
│   • Idiomatic `FyreEngineHost` interface, and the values that cross it,      │
│     such as `RenderCommit` and `GeometrySnapshot`: links NO engine           │
│   • One module for each engine (`crane-mock` or real `crane`), which the     │
│     application chooses: thin FFI/JNI/cgo binding and lossless iterative     │
│     `FYRE_WIRE_V2` encoder/decoder (verified via fyre-tck)                   │
│   • ZERO hand-written VML parsers, VSS Core cascades, or mock hosts          │
└──────────────────────────────────────────────────────────────────────────────┘
```

> **Shared Layer-1 Bridges & Compatibility Kit:** Rust clients (`fyre-gtk`, `fyre-iced`, `fyre-gpui`, `fyre-ratatui`, and new Rust clients) SHOULD reuse the shared **`fyre-bridge-rs`** crate; C/C++ clients (`fyre-qt`, `fyre-dear-imgui`, `fyre-lvgl`, and new C++ clients) SHOULD reuse **`fyre-bridge-cpp`**. All clients validate wire codecs, fuzz matrices, and conformance vectors against the shared **`fyre-tck`** Technology Compatibility Kit.

Layer dependency direction MUST be strictly acyclic:
- **Layer 1 (`fyre-bridge`)** has two parts. The interface depends ONLY on the standard library of the host language. The module of an engine depends on the interface and on the binary of that engine (`libcrane_mock` / `CraneMock.xcframework` / `libcrane`). Layers 2 and 3 MUST depend on the interface alone, so an application links only the engine that it uses.
- **Layer 2 (`fyre-<dialect>`)** depends on Layer 1 and the target UI toolkit. Layer 2 MUST NOT depend on Layer 3 or Layer 4.
- **Layer 3 (`fyre-location`, `fyre-motion`, `fyre-notifications`, ...)** depends on Layer 1 (capability protocols/interfaces) and OS privacy frameworks (`CoreLocation`, `CoreMotion`, `UserNotifications`, Android `FusedLocationProviderClient` / `SensorManager` / `NotificationManagerCompat`, Qt Positioning / Sensors / DBus).
- **Layer 4 (`fyre-showcase-kit`, showcase executable, `Example/FyreStarter`)** depends on Layer 2 (and MAY optionally depend on Layer 3 for showcase demos if isolated from the core library target).

### 1.2 Conformance Classes

Fyre clients declare one or more **Conformance Classes** corresponding to their physical device families and toolkit capabilities:

| Conformance Class | Representative Targets | Primary Input Modalities | Visual / Media Characteristics |
|---|---|---|---|
| **GUI Mobile / Desktop** | `ios`, `ipados`, `macos`, `android`, `omarchy`, `linux`, `windows` | Touch, pointer/mouse, trackpad, scroll wheel, keyboard shortcuts | Full vector graphics, remote TTF/OTF fonts, async bitmap decoding (`<= 4096×4096`), native sheets/dialogs, 10k-row virtualized collections, multi-window (desktop/tablet) |
| **Spatial / XR** | `visionos`, `android-xr` | Gaze, indirect/direct pinch, hand tracking, pointer | Spatial volumes (`spatial=window\|volume\|immersive`), 3D scenes (`<RealityView>`, `<Model3D>`), glass materials, depth ornaments |
| **TV / Wearable** | `tvos`, `watchos`, `android-tv`, `wear-os` | 10-foot D-pad focus engine, Siri Remote, rotary crown/bezel, compact touch | Focus-first navigation rings (TV), single-window constraint (no multi-window popups), compact vertical stacks (watch), no arbitrary file picker |
| **Embedded / Kiosk / Automotive** | `embedded`, `kiosk`, `automotive`, `watch`, `desktop-sim` | Capacitive touch, rotary encoder, hardware keypad, pointer (`desktop-sim`) | Bounded framebuffer / display-list rendering (`lvgl`), `<= 1024×1024` low-memory image caps, deterministic RAM budgets, single-surface navigation |
| **TUI / Terminal** | `terminal` *(narrow panes, SSH 256-color, monochrome)* | Keyboard (`Tab`, arrows, shortcuts), optional SGR mouse click & scroll wheel | Character-cell grid (`cols` × `rows`), ANSI/256/truecolor degradation, 10k-row virtualized lists/tables, Braille/Unicode block graphics, OSC 52/9/99 terminal escape capabilities |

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
   - Boot-time frozen `DialectManifest` registration (9 exact lowercase reserved envelope tags) & exact case-preserving tag lookup (§3)
   - Strictly **unidirectional data flow** (one-way downward `RenderCommit` & `attr()` reads; upward DOM events only — two-way client-side data binding is **FORBIDDEN**), all 14 `RenderOp`s, all 8 `FyreInputEvent`s (`0..7`), all 10 `ControlState` schemas, atomic commit sequencing, iterative 2,000-depth stack safety, commit-wide 500k-node / pre-allocation / strict-UTF-8 wire decoding, in-place incremental widget reconciliation with `edit_revision` cursor/IME preservation, durable unidirectional property sync, zero-unwind FFI safety, and non-blocking UI threads (§4)
   - `<WebForm>`, and what a client does for a form (§4.5)
   - `SafeAttributes` sanitization (`FYRE-ATTR-001`, including strict per-context URL allowlists & `<Link>` validation) and view fault isolation (`FYRE-VIEW-001`) (§5)
   - Bounded, LRU-cached native `ModifierParser` + truthful lock-free `@supports` probe callback (§6)
   - Extensibility APIs for custom views, custom modifiers, custom stylesheets, one-way `attr()`, `CustomEvent`, and `NativeFunction` (§7)
   - Live capability registry using canonical `fyre.*` IDs and locked canonical JSON schemas wired to real OS/terminal I/O and the host invocation hook (§8)
   - `NavigationCoordinator`, history traversal, dialogs, and genuinely rendered 4-tier `<head>` lifecycle templates strictly partitioned by canonical origin (`scheme://host[:port]`) with async disk cache (§9)
   - Standard WAI-ARIA metadata preservation (no invented attributes), focus sync, scroll metrics, live `GeometrySnapshot` updates, 10k-row virtualized collections (desktop/mobile/TUI), and Native OS & Display Craft standards (§10)
   - Structured `FYRE-*` diagnostics + hardened loopback/Bearer/Origin DevTools/MCP bridge (stripped in Release) + Release hardening gates (§11)
   - 11-category conformance test suite (`fyre-tck`, including multi-frame interactive UI verification) + showcase application + starter app (§12)

### 1.4 The Clients

Only `fyre-swiftui` is being developed for now, together with this spec and `crane-mock` (§12.3). It shows what is possible. Where this spec leaves a question open, what `fyre-swiftui` does is the answer until the spec has a rule. Report every such gap, so that it gets one.

The other clients wait. They follow this spec as it was in [version 1.2.0](https://github.com/fyre-project/client-spec/blob/v1.2.0/SPEC.md).

| Client | Language / Toolkit | Dialect | Conformance Classes | Bridge Binding | Opt-In Privacy Modules |
|---|---|---|---|---|---|
| **`fyre-swiftui`** | Swift 6 / SwiftUI | `swiftui` | GUI Mobile/Desktop, Spatial/XR, TV, Wearable | `CraneMock.xcframework` (Swift C-interop) | `FyreLocation`, `FyreMotion`, `FyreNotifications` |
| **`fyre-jetpack`** | Kotlin / Jetpack Compose | `jetpack` | GUI Mobile/Desktop, Spatial/XR, TV, Wearable | Pure-Zig JNI (`libcrane_mock.so` / `.dylib`) | `:fyre-location`, `:fyre-motion`, `:fyre-notifications` |
| **`fyre-qt`** | C++20 / Qt 6 Quick QML | `qt` | GUI Desktop / Embedded | Static `libcrane_mock.a` (`fyre-bridge-cpp`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-gtk`** | Rust / GTK 4 + Libadwaita | `gtk` | GUI Desktop (GNOME / Wayland / Linux / macOS / Windows) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-iced`** | Rust / Iced | `iced` | GUI GPU Desktop (macOS / Linux / Windows) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-gpui`** | Rust / GPUI | `gpui` | GUI GPU Desktop (macOS / Linux / Windows) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-dear-imgui`** | C++20 / Dear ImGui | `dear-imgui` | GUI GPU Desktop / Tools (macOS / Linux / Windows) | Static `libcrane_mock.a` (`fyre-bridge-cpp`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-lvgl`** | C / C++ / LVGL | `lvgl` | Embedded / Kiosk / Automotive / Watch / Desktop-Sim | Static `libcrane_mock.a` (`fyre-bridge-cpp`) | Target-scoped opt-in drivers |
| **`fyre-rune`** | Rust / Rune | `rune` | GUI GPU Desktop (macOS / Linux / Windows) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| **`fyre-skald`** | Odin / Skald | `skald` | GUI GPU Desktop (macOS / Linux / Windows) | Static `libcrane_mock.a` (Odin `foreign import`) | `location`, `motion`, `notifications` |
| **`fyre-ratatui`** | Rust / Ratatui + Crossterm | `ratatui` | TUI / Terminal (Truecolor, Narrow, SSH 256, Mono) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | N/A (terminal escape-sequence capabilities) |
| **`fyre-bubbletea`** | Go / Bubble Tea v2 + Lip Gloss v2 | `bubbletea` | TUI / Terminal (Truecolor, Narrow, SSH 256, Mono) | Static `libcrane_mock.a` (`cgo`) | N/A (terminal escape-sequence capabilities) |

---

## 2. Dialect Normalization, Media Types & RFC 9110 Content Negotiation

### 2.1 Single-Token Dialect Normalization

Every Fyre client MUST normalize under **one single lowercase `<dialect>` token** matching `^[a-z][a-z0-9-]*$`. Clients MUST NOT mix ecosystem names and view-toolkit names (for example, Android uses `jetpack` uniformly across every artifact and never mixes `jetpack` with `compose`).

| Artifact | Canonical Form | Valid Example (`winui3`) |
|---|---|---|
| Repository & Core Package | `fyre-<dialect>` | `fyre-winui3` |
| VML Media Type (RFC 6838 / 6839) | `text/<dialect>+vml` | `text/winui3+vml` |
| Legacy VML Alias (MUST accept on parse) | `application/<dialect>+vml` | `application/winui3+vml` |
| VML Doctype Preamble | `<!doctype <dialect>+vml>` | `<!doctype winui3+vml>` |
| Dialect VSS Media Type | `text/<dialect>+vss` | `text/winui3+vss` |
| Shared Dialect-Agnostic Token Sheet | `text/vss` | `text/vss` |
| `DialectManifest.dialect` / Capability ID | `"<dialect>"` | `"winui3"` |

When parsing incoming `Accept` or `Content-Type` headers, both Crane and client bridges MUST treat `application/<dialect>+vml` as an alias for `text/<dialect>+vml` (VML §4.1), while ALWAYS emitting `text/<dialect>+vml` in outbound requests.

### 2.2 The Client Profile

[VML, Section 4.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#42-the-client-profile) lists the parameters of the profile, their values, and the servers that get them. This is what it means for a client:

1. Each window has a `FyreClientProfile` with every parameter that the platform knows. The client gives it to the engine (§2.3). The engine writes the `Accept` header of every request, with all of the profile for the app's own sites (§9.1) and with the short form for every other server.
2. A client that loads something by itself, such as an image, MUST follow the same rule. `crane_accept_format` writes a profile as a header and quotes its values.
3. `color-scheme` is the one that the user has chosen, in the system or in the app, `light` or `dark`. `system` MUST NOT be sent. What a page asks for, such as with `preferredColorScheme`, MUST NOT count, also if the window shows it: as long as a page asks, the client keeps the value that the window had before, and takes a new one only when the user changes it.

### 2.3 Live Runtime Environment Synchronization

Whenever any runtime-mutable OS, window, terminal, or accessibility property changes (window resize, orientation change, dark mode toggle, Dynamic Type change, safe-area/keyboard inset change, desktop theme switch, or tab foreground/background transition), the client MUST push the update to the engine host without forcing a full page reload:

1. **`setClientProfile(tabID, profile)`** — Says what the window of the tab looks like now: color scheme, contrast, reduced motion, size classes and every other parameter of §2.2. The engine evaluates `prefers-color-scheme`, `prefers-reduced-motion`, `prefers-contrast` and all other media queries of the tab with it, and sends it in the `Accept` header of the tab's requests. Nothing else sets these values. Two windows can differ, so a client MUST send each tab the profile of its own window. With tab `0` it sets the default for tabs that are opened later.
2. **`setViewport(tabID, viewportMetrics)`** — Updates `{ width, height, scale_factor, refresh_rate_hz }` for CSSOM View, `ResizeObserver`, and `width`/`height` media queries.
3. **`setCSSEnv(tabID, cssEnv)`** — Updates physical CSS Environment Variables Level 1 insets `{ safe_area_top, safe_area_right, safe_area_bottom, safe_area_left, keyboard_height }` (RTL-safe; advancing Crane's `cssEnvironmentRevision`). `keyboard_height` is the height of the part of the page's own area that the keyboard covers, and 0 if it covers none of it.
4. **`setVisibility(tabID, visible)`** — Updates document system visibility (`document.visibilityState` / `visibilitychange`). As in a browser, a page is hidden while nobody can see it: the app is in the background, its window is minimized, or other windows cover all of it. If another window only has the focus, the page is still visible. The page is also hidden when the app ends (§4.4, item 8).

> **Non-Clobbering Resize Invariant (§10.5):** Pushing live OS resize updates (`setViewport` + `setClientProfile`) MUST preserve any active user-selected Light/Dark theme override rather than resetting `color-scheme` back to system/default values.

---

## 3. Boot-Time Crane Registration & Custom Element Protocol

This section specifies the exact, normative protocol by which a Fyre native client registers its UI dialect and native view vocabulary with **Crane** (and `crane-mock`) at boot time — turning every built-in and custom native view into a first-class, case-preserving **Custom Element** in Crane's DOM and JavaScript runtime.

### 3.1 Process, Browser & Dialect Boot Sequence

A Fyre client MUST register its `DialectManifest` **after** creating the Crane `Browser` / host instance and **before** navigating any tab to a VML document, so that every native view tag is already bound in the dialect's `CustomElementRegistry` before the engine reads the page and before any `<script>` executes.

```mermaid
sequenceDiagram
    participant App as Native Client - FyreEngine
    participant Reg as FyreElementRegistry
    participant Host as Crane / crane-mock Host
    participant Parser as Crane VML Parser
    participant JS as JS Realm and DOM

    App->>Host: 1. crane_process_init (real Crane)
    App->>Host: 2. crane_browser_create / crane_mock_host_create
    App->>Reg: 3. Register built-in and custom views, modifiers, functions, capabilities
    Reg->>App: 4. Build DialectManifest (FYRE_WIRE_V2)
    App->>Host: 5. registerDialectManifest(manifest) + setDialectCapabilities(caps, probe_fn)
    App->>Host: 6. setSites(sites) + setClientProfile(0, profile)
    App->>Host: 7. crane_tab_create(browser, initial_url)
    Host-->>App: 8. CRANE_EVENT_NAVIGATION_STARTED (the address that loads)
    Host->>Host: 9. Fetch response (Accept text/dialect+vml)
    Host->>Host: 10. Classify Content-Type to VML Document Class (Section 3.2)
    Host->>JS: 11. Bind dialect-scoped CustomElementRegistry from DialectManifest
    Host->>Parser: 12. Case-preserving VML parse and construct VMLElement instances
    Parser->>JS: 13. Execute scripts and evaluate VSS cascade (@supports probe)
    Host-->>App: 14. CRANE_EVENT_RENDER_COMMIT (ResetDocument + styleTable)
    Host-->>App: 15. CRANE_EVENT_NAVIGATION (address, title, place in the history)
    App->>Host: 16. Native layout pass -> crane_geometry_update_node + notifyLayoutUpdated
```

**Ordered Boot Invariants:**
1. **Step 1–2 (Process & Browser Initialization):** In real Crane (`include/crane.h`), the host process calls `crane_process_init` once on startup before creating any Browser threads, then creates an isolated Browser via `crane_browser_create` (providing `on_event`, `profile_dir`, `answers_dialogs`, `focus_mode`, `color_scheme`). Against `crane-mock`, the bridge calls `crane_mock_host_create` followed by `crane_mock_host_start`.
2. **Step 3–5 (Dialect Manifest & Capability Publication):** Before opening or navigating tabs, `FyreEngine` MUST serialize its complete `DialectManifest` (containing every built-in and app-registered view `ElementDefinitionSpec`, supported modifier names, native function names, and registered capability IDs) and register it via `crane_mock_host_register_dialect_manifest` (real Crane equivalent: `crane_browser_register_dialect_manifest`). It MUST also publish `DialectCapabilities` and its lock-free `crane_supports_probe_fn` callback via `setDialectCapabilities`.
3. **Step 6 (Sites & Environment):** Before navigation, the client MUST give the engine the list of the app's own sites (§9.1) and the default `ClientProfile`.
4. **Step 7–16 (Tab Creation, Commit & Geometry):** Once the tab navigates, Crane uses the registered `DialectManifest` to construct custom elements during parsing, emits the initial `RenderCommit`, and receives measured frames back via `GeometrySnapshot`. The client gets no event for steps 9 to 13. If no page comes, it gets `CRANE_EVENT_NAVIGATION_FAILURE` and `CRANE_EVENT_NAVIGATION_ABORTED` in place of steps 14 and 15.

### 3.2 Content-Type Classification & VML Parsing in Crane

In standard HTML navigation (`src/html/navigation/document_type.zig`), Crane implements HTML Standard §7.4.6 `DocumentClass` classification over the computed MIME essence (`essence()`):

- `text/html` → `.html` (HTML5 parser — ASCII-lowercases tag & attribute names)
- The other types of documents that a browser shows → a class of their own
- JavaScript / JSON / `text/css` / `text/plain` / `text/vtt` → `.text`
- `image/*` / `video/*` / `audio/*` → `.media`
- `multipart/x-mixed-replace` → `.multipart`
- `application/pdf` / `text/pdf` (when supported) → `.pdf_viewer`
- Everything else → `.external` (download; no DOM created)

Without dialect registration, `text/swiftui+vml` or `text/jetpack+vml` would fall through to `.external`! Therefore, a VML-enabled Crane Browser MUST extend document classification as follows:

1. **VML Document Classification:** When a `DialectManifest` has been registered on the Browser for `<dialect>`, `document_type.classifyWith` MUST classify any response whose MIME essence equals `text/<dialect>+vml` or the legacy alias `application/<dialect>+vml` (or matches `manifest.content_type`) as a **VML document class** (`.vml` bound to `<dialect>`), NEVER `.external` and NEVER `.html`.
2. **A Parser for VML:** VML is a variant of SGML with rules of its own. A `.vml` document MUST go through a parser that follows them ([VML, Sections 2, 3 and 9](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#9-vml-core-document-grammar-ebnf)), with:
   - The namespace `https://fyre.dev/vml` (VML §3.2) for every element. The page does not have to declare it.
   - Exact case preservation for all element local names (`<VStack>`, `<NavigationStack>`, `<LazyColumn>`, `<Button>`, `<Link>`) and all attribute local names (`systemName`, `isOn`, `cornerRadius`).
   - Strict VML §2.3 parser security: permit at most ONE leading subset-free `<!doctype <dialect>+vml>` or `<!doctype vml>` preamble, and reject DTD internal/external subsets (`[...]`, `SYSTEM`, `PUBLIC`), `<!ENTITY>`, `<!ATTLIST>`, `<!ELEMENT>`, and `<!NOTATION>`.
   - Scripting enabled (`Options.scripting = true`), so `<script>` elements inside `<head>` and `<body>` prepare and execute per standard web semantics.
3. **Every Other Type:** In a Fyre app, none of them makes a document. Such an answer is a file or a failure (§9.6).

#### Normative Case-Sensitivity Rule for Reserved Envelope Tags

Because VML is strictly case-sensitive, **ONLY the nine exact lowercase VML Core envelope tags are reserved** (verified in `crane-mock/src/vml_custom_elements.zig` and VML §3.2):

```text
RESERVED_ENVELOPE_TAGS = { "vml", "head", "body", "title", "meta", "link", "script", "style", "template" }
```

- Envelope tag checks MUST use **exact case-sensitive byte equality** (`std.mem.eql`, NEVER ASCII case-insensitive comparison).
- A `DialectManifest` MUST NOT register any `ElementDefinitionSpec` whose `tag_name` exactly equals one of the **9** lowercase reserved envelope tags. Attempting to do so MUST fail with `CRANE_MOCK_ERR_INVALID_ARGUMENT` and emit `FYRE-TAG-004`.
- **PascalCase UI elements that share an ASCII-case-folded spelling with an envelope tag — specifically `<Link>`, `<Title>`, `<Template>`, `<Body>`, `<Head>`, `<Meta>`, `<Style>`, `<Script>`, `<Vml>` — MUST BE ACCEPTED as valid dialect Custom Elements.** For example, SwiftUI's `<Link destination="https://example.com">` is a first-class UI view element, distinct from lowercase `<link rel="stylesheet" href="/styles/app.vss"/>` in `<head>`.
- Case-insensitive typo suggestion (`suggest(name)`) returns the canonical registered PascalCase tag name in O(1) time (e.g., `suggest("link") -> "Link"`, `suggest("vstack") -> "VStack"`), whereas exact `lookup("link")` returns `null` (not a UI view; handled as an envelope tag).

### 3.3 Dialect-Scoped `CustomElementRegistry` Semantics

In standard HTML (`src/webidl/impls/CustomElementRegistry.zig` and `src/dom/names.zig`), HTML §4.13.3 imposes three constraints that conflict with native UI vocabularies:

1. `dom.names.isValidCustomElementName` requires the 0th code point to be ASCII lowercase (`a-z`), forbids all ASCII uppercase letters (`A-Z`), and requires at least one hyphen (`-`).
2. `CustomElementRegistry.lookUpCustomElementDefinition` rejects every namespace other than `"http://www.w3.org/1999/xhtml"`.
3. Every custom element must be registered imperatively from JavaScript via `customElements.define(...)` after script execution begins.

To unify native UI elements with Crane's real Custom Element & `ElementInternals` architecture without breaking HTML/WPT compliance for `text/html` documents, Crane creates a **dialect-scoped `CustomElementRegistry`** for each VML document bound to `text/<dialect>+vml`:

1. **Namespace & Naming Relaxation (VML Documents Only):**
   - For documents in the VML namespace (`https://fyre.dev/vml`), `lookUpCustomElementDefinition` matches definitions registered in the document's dialect-scoped registry using exact byte-wise `local_name` equality.
   - Dialect element names MUST be non-empty, MUST NOT start with an ASCII digit (`0`–`9`), MUST NOT contain ASCII control characters or whitespace (`<= 0x20` or `0x7F`), and MUST NOT match any of the **9** exact lowercase `RESERVED_ENVELOPE_TAGS` (case-sensitive `std.mem.eql` only). Hyphens are permitted (`my-widget`) but NOT required (`VStack`, `Button`, `H1Card`).
   - Standard `text/html` documents continue to enforce strict HTML §4.13.3 (`isValidCustomElementName` + `http://www.w3.org/1999/xhtml`) with zero behavioral change.
2. **Pre-Registration Before the Page Is Read:**
   - Every `ElementDefinitionSpec` in the active `DialectManifest` is pre-registered as a native-backed Custom Element definition (`VMLElement`) on the dialect-scoped `CustomElementRegistry` before the VML parser constructs the root node.
   - `document.createElement(tagName)` on a VML document MUST preserve exact case (unlike HTML documents which ASCII-lowercase the argument) and consult the dialect-scoped `CustomElementRegistry`.
   - **No VML element is an HTML element.** `VMLElement` is a subclass of `Element`. An element that the manifest calls a form (§3.4) is a `VMLFormElement`, a subclass of `VMLElement`. A VML document has no `HTMLFormElement`, not even as a name. A `VMLElement` has what a page needs from every element, as the HTML Standard describes it: `click()`, `focus()`, `blur()`, `dataset`, `hidden`, `title`, `lang`, `dir`, `tabIndex`, `autofocus`, `nonce`, `innerText`, `attachInternals()`, and event handlers such as `onclick`.
3. **Direct Mapping from `ElementDefinitionSpec` to Crane Internals:**

| `ElementDefinitionSpec` Field | Crane Custom Element Mechanism | Runtime / Wire Effect |
|---|---|---|
| `tag_name` | `CustomElementDefinition.name` & `local_name` (exact case) | O(1) exact lookup during the parse & `createElement`; O(1) case-insensitive typo index (`FYRE-TAG-002`) |
| `observed_attributes[]` | `CustomElementDefinition.observed_attributes` + `attributeChangedCallback` | Decides for which attributes the element's `attributeChangedCallback` runs in the page. `RenderOp.SetAttribute` (`3`) and `RemoveAttribute` (`4`) are sent for **every** attribute that changes, because `attr()` can name any of them |
| `form_role` (`0..3`), `form_role_attributes[]` | `VMLFormElement` for a form; `CustomElementDefinition.form_associated` + `dom.form_controls` for a control and a button | Says what the element is in a form (§4.5): what is sent and checked, and which properties and methods a script finds |
| `control_state_schema` (`0..9`) | Control truth codec bound to `ElementInternals` submission/form state | Synchronizes typed `ControlState` (`none`, `text`, `checked`, `selection`, `numeric`, `date`, `multi_date`, `color`, `files`, `json`) via `RenderOp.SetControlState` (`6`) & `InputEvent.EditControl` (`1`). The user chooses `files` in events, not with `EditControl` (§3.4) |
| `value_alias`, `value_attributes[]`, `presence_attributes[]`, `default_value`, `value_is_secret`, `sends_each_member`, `min_attributes[]`, `max_attributes[]`, `step_attributes[]` | The attributes behind the control truth | Fill `SubtreeNode.control_state`, and lead to `RenderOp.SetControlState` (`6`) when the page changes one of them |
| `default_aria_role` | `ElementInternals` default role (`dom.element_references.installInternalsAria`) + `CustomStateSet` (`:state(...)`) | Sets internal default ARIA role without mutating author `role="..."` content attribute; exposes `:state(...)` custom states to VSS selectors |
| `template_slots[]` | Slot descriptor table on `VMLElement` definition | Enables `::slot(<name>)` VSS selector targeting (VSS §5.2) and missing-slot diagnostics (`FYRE-TAG-003`) |
| `context_specific_modifiers` | VSS §11 dialect hint flag | Signals elements (e.g., SwiftUI `<Text>`, `<Image>`, `Shape`) requiring context-specific modifier partitioning ahead of generic view modifiers |
| `js_properties[]` | Generated JS prototype accessor descriptors on `VMLElement` constructor | Mirrors attribute/control-state reads and writes ergonomically in JS (`el.value`, `el.isOn`) without custom glue |
| `js_methods[]` | Generated JS prototype RPC methods on `VMLElement` constructor | Calls the native function with the same name, with the element as the caller (§7.4) |
| `dispatched_events[]` | Documented/typed `CustomEvent` catalog for the element | Allows JS frameworks, DevTools, and MCP introspection to discover standard upward events emitted via `InputEvent.CustomEvent` (`6`) (e.g., `submit`, `dismiss`, `refresh`, `load`, `error`) |

### 3.4 Normative `DialectManifest` Schema, C ABI & `FYRE_WIRE_V2` Binary Format

#### C ABI & JNI Entry Points (`crane-mock` & Real Crane Alignment)

```c
/* crane_mock.h */
#define CRANE_MOCK_WIRE_MAGIC            0x46595202u /* little-endian on-wire bytes: 02 52 59 46 */
#define CRANE_WIRE_KIND_DIALECT_MANIFEST 6u
#define CRANE_QUERY_DIALECT_MANIFEST     14u

/* Register or atomically replace the active DialectManifest (FYRE_WIRE_V2). out_err, which can be NULL, says which element
 * is wrong and why, in words for the author of an app. */
crane_mock_status crane_mock_host_register_dialect_manifest(
    crane_mock_host_t *host,
    crane_bytes_t manifest_wire,
    crane_owned_bytes_t *out_err
);

/* Query the currently active DialectManifest as FYRE_WIRE_V2 bytes. */
crane_mock_status crane_mock_host_query(
    crane_mock_host_t *host,
    uint32_t query_kind,     /* CRANE_QUERY_DIALECT_MANIFEST (14) */
    crane_tab_id tab_id,     /* 0 for host-scoped queries */
    crane_owned_bytes_t *out_wire
);

/* Debug JSON serialization of a FYRE_WIRE_V2 DialectManifest. */
crane_mock_status crane_wire_to_json(
    uint32_t kind,           /* CRANE_WIRE_KIND_DIALECT_MANIFEST (6) */
    crane_bytes_t wire,
    crane_owned_bytes_t *out_json
);
```

- **JNI Binding (`dev.fyre.bridge.NativeCraneMock`):** `nativeHostRegisterDialectManifest(handle: Long, manifestWire: ByteArray): Int` (returns `crane_mock_status`).
- **Real Crane Alignment:** Real Crane's C ABI (`include/crane.h`) will expose `crane_browser_register_dialect_manifest(crane_browser_t *browser, crane_bytes_t manifest_wire)` accepting the **identical `FYRE_WIRE_V2` binary payload**, allowing Layer 1 (`fyre-bridge`) to swap backends with zero changes to Layer 2.

#### Exact Byte-for-Byte `FYRE_WIRE_V2` Binary Layout

All multi-byte integers are **little-endian**. `str` is `u32 len` + `len` UTF-8 bytes; `str_list` is `u32 count` + `count * str`; `bool` is `u8` (`0` = false, non-zero = true).

```text
DialectManifest :=
  u32                       magic            // MUST be 0x46595202 (little-endian bytes: 02 52 59 46)
  str                       dialect          // Non-empty lowercase dialect token (e.g. "swiftui")
  str                       content_type     // Canonical VML media type (e.g. "text/swiftui+vml")
  str                       vss_media_type   // Canonical VSS media type (e.g. "text/swiftui+vss")
  u32                       element_count    // <= MAX_LIST_ITEMS (500,000); validated against remaining bytes
  ElementDefinitionSpec[element_count]
  str_list                  modifiers        // Supported native modifier names (frozen at engine.start())
  str_list                  attribute_references // Modifier arguments that take the name of an attribute (see below)
  str_list                  prepared_modifiers // Modifiers that need a prepared element, at most 8 (see below)
  str_list                  file_modifiers   // Modifiers with which the user chooses files for an element (see below)
  str_list                  native_functions // Registered native RPC function names (frozen at engine.start())
  str_list                  capability_ids   // Initial genuinely implemented capability IDs (runtime-observable)
  kv_list                   validation_messages // What to say about a wrong value, in the language of the user (§4.5)

ElementDefinitionSpec :=
  str                       tag_name                   // Exact PascalCase tag name
  str_list                  observed_attributes        // Observed attribute names
  u8                        form_role                  // What it is in a form: 0=none, 1=form, 2=control, 3=button (§4.5)
  str_list                  form_role_attributes       // It only has this role with one of these attributes; empty if it always has it (see below)
  u8                        control_state_schema       // 0=none..7=color, 8=files, 9=json (ControlStateSchema)
  str                       value_alias                // The attribute of a form control that `value` is an alias of; empty if it is `value` itself (see below)
  str_list                  value_attributes           // Attributes of an element with a state that is no form control; else empty
  str_list                  presence_attributes        // Those of them that only have to be there to mean true (see below)
  opt_str                   default_value              // The value without its attributes, as a page would write it, or "now" (see below)
  bool                      value_is_secret            // The value is a password
  bool                      sends_each_member          // Only json: a form sends a field for each member (§4.5)
  str_list                  min_attributes             // Attributes that hold the lowest value (see below)
  str_list                  max_attributes             // Attributes that hold the highest value
  str_list                  step_attributes            // Attributes that hold the distance between two values
  opt_str                   default_min                // The ends of the range without such an attribute, as it would write them,
  opt_str                   default_max                // such as 0 and 1 for a <Slider> of SwiftUI
  u32                       state_count
  StateAttribute[state_count] state_attributes         // What puts the element into a state (see below)
  str_list                  link_attributes            // Attributes that hold the address of a link (see below)
  u8                        link_opens                 // How the next page of a link comes: 0=in place, 1=push, 2=in the browser
  str                       selection_start_attribute  // Where the selection of a text starts; empty if there is none
  str                       selection_end_attribute    // Where it ends
  str                       default_aria_role          // Default ElementInternals ARIA role
  str_list                  template_slots             // Supported named slot identifiers
  bool                      context_specific_modifiers // VSS §11 context-modifier hint
  str_list                  js_properties              // Reflected JS prototype properties
  str_list                  js_methods                 // Reflected JS prototype RPC methods
  str_list                  dispatched_events          // Emitted CustomEvent names

StateAttribute :=
  u8      state  // 0=disabled, 1=required, 2=multiline, 3=checked, 4=selected, 5=multiple, 6=read_only, 7=placeholder,
                 // 8=day_only, 9=time_only, 10=opaque, 11=seconds
  str     name   // The attribute; empty if the element is always in this state
  opt_str value  // The value that means it
```

**Where the Value Is:** The engine knows no element by its name. A form control (`form_role = 2`) has its value in the attribute that `value_alias` names, which is the one of the toolkit, such as `isOn` or `selection`. `value` is an alias of it ([VML, Section 6.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#62-form-controls--single-source-of-truth)). If an element has both, the one of the toolkit counts. If `value_alias` is empty, the toolkit says `value` itself. So a control declares no `value_attributes` and no `presence_attributes`. A script finds the value in the property with the name of the attribute, and in `value`. Any other element with a state, such as a `<TabView>` or a `<DisclosureGroup>`, lists its attributes in `value_attributes`. The first one that the element has counts, and a script finds the value in the property of the first one.

The engine reads the `ControlState` from the attribute in the form of `control_state_schema`, and writes no attribute itself. A boolean has to say `true` or `false` (VML 3.4). An empty text counts as `true`, as an attribute without a value does, and `True` and `False` count, too. `presence_attributes` names those of the `value_attributes` that only have to be there to mean true. A selection and several dates can be a JSON list of texts. An empty selection selects nothing, unless an element inside has `tag=""`. Then it selects that one. A color is one that CSS knows. JSON is nested no more than 64 deep, and an empty text and `null` are no value. `min_attributes`, `max_attributes` and `step_attributes` say where the range of a number or a date is, for example `min`, or `Minimum`. If `value_is_secret` is true, or the element has `hidden`, no style, selector or developer tool sees the attributes of its value ([VSS, Section 8.3](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md#83-attr-dom-attribute-substitution-vss-core)).

**How a Value Is Written:** The `ControlState` always has what the user sees, and always writes it in the same way. So a `<WebForm>` sends exactly that (§4.5). A client writes its edits in the same way.

- **A date** is `2026-12-24T18:30`, in the time zone of the user (`tz` in the profile), without seconds. If the control is `day_only`, it is `2026-12-24`, and if it is `time_only`, `18:30`, or `18:30:15` if it also has `seconds`. Then the seconds are always there, as in `18:30:00`, and they count for the range, too. Parts of a second are dropped. In an attribute, a date without a time zone means that of the user, too. The engine converts one with a time zone, such as `2026-12-24T17:30:00Z`. A day without a time means midnight. A time without a day is only right if the control is `time_only`. When `tz` changes, a value stays as it is.
- **A number or a date outside of its range** is moved to the nearest end. Of several days, those outside are left out. If the lowest value is above the highest one, the engine swaps them, and sends a warning (see below).
- **A color** is written as in HTML: `#1a2b3c`, or `color(srgb 1 0.501961 0 / 0.4)` if it is translucent. Each of the four numbers is rounded to a multiple of 1/255, and has at most six digits after the point. The engine writes it like that. A client can send any color of CSS.
- **JSON** is written without spaces. Its numbers stay as they are written, and of a member that is there twice, the last one counts. A control without a value has an empty text.

**A Control Without a Value:** `default_value` counts if the element has none of the attributes of its value, so a `<Section>` without `isExpanded` is open. A `<DatePicker>` and a `<ColorPicker>` cannot be empty, so they need a default: `#000000` for a color, as in HTML, and `now` for a date, which is the moment when the element came into the page. Without a default, the value is empty or false, and a number is the lowest of its range, or 0. What the page sets always counts. If it takes the attribute away, the default counts again, unless the user or a script has set another value since.

**A Value That Cannot Be Read:** A wrong boolean, number, date or color, such as `isOn="yes"` or `min="NaN"`, counts as missing. Of several dates, only the wrong ones are left out. The engine sends a warning with `CRANE_EVENT_CONSOLE`. It names the element with its `id`, the attribute, the value and what counts instead. It comes once for each value of an element, and not again with a full copy. It MUST NOT show the value if `value_is_secret` is true or the element has `hidden`. After 100 warnings on one page, a last one says that there are more. The client does not report these values itself.

**What Attributes Say About an Element:** `state_attributes` lists the attributes that put an element into a state. With a `value`, the attribute counts if it has this value, in upper or lower case: `IsEnabled` with `False` means disabled. Without one, the attribute only has to be there (VML 3.4), and `True` counts, too. A placeholder is a text and counts if it is not empty. A name can be there several times, and one that applies is enough. An empty name says that the element is always in this state. `disabled` and `aria-disabled` mean the same for every element, and `required` and `readonly` for every control (VML 6.5). `multiple` is one for every control without a selection, so for an e-mail field. A selection says it in its text, and only a `state_attributes` entry can name an attribute for it. An unknown state is refused with `CRANE_MOCK_ERR_PARSE_FAILED`.

- **`multiline`** says that a text can have several lines: a `<TextEditor>` always, and a `<TextField>` with `axis="vertical"`.
- **`day_only` and `time_only`** say that a control only shows a day, or only a time: a `<DatePicker>` with `displayedComponents="date"` or `"hourAndMinute"`. The client lists every way of writing it that it reads itself, such as `date` and `.date`.
- **`seconds`** says that a control that is `time_only` also shows seconds: a `<DatePicker>` with `displayedComponents="hourMinuteAndSecond"` on Apple Watch. So the client names both states for this value. For any other control, it means nothing. A client whose toolkit shows no seconds does not name it.
- **`opaque`** says that a color cannot be translucent: a `<ColorPicker>` with `supportsOpacity="false"`. The engine then writes every color as an opaque one.

**Links:** `link_attributes` lists the attributes that hold the address of a link, such as `destination` of a `<Link>`. The first one that is not blank counts. `link_opens` says how the next page comes: in place, as a push, or in the browser. §9.1 says what the engine does with a link. An element with `link_opens = 1` is a link without any address, too. Then only a script of the page knows where it leads, for example that of `<NavigationLink value="5">`.

**Arguments That Take a Name:** Some modifiers read an attribute by themselves and send an event when the user changes it, such as `isPresented` of `sheet`. They need the name of the attribute, not its value. The client lists these arguments in `attribute_references`: the name of the modifier, a dot, and the label of the argument, or its index if it has none (`sheet.isPresented`, `searchable.text`, `digitalCrownRotation.0`). There the engine leaves `attr(…)` as it is written, also with a type and a fallback. A `var()` inside it is still replaced. Only the arguments of the modifier itself count, not those of a call inside them. Everywhere else it puts in the value (VSS §8.3).

**Modifiers That Need a Prepared Element:** Some toolkits can only apply a modifier smoothly if the element was prepared for it from the start, for example to scale it while the pointer is over it. The client lists these modifiers in `prepared_modifiers`, in an order that stays the same. For each element, the engine then says which of them a rule can apply without a change of the page: now, in another state such as `:hover`, or when a media query or `@supports` answers differently. A rule that needs another class, attribute or element does not count. If one of these changes, the engine says so with `set_prepared_modifiers` (§4.2).

**Elements That Are Not Always a Control:** `form_role_attributes` names the attributes that give an element its `form_role`. One of them is enough, whatever it says. Without any, the element is nothing in a form: it sends nothing, nobody checks it, and `required` means nothing for it. For a `<List>` in SwiftUI, `selection` is one of them, because without it the list only arranges its rows, like a `<VStack>`. If the list of names is empty, the element always has its role, like a `<Picker>`, which is a control also without a `selection`.

**Elements That Choose Files:** A control with the schema `files` is a file field by itself, as `<input type="file">` in HTML and `<PhotosPicker>` in SwiftUI. Its `ControlState` is the list of the `id`s of its file records (§8.2). The client sends the files that the user chooses with `change` in its `detail`, and takes the value from the engine like every other (§4.2). No attribute holds them.

**Modifiers That Choose Files:** `file_modifiers` names the modifiers that open a dialog in which the user chooses files for the element: `fileImporter` and `photosPicker` in SwiftUI. An element that has one of them in its `style` attribute, a `name`, and no value of its own is a file field in its form (§4.5). A submit button has one: its `value`. A stylesheet cannot make a file field out of an element, because it must not change what a page sends.

#### Validation Rules & Exact Error Status Codes

`crane_mock_host_register_dialect_manifest` MUST validate the payload strictly and leave any previously registered manifest intact on error:

| Condition | Returned Status Code | Notes |
|---|---|---|
| `host == NULL` or invalid byte slice | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | Guard check before decode |
| Bad magic (`!= 0x46595202`), truncated payload (`UnexpectedEof`), invalid `form_role` (`> 3`) or `control_state_schema` (`> 9`), or length `> MAX_LIST_ITEMS` / `MAX_STRING_BYTES` | `CRANE_MOCK_ERR_PARSE_FAILED (4)` | Wire decode error; zero leaked memory |
| Empty/whitespace-only `dialect`, or control chars (`< 0x20` or `0x7F`) in `dialect` | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | Semantic manifest validation failure |
| Any `tag_name` is empty, begins with an ASCII digit (`0`–`9`), contains whitespace/control chars (`<= 0x20` or `0x7F`), or matches any of the **9** exact lowercase `RESERVED_ENVELOPE_TAGS` (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template`) | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | Exact case-sensitive match (`std.mem.eql`); PascalCase `<Link>` / `<Title>` / `<Template>` MUST pass; emit `FYRE-TAG-004` |
| A form control with `value_attributes` or `presence_attributes`, or with `value` as its `value_alias`. A `value_alias` for an element that is no form control. `sends_each_member` without a form control of the schema `json` | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | `out_err` names the element and says why |
| More than 8 `prepared_modifiers` | `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` | A node has one bit for each |
| Allocation failure | `CRANE_MOCK_ERR_OUT_OF_MEMORY (3)` | Previous manifest remains active |
| Host already shut down | `CRANE_MOCK_ERR_SHUTDOWN (6)` | No state mutation |
| Valid manifest accepted | `CRANE_MOCK_OK (0)` | Atomic replacement + VSS cache invalidation |

**Duplicate Tag Precedence:** If a manifest contains multiple `ElementDefinitionSpec` entries with the **same exact** `tag_name`, the **latest** entry wins in exact `lookup(name)` (supporting app-level overrides of built-in elements). In the O(1) ASCII case-insensitive `suggest(name)` index, the **first** canonical casing wins when distinct-cased tags exist (e.g., `"CustomInput"` before `"custominput"`).

#### 1:1 Manifest Truth & Anti-Stub Contract
Every `ElementDefinitionSpec` published in `DialectManifest.elements` and every modifier listed in `DialectManifest.modifiers` MUST correspond 1:1 to a genuinely implemented native view builder or modifier handler that visibly renders or applies its behavior on the target UI toolkit:

1. **No Unimplemented Stubs:** Clients MUST NOT register placeholder/no-op view builders or stub modifier handlers in `DialectManifest` solely to inflate dialect parity or silence diagnostics.
2. **No Silent Parser↔Renderer Key Drift:** Every style/property key emitted by a client's native `ModifierParser` or backend layer (e.g., C++ `ModifierParser` property maps consumed by QML `FyreNodeRenderer`, or Rust style tokens consumed by the renderer) MUST be read and applied by the native view renderer. Advertising a parsed key that the renderer silently ignores is a spec violation.
3. **Truthful Omission Rule:** If an element or modifier is not implemented on the target toolkit or active OS version, it MUST NOT be registered in `DialectManifest` and MUST return `false` from `crane_supports_probe_fn` (§6.4), allowing VML/VSS authors to degrade cleanly via `@supports (...)` and `FYRE-TAG-001` / `FYRE-MOD-001`.
4. **Canonical Capability Honesty:** Every entry in `DialectManifest.capability_ids` MUST use the exact canonical dot-separated ID (`fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`) and MUST be backed by live OS/terminal I/O in production/showcase builds (§8.1).

### 3.5 Boot-Time Immutability vs. Runtime Capability Availability

Native Fyre clients are compiled binaries, whereas OS permissions and hardware capability providers can change dynamically while an app runs. Fyre therefore draws a crisp boundary between **boot-frozen dialect vocabulary** and **dynamically observable runtime capabilities**:

1. **Frozen at `engine.start()` (Elements, Modifiers & Native Functions):**
   - All built-in and host-application custom views (`registerView`), custom modifiers (`registerModifier`), and native RPC functions (`registerFunction`) MUST be registered on `FyreElementRegistry` **before** calling `FyreEngine.start()`.
   - A later registration changes nothing and emits `FYRE-REG-001`. If `start()` fails, registering works again. Engines that share a registry freeze it with the first `start()`.
   - During `FyreEngine.start()`, before creating any tabs or parsing any VML/VSS documents, the client constructs its `DialectManifest` and publishes it once via `registerDialectManifest(manifest)` (alongside `setDialectCapabilities(...)`).
   - Once `FyreEngine.start()` completes, **`DialectManifest.elements`, `DialectManifest.modifiers`, and `DialectManifest.native_functions` are strictly immutable** for the lifetime of that browser/engine instance. In real Crane, this lets `crane_browser_t` freeze its dialect-scoped `CustomElementRegistry` and `@supports` capability table once at boot — eliminating mid-session `enqueueCandidates` upgrade storms, cross-tab style invalidation races, and dynamic lock contention.
   - *(Test Harness Note: `crane-mock` accepts subsequent `registerDialectManifest` calls with atomic refcounted `RegistryBox` replacement strictly for unit test harnesses verifying multiple dialect configurations; conformant production clients MUST NOT mutate elements, modifiers, or native functions after `start()`.)*
2. **Dynamically Observable at Runtime (Capabilities & OS Permissions):**
   - Runtime capability provider availability (`registerCapabilityID` / `unregisterCapabilityID`) and OS permission status (`granted` / `denied` / `undetermined`) are **dynamically observable** after `engine.start()` — reflecting real runtime changes such as a user granting/revoking Location or Notification permissions in OS Settings, or an external sensor/peripheral becoming available or unavailable.
   - **Truthful Advertisement Invariant:** Only genuinely implemented capabilities backed by real OS/terminal I/O (§8.1–§8.2) MAY be advertised in `DialectManifest.capability_ids` or via `registerCapabilityID`. Stubbed or unimplemented capabilities MUST NOT be advertised.

### 3.6 Layout & Geometry Coupling (`platform-protocol.md` §6.9)

Per Crane's Platform Protocol §6.9 (`docs/platform-protocol.md`), **Crane never computes a layout box itself**; layout and painting belong exclusively to the native client renderer. Fyre bridges native toolkit geometry to Crane's layout backend interface:

| Crane Platform Protocol §6.9 Operation | `crane-mock` C ABI Equivalent | Client Responsibility |
|---|---|---|
| `layoutBox(browser, doc, node)` | `crane_geometry_get_layout_box(g, node_id, &rect)` | Report measured frame `{ x, y, width, height }` in viewport logical coordinates |
| `clientRects(browser, doc, node)` | `crane_geometry_get_layout_box` (single-box native views) | Return bounding rect(s); empty when node is not rendered |
| `scrollPosition` / `setScrollPosition` | `crane_geometry_get_scroll` / `crane_geometry_update_scroll` + `RenderOp.ScrollTo` (`9`) | Publish `{ offset_x, offset_y, content_width, content_height, viewport_width, viewport_height }` on scroll and honor programmatic scroll ops. The offset is 0 at the start, also when a bar covers the top, and the viewport is the part that nothing covers |
| `hitTest(browser, doc, point)` | `crane_geometry_hit_test(g, x, y, &out_node_id)` | Maintain accurate `z_order` & frames so top-most rendered node containing `(x, y)` is returned (finite bounds, `width > 0 && height > 0`) |
| `isRendered(browser, doc, node)` | `crane_geometry_is_rendered(g, node_id)` | Report `true` iff node is mounted and visible in the active layout tree |
| `renderedText(browser, doc, node)` | `crane_geometry_get_rendered_text(g, node_id, &out_text)` | Report flattened visible text for `innerText` |
| `viewport(browser, tab)` | `crane_geometry_update_viewport` / `get_viewport` | Report `{ width, height, scale_factor, refresh_rate_hz }` |
| `invalidateLayout(browser, doc, node, reason)` | `RenderCommit` application on `FyreNodeStore` | Trigger fine-grained native layout invalidation for `.tree`, `.style`, `.attribute`, or `.text` mutations |
| `forceLayout(browser, document)` | `CRANE_EVENT_MEASURE`, answered with `crane_geometry_update_node` and `crane_mock_host_notify_layout_updated(host, tab_id)` | Measure the tab before layout-dependent JS queries (`getBoundingClientRect`, `elementFromPoint`, `ResizeObserver`) |
| `cssEnvironmentVariable` / `cssEnvironmentRevision` | `crane_mock_host_set_css_env(host, tab_id, css_env_wire)` | Push finite physical CSS Env 1 insets (`safe_area_top`, `safe_area_right`, `safe_area_bottom`, `safe_area_left`) and `keyboard_height` whenever OS geometry changes |

**Measure Only When Asked:** Few pages ever ask where an element is, and measuring every element at every scroll step makes scrolling slow. So a client MUST NOT do it by itself.

- The engine sends `CRANE_EVENT_MEASURE` with `mode = 1` before it answers a script or a tool that needs a position, the rendered text of an element, or whether an element is rendered. All three are only up to date after that. The client measures the rendered elements of the tab once.
- While a `ResizeObserver` or an `IntersectionObserver` is active, the engine asks with `mode = 2`. The client then measures after every change of the layout, until the engine sends `mode = 0`.
- Each time, the client updates the `GeometrySnapshot` and then calls `notifyLayoutUpdated(tabID)`. The engine MUST NOT wait longer than one second for that. After that it uses the last positions it knows.
- The client always reports the viewport and the scroll metrics of its scroll containers, without being asked.

**Node Identity Invariant:** `FyreNodeID` (`uint64_t`, non-zero) maps 1:1 to Crane's `LayoutNode`. Raw native view/widget pointers MUST NEVER cross the engine ABI boundary.

---

## 4. Engine, Session, Tree Store & Wire Bridge API

### 4.1 Core Runtime Object Contracts

Every Fyre client MUST expose the following six core abstractions (adapted to host-language naming conventions, e.g., `FyreEngineHost` in Swift/Kotlin/C++, `FyreEngineHost` trait in Rust, `EngineHost` interface in Go):

1. **`FyreEngineHost` (Layer 1 — `fyre-bridge`):**
   - Abstracts the underlying engine (`LocalVMLMockHost` in mode 0, `ProgrammaticMockHost` in mode 1, or real Crane).
   - Required operations: `start()`, `shutdown()`, `setDelegate(...)`, `setSites(sites)`, `createTab(initialURL, profile, isScriptClosable)`, `closeTab(tabID, promptUnload)`, `navigate(tabID, url, presentationHint)`, `stop(tabID)`, `reload(tabID)`, `retry(tabID, isFromUser)`, `goHistory(tabID, delta)`, `returnToEntry(tabID, entryKey, url, left)`, `forgetEntry(tabID, entryKey)`, `saveTab(tabID, maxBytes)`, `restoreTab(tabID, saved, entryKey)`, `requestResync(tabID)`, `dispatchInput(tabID, event)`, `respondDialog(requestID, response)`, `respondCall(callID, response)`, `respondFile(fileID, path)`, `retryFile(fileID)`, `loadResource(tabID, request)`, `cancelResource(id)`, `checkResources(tabID, nodeID, kind, baseURL, urls)`, `webFrame(tabID, nodeID, url)`, `setClientProfile(tabID, profile)`, `setDialectCapabilities(caps, probe)`, `registerDialectManifest(manifest)`, `setNetworkReachability(state)`, `setVisibility(tabID, visible)`, `setViewport(tabID, metrics)`, `setCSSEnv(tabID, env)`, `notifyLayoutUpdated(tabID)`, `notifyMemoryPressure(level)`, `flushStorage()`, `registerCapabilityID(id)`, `unregisterCapabilityID(id)`, `startDevTools(options)`, `stopDevTools()`, plus `geometrySnapshot(for: tabID)`, and two that need no tab and no running engine: `parse(markup, manifest)` reads the templates that come with the app (§5.2), and `address(text, relativeTo)` reads an address (§5.3), on any thread. There is one URL Standard, so every engine MUST give the same answer, and which engine gives it does not matter.
2. **`FyreEngine` (Layer 2 — Lifecycle & Shared Services):**
   - Owns one `FyreEngineHost`, one `FyreElementRegistry`, one `FyreFontRegistry` (if GUI), one `FyreImageLoader`, one `FyreLifecycleTemplateStore`, one `FyreCapabilityRegistry`, one `FyreReachabilityMonitor`, and the table of active `FyreTabSession`s.
   - Publishes the boot-frozen `DialectManifest` (`elements`, `modifiers`, `native_functions`) and `DialectCapabilities` once at `start()`; synchronizes dynamically observable capability availability (`registerCapabilityID`/`unregisterCapabilityID`) at runtime (§3.5).
   - Routes host delegate callbacks to the target `FyreTabSession` on the UI/main thread (or actor/event loop).
3. **`FyreTabSession` (Layer 2 — Per-Tab State):**
   - Owns one `FyreNodeStore`, one `NavigationCoordinator`, one `GeometrySnapshot`, one `ConnectionState`, one FIFO `pendingDialogs` queue, the pages that others cover (§9.1), and an optional error banner.
   - Dispatches strictly upward user interactions (`activate`, `editControl`, `key`, `ime`, `focus`, `hover`, `dispatchCustomEvent`) to `FyreEngineHost` while suppressing interactive events from a covered page (`FYRE-EVT-002`). MUST NEVER mutate DOM attributes directly on the client.
   - MUST route form control edits exclusively through `InputEvent.EditControl` (`tag = 1`, carrying monotonic `edit_revision`) and presentation/modal dismissals through `InputEvent.CustomEvent` (`tag = 6`, `dismiss`) — NEVER triggering `navigate()` or a full `ResetDocument` on form input changes (see §4.4).
4. **`FyreNodeStore` (Layer 2 — Reactive Document Mirror):**
   - Maintains `rootID: NodeID?`, `nodes: Map<NodeID, FyreNode>`, `focusedNodeID: NodeID?`, and `lastAppliedSequence: UInt64`.
   - Applies sequenced `RenderCommit` batches atomically: all of a commit or nothing (§4.2, §4.4).
   - MUST preserve existing `FyreNode` instances and native widget identities keyed by `FyreNodeID` across all incremental commits (`!documentReset`); full-tree native widget teardown on incremental commits, raw `Hover`/`Focus`/`Key` events, or shell UI state changes (such as Source Inspector tab switches) is strictly FORBIDDEN (§4.4).
5. **`FyreNode` (Layer 2 — Fine-Grained Observable Node):**
   - Stores `id`, `kind`, `tagName`, `textValue`, `attributes`, `controlState`, `interactionStates`, `resolvedStyleStatements`, `parentID`, `childIDs`, and cached parsed modifier representation invalidated when `resolvedStyleStatements`, `attributes["style"]`, or `modifierGeneration` changes.
   - MUST trigger fine-grained UI invalidation so updating one leaf node's text, control state, interaction bitmask, or attribute updates only that widget in place without rebuilding unrelated sibling subtrees or dropping active keyboard focus / IME composition.
6. **Covered Page (Layer 2):**
   - The nodes of a page that another page, a sheet or a cover hides, together with its history entry. They stay the same objects, so its native views stay, too (§9.1).

### 4.2 Normative Wire Enumerations & Payloads (`FYRE_WIRE_V2`)

Every message between a client and an engine is one of the records below. All of them use **little-endian** encoding. `RenderCommit` and `DialectManifest` start with the `u32` magic **`0x46595202`**, which is the bytes **`02 52 59 46`** on the wire.

#### Mandatory Wire Decoder Safety, UTF-8, Budget & Exact-Consumption Rules
Every `FYRE_WIRE_V2` decoder in every language (Zig, Swift, Kotlin, C++, Rust, Go, C#, Dart) MUST enforce all four invariants:

1. **Pre-Allocation Bounds Check:** Before allocating ANY slice, array, vector, string, or byte buffer for `child_count`, `op_count`, `template_count`, `element_count`, `str_list` count, `kv_list` count, `str` length, or `bytes` length, the decoder MUST verify that the declared length/minimum encoded byte requirement does not exceed **remaining input bytes** (`remaining >= required_min_bytes`) and does not exceed `MAX_LIST_ITEMS = 500,000` / `MAX_STRING_BYTES = 32 MiB`.
2. **Commit-Wide Aggregate Node Allocation Budget:** Decoders MUST track a **single commit-wide node counter across ALL subtrees** decoded within a `RenderCommit` (across `ResetDocument` with its lifecycle templates and all `InsertSubtree` operations combined) and reject any commit whose aggregate node count exceeds **`MAX_TREE_NODES = 500,000`** (`CRANE_MOCK_ERR_PARSE_FAILED` / `FYRE-BRIDGE-001`).
3. **Strict UTF-8 Validation (`str` vs. `bytes`):** Every `str` field (`u32 len` + `len` bytes) MUST undergo strict UTF-8 validation during decode across every language; invalid UTF-8 sequences MUST fail decoding with `CRANE_MOCK_ERR_PARSE_FAILED` / `FYRE-BRIDGE-001` (never silently substituting `U+FFFD` or leaking invalid UTF-8). Raw binary payloads (such as SFNT font files) MUST use `bytes` (`u32 len` + raw bytes) or `opt_bytes` (`u8 present` + optional `u32 len` + raw bytes).
4. **Fixed-Layout & Exact-Consumption Validation:** Records have fixed field layouts and decoders MUST verify exact consumption (`offset == input.len`) with zero unconsumed trailing bytes. An engine and its client ship together, so a record never has to be read by an older client, and can change at any time (§12.3).

#### Primitives

| Name | Bytes |
|---|---|
| `u8`, `u16`, `u32`, `u64`, `i32`, `i64` | Integer, little-endian |
| `f64` | IEEE 754 double, little-endian |
| `bool` | `u8`: `0` = false, anything else = true |
| `str` | `u32 len`, then `len` bytes of UTF-8 |
| `bytes` | `u32 len`, then `len` bytes |
| `opt_<T>` | `u8 present`; if it is not `0`, a `<T>` follows |
| `str_list` | `u32 count`, then `count` times `str` |
| `kv_list` | `u32 count`, then `count` times `str key`, `str value` |

#### `SubtreeNode`

```text
SubtreeNode :=
  u64           id                  // Not 0
  u8            kind                // NodeKind
  str           tag_name            // Exact case; empty for a text
  str           text_value          // Empty for an element
  kv_list       attributes
  ControlState  control_state
  u32           interaction_states  // InteractionStates
  opt_str_list  resolved_styles     // Modifier statements after the cascade; absent: use the `style` attribute
  u8            prepared_modifiers  // Bit n stands for the name with index n in DialectManifest.prepared_modifiers
  u32           child_count
  SubtreeNode[child_count]          // Each child with all of its children, before the next one

LifecycleTemplate :=                // A screen from the <head> (§9.3)
  u8            kind                // 0 = launch, 1 = connecting, 2 = disconnected, 3 = error
  u8            presentation        // 0 = automatic, 1 = overlay, 2 = replace
  SubtreeNode   root                // With resolved_styles, so it needs no stylesheet
```

- **`NodeKind` (`u8`):** `0 = document` · `1 = element` · `2 = text` · `3 = comment` · `4 = document_type` · `5 = document_fragment` · `6 = template`
- **`InteractionStates` (`u32` bitmask):** `0x01 = hover` · `0x02 = active` · `0x04 = focus` · `0x08 = focus_visible` · `0x10 = disabled` · `0x20 = checked`

#### All 10 Normative `ControlState` Schemas (`tag: u8`)

| Tag | Schema | Wire Fields | Representative Native Controls |
|---|---|---|---|
| `0` | `none` | *(none)* | Non-input views (`<VStack>`, `<Text>`, `<Button>`) |
| `1` | `text` | `str value`, `opt_i32 selection_start`, `opt_i32 selection_end` | `<TextField>`, `<SecureField>`, `<TextEditor>`, `<TextInput>` — **`selection_start` & `selection_end` MUST be measured in UTF-16 code units** (matching JS/DOM, Swift, Kotlin/JVM, and Qt) |
| `2` | `checked` | `bool value` | `<Toggle>`, `<Switch>`, `<Checkbox>`, `<DisclosureGroup>` |
| `3` | `selection` | `str_list values` | `<Picker>`, `<Select>`, `<TabView>`, `<List>`, `<Table>` |
| `4` | `numeric` | `f64 value`, `opt_f64 min`, `opt_f64 max`, `opt_f64 step` | `<Slider>`, `<Stepper>`, `<RatingSlider>` |
| `5` | `date` | `str iso8601` | `<DatePicker>` |
| `6` | `multi_date` | `str_list iso8601_values` | `<MultiDatePicker>` |
| `7` | `color` | `str css_value` | `<ColorPicker>` |
| `8` | `files` | `str_list ids` | `<PhotosPicker>`, or a control of an app for files |
| `9` | `json` | `str text` | A control of an app with a value of its own, such as a price range |

The numbers are those of `control_state_schema`.

**One Source for the Value:** A control with a `ControlState` takes its value only from there. The client does not read the attributes of its value (§3.4). When the page changes one of them, or the property of the same name, the engine changes the `ControlState` and sends `set_control_state` with `acknowledged_edit_revision = 0`.

**Files:** The value of a control for files is the list of the `id`s of its files. The engine sends it with `set_control_state` whenever the list changes: when the user has chosen files, when a script sets `files`, and when a form is reset. A page that is built again has none, and its `ControlState` says so. A view that shows the files of its control shows those that the client has for these `id`s, and no others. The dialog of a `<PhotosPicker>` still selects what `selection` names (§8.2). An `edit_control` changes nothing about the files.

#### `RenderCommit`

```text
RenderCommit :=
  u32       magic         // 0x46595202
  u64       tab_id
  u64       sequence      // §4.4
  u64       timestamp_ns
  opt_str   animation     // An animation in the dialect's own syntax, such as ".bouncy" (§10.3)
  str_list  style_table   // Modifier statements that set_interned_styles refers to
  u32       op_count      // <= 100,000
  RenderOp[op_count]
```

If `animation` is present, the client applies the whole commit inside that animation. So elements that the commit adds, moves or removes run their `transition`. An animation that the client cannot read is skipped with `FYRE-MOD-002`, and the commit is applied without it.

#### All 14 Normative `RenderOp` Mutations (`tag: u8`)

| Tag | Variant | Wire Fields | Required Client Tree Store Behavior |
|---|---|---|---|
| `0` | `reset_document` | `str url`, `opt_str title`, `bool is_from_cache`, `bool clears_saved_templates`, `u32 template_count`, `LifecycleTemplate[template_count] templates`, `SubtreeNode root` | Iteratively teardown prior tree, validate unique IDs & commit-wide `<= 500,000` node budget, install `root` as new document tree, clear stale focus if removed. `root` is always the `<body>` of the page, also if the page has written none. The client draws no element for `<body>`: it shows its children, one below the other, and applies its styles, `lang`, `dir`, `disabled` and ARIA attributes to the whole page. `url` is the address of this document. `is_from_cache` says that it did not come from the server just now. A full copy (§4.4) repeats what the document said that it copies. `templates` are the lifecycle templates in its `<head>`. `clears_saved_templates` says that the `<head>` has an element with `template="none"` (§9.3) |
| `1` | `insert_subtree` | `u64 parent_id`, `opt_u64 prev_sib_id`, `SubtreeNode node` | Validate parent exists, no duplicate IDs, and commit-wide `<= 500,000` node budget; insert immediately after `prev_sib_id` (or at index `0` when `prev_sib_id == null`) |
| `2` | `remove_node` | `u64 node_id` | Detach from parent and iteratively remove entire descendant subtree from store & `GeometrySnapshot`; clear `focusedNodeID` if inside removed subtree |
| `3` | `set_attribute` | `u64 node_id`, `str name`, `str value` | Insert or update exact-cased attribute `name`; invalidate node style cache if `name == "style"` or `attr()` references `name` |
| `4` | `remove_attribute` | `u64 node_id`, `str name` | Remove exact-cased attribute `name`; invalidate style cache if affected |
| `5` | `set_text` | `u64 node_id`, `str text` | Replace `node.textValue`; notify only affected node / parent `<Text>` |
| `6` | `set_control_state` | `u64 node_id`, `ControlState control_state`, `u64 acknowledged_edit_revision` | Reconcile authoritative control state deterministically using `acknowledged_edit_revision` (`0` = server-initiated authoritative override ALWAYS applied immediately; non-zero acknowledges client `edit_revision` so focused typing and IME composition never jump while still honoring server transforms/rollbacks — see §4.4) |
| `7` | `set_focus` | `opt_u64 node_id` | Programmatically move native focus to `node_id` (or blur if `null`), suppressing echo feedback loops |
| `8` | `set_interaction_states` | `u64 node_id`, `u32 states` | Replace `InteractionStates` bitmask (drives `:hover`, `:active`, `:focus`, `:disabled`, `:checked`) |
| `9` | `scroll_to` | `u64 node_id`, `f64 x`, `f64 y`, `bool animated` | Scroll target container to `(x, y)` (sanitizing non-finite coordinates; suppressing animation when `reducedMotion == true`) |
| `10` | `scroll_into_view` | `u64 node_id`, `u8 anchor`, `bool animated` | Bring target node into visible scroll viewport. **`anchor`:** `0 = top` · `1 = center` · `2 = bottom` · `3 = leading` · `4 = trailing` · `5 = nearest` |
| `11` | `set_resolved_styles` | `u64 node_id`, `opt_str_list statements` | Replace node's resolved VSS modifier statement list (`null` clears to fallback inline `style`) |
| `12` | `set_interned_styles` | `u64 node_id`, `u32 count`, `u32[count] indices` | Resolve each index against `RenderCommit.style_table[idx]` and set `resolvedStyleStatements` |
| `13` | `set_prepared_modifiers` | `u64 node_id`, `u8 prepared_modifiers` | Replace the byte of the node. Only this element may be built anew |

A commit is applied as a whole or not at all. If an operation names a node that the client does not have, a parent that cannot hold it, a previous sibling that is not a child of that parent, or an index outside of `style_table`, the client MUST leave its tree as it was, emit `FYRE-BRIDGE-001`, and ask for a fresh copy (§4.4). It does the same with a commit that it cannot decode.

#### All 8 Normative `FyreInputEvent` Payloads (`tag: u8`, `0..7` ONLY)

Two-way client-side attribute mutation events are **removed and FORBIDDEN**; decoders MUST reject any `InputEvent` with `tag >= 8` as `CRANE_MOCK_ERR_PARSE_FAILED`.

| Tag | Variant | Wire Fields | When Dispatched |
|---|---|---|---|
| `0` | `activate` | `u64 node_id` | Tap or click on a button or a link, Enter/Space activation |
| `1` | `edit_control` | `u64 node_id`, `ControlState control_state`, `u64 edit_revision`, `bool is_final`, `bool is_from_user` | The user changes the value of a control. `edit_revision` is a strictly monotonic per-node client counter starting at `1`, echoed in `set_control_state.acknowledged_edit_revision`. `is_final` says that the user is done with this change (see the next table). Without `is_from_user`, the client only says what the control shows already: the tab that has stayed selected when another page came (§9.1, item 4) |
| `2` | `key` | `opt_u64 node_id`, `str key`, `str code`, `bool is_down`, `u32 modifiers` | A key of a hardware keyboard goes down or up (see below). `node_id` is the element with the focus, or `null`; **`modifiers` bitmask:** `1 = Shift`, `2 = Control`, `4 = Alt/Option`, `8 = Meta/Command`, `16 = Repeat` |
| `3` | `ime` | `u64 node_id`, `u8 phase`, `str text` | The user composes a word with an input method (see below): **`phase`:** `0 = start`, `1 = update`, `2 = end`, `3 = cancel` |
| `4` | `focus` | `opt_u64 node_id` | Native focus moved to `node_id` (or blurred when `null`) |
| `5` | `hover` | `u64 node_id`, `bool is_hovering` | Pointer entered / exited node hit area |
| `6` | `custom_event` | `u64 node_id`, `str name`, `opt_str detail_json`, `bool is_from_user` | Everything else: `submit`, `dismiss`, `refresh`, `load`, `error`, and the events that a modifier or a custom view names. `is_from_user` says that a tap, a gesture or a key has caused it, right now |
| `7` | `set_validity` | `u64 node_id`, `opt_str message` | The view of a form control knows that what the user has entered is wrong, and why, as with `setValidity()` in a browser, or with `null` that nothing is. The message is in the language of the user. A form treats the control as one with `setCustomValidity()`. The message goes when the page, a script or a reset changes the value, so the view says it again. It counts for nothing while the control is `disabled`, or `readonly` where that turns its check off ([VML, Section 6.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#65-forms)) |

#### What Each User Action Sends

A client MUST send exactly these messages, and an engine MUST turn them into exactly these events. All of them bubble except `blur`. §4.5 says what a page hears of a form. There, `invalid` does not bubble either.

| The user | The client sends | The page hears |
|---|---|---|
| taps or clicks a button or a `<Menu>` with `primaryAction`, or activates it with the keyboard or an assistive technology | `activate`, after the last edit of a text control (see below) | `click`. A submit button then sends its form, and a reset button resets it (§4.5) |
| taps or clicks a link, or activates it with the keyboard or an assistive technology | The same, with the link as `node_id`, also if it is inside of a `<Text>` | `click`. If no script stops it, the engine then follows the link (§9.1) |
| types into a text control | `edit_control`, `is_final = false` | `input` |
| moves the cursor or selects text in a text control, without an edit | `custom_event` `selectionchange` with `selectionStart` and `selectionEnd` | `selectionchange`. The engine keeps the two positions as the selection of the control, without an answer |
| composes a word with an input method (IME) | `ime`, and `edit_control` with `is_final = false` for each change of the text | `compositionstart`, `compositionupdate` for each change, and `compositionend`, which has no text after `cancel` |
| leaves a text control after changing its text | `edit_control` with the same text, `is_final = true`, then `focus` | `change`, then `blur` |
| presses Return in a `<TextField>` or `<SecureField>` | `edit_control` with the same text, `is_final = true`, if the text has changed since the last one, then `custom_event` `submit` | `change`, then `submit`. Without a `key` before it, also `keydown` and `keyup` (see "Return" below). In a form, the engine decides what follows (§4.5) |
| moves a slider, or holds a button of a stepper | `edit_control`, `is_final = false`, while the thumb moves or for each step, and `is_final = true` when it is let go. Where a platform does not say when a stepper is let go, each step is final | `input`, and `change` at the end |
| switches a toggle, or picks a row, a tab, a date or a color | `edit_control`, `is_final = true`. Several rows are in the order of the list, and several days in that of the calendar | `input`, then `change` |
| chooses files in a dialog of `file_modifiers`, or with an element for files (§3.4) | `custom_event` with the name in the modifier, or `change` for `photosPicker` and for the element, and the files in `detail` (§8.2) | This event. In a form, `input` comes before it, and `change`, too, if it is not a `change` itself (§4.5) |
| opens or closes a `<DisclosureGroup>` | `edit_control`, `is_final = true` | `input`, then `change` |
| closes a sheet, cover, popover, inspector, alert, confirmation dialog, file dialog, search field or any other view that a modifier has opened | `custom_event` `dismiss` on the element with the modifier | `dismiss` |
| pulls to refresh | `custom_event` `refresh` on the element with the modifier | `refresh`. `CRANE_EVENT_REFRESHED` says when the page is done with it (see below) |
| closes a dialog for files without choosing | `custom_event` with the name of `onCancellation:`, if the modifier has one, besides `dismiss` | These events |
| does the primary action on rows of a list with `contextMenu(menu:, primaryAction:)` | `custom_event` with the name of `primaryAction:` and `{"selection": string[]}` | This event |
| cuts from a view with `cuttable(action:)` | `custom_event` with the name of `action:` | This event |
| presses a view with `onPressingChanged:`, or lets it go | `custom_event` with its name and `{"isPressing": bool}`, `is_from_user = false` | This event |
| turns the digital crown on a view with `onChange:` or `onIdle:` | `custom_event` with `onChange:` and `{"offset": number, "velocity": number}`, and with `onIdle:` and `{}` when the crown stops | These events |
| opens or closes swipe actions with `onPresentationChanged:` | `custom_event` with its name and `{"isPresented": bool}`, `is_from_user = false` | This event |
| presses a key of a hardware keyboard, holds it, or lets it go | `key` | `keydown`, or `keyup` when it goes up |

An engine dispatches `input` only if the value differs from the last one it heard, and `change` for every `edit_control` with `is_final`. It dispatches neither for one without `is_from_user`. There is no `close` event. A sheet that a navigation has opened (§9.2) sends no `dismiss`: closing it goes back in the history (§9.5).

**A Press While the User Types:** In a browser, a click takes the focus from a text control. In many toolkits it does not. So before a client sends `activate`, an `edit_control` of another control, the `custom_event` of a tap or another gesture, or the `dismiss` of what the user has closed, and before it opens the view of a `<NavigationLink template="destination">`, it ends the last edit of a text control, if the text has changed since the last end: `edit_control` with the same text and `is_final = true`. It goes by the edit and not by the focus, because a toolkit can report the focus late, and something else than the keyboard can fill a control. It sends no `focus`, because the user is still in the control, and a word that an input method composes goes on. A key that a page listens for, a drop, scrolling, a pull to refresh and the way back end no edit, as in a browser. Neither do `onPressingChanged:`, the digital crown and `cuttable(action:)`.

**`dismiss`:** Its `detail` is `{"attribute": string, "value": false, "returnValue"?: string}`. `attribute` is the one that the modifier names, such as `showSheet`, and `value` is what it should say now. A search field without `isPresented` sends `{}`, because no attribute opens it. `returnValue` is there if a form with `method="dialog"` has closed it, and its submit button has a `value` (§4.5).

**`onDismiss:`:** A sheet or a cover with `onDismiss:` sends a `custom_event` with that name and `{}` once, when it has closed, whether the user or the page has closed it. It comes after `dismiss`, and `is_from_user` is false.

**Keys:** A client sends `key` before the control with the focus uses the key, and the page cannot stop it. It MUST NOT send a key that goes into a `<SecureField>` or into a control outside the page. It sends that a key goes up only if it has sent that it went down. An on-screen keyboard sends no `key`. Return has a rule of its own.

**Return:** Many pages listen for the Return key. So they hear it from every keyboard, and can stop it, as in a browser on a phone. If `submit` comes from a control in which no `key` with `Enter` has gone down since its last `submit`, the user has pressed Return on an on-screen keyboard or in a `<SecureField>`. The engine then gives the page a `keydown` with `key = "Enter"` and `code = "Enter"` before anything follows from the `submit`, and a `keyup` after it. The client sends nothing more for that. If the page cancels the `keydown` of a Return, from whatever keyboard, the engine ignores the `submit`, with and without a form. Only the `keyup` follows.

**Composed Words:** `ime` has an empty text with `start`, the whole unfinished word with `update`, the finished word with `end`, and an empty text with `cancel`. Each comes before the `edit_control` that contains the change. If the user leaves the control in the middle of a word, the client sends `end` with the word as the user sees it, and then an `edit_control` with `is_final = true` that contains it. If another page covers this one in the middle of a word, the client sends nothing more, because the page already has the word. The engine ends the word itself: the page hears `compositionend` with the last word before the other page is shown. A field with a `format` holds a value and not a text, so it sends no `edit_control` for an unfinished word. A `<SecureField>` sends none of all this.

`activate`, `key`, and an `edit_control` or a `custom_event` with `is_from_user` give the page a user activation, as a click does in a browser. Nothing else does. An event that reports hovering, a drag over an element, scrolling, a press that can turn into scrolling, or a change of focus has `is_from_user = false`. So a modifier that sends an event by itself, such as `onAppear` or `task`, cannot open a file picker or the browser.

**Events From Styles:** Anyone who can write a style must not be able to press a button with it. An event of an element also reaches the document and the window, so a style must not be able to tell the page that the user has left it, either. A modifier that takes the name of an event MUST refuse the names that a client or an engine uses itself, with `FYRE-MOD-002`:

- **Of elements:** `click`, `dblclick`, `auxclick`, `contextmenu`, `input`, `beforeinput`, `textInput`, `change`, `submit`, `reset`, `invalid`, `formdata`, `focus`, `blur`, `focusin`, `focusout`, `DOMActivate`, `DOMFocusIn`, `DOMFocusOut`, `select`, `selectionchange`, `copy`, `cut`, `paste`, `drop`, `scroll`, `scrollend`, `wheel`, `gotpointercapture`, `lostpointercapture`, `load`, `error`, `abort`, `toggle`, `close`, `cancel`, `dismiss`, `refresh`, `success` and `failure`
- **Of the page:** `DOMContentLoaded`, `readystatechange`, `pageshow`, `pagehide`, `pagereveal`, `pageswap`, `visibilitychange`, `beforeunload`, `unload`, `popstate`, `hashchange`, `message`, `messageerror`, `storage`, `online`, `offline`, `resize`, `languagechange`, `beforeprint`, `afterprint`, `unhandledrejection` and `rejectionhandled`
- **Every name that starts with** `key`, `mouse`, `pointer`, `touch`, `drag` or `composition`

The comparison ignores the case of ASCII letters. The default name of a modifier MUST NOT be one of these either. The only exception is `refresh` for `refreshable()`, because the client sends this event anyway when the user does the same thing. `onSubmit()` in SwiftUI has no default name, so without one it is refused, too: a page could take its `submit` for that of a form. For the same reason, an engine MUST drop a `submit` that does not come from a text control.

#### All 23 Normative Host Event Kinds (`crane_mock_event_kind`)

| Value | Kind | `FYRE_WIRE_V2` Payload |
|---|---|---|
| `1` | `CRANE_EVENT_RENDER_COMMIT` | `RenderCommit` |
| `2` | `CRANE_EVENT_NAVIGATION` | `u64 tab_id`, `u8 kind (0..3)`, `str url`, `opt_str title`, `i32 entry_index`, `str entry_key`, `u8 presentation_hint (0..5)` (§9.1, §9.2), `bool is_restored`: whether this is the page that the user has left, with the same node IDs (§4.4), `opt_u64 source_node_id`: the link that has led to this new entry, or the button that has sent the form (§9.1) |
| `3` | `CRANE_EVENT_DIALOG_REQUEST` | `u64 id`, `u64 tab_id`, `u8 kind (0=alert,1=confirm,2=prompt,3=beforeunload,4=send a form again)`, `str origin`, `str message`, `str default_text` (§9.2) |
| `4` | `CRANE_EVENT_CONSOLE` | `u64 tab_id` (`0` if no page has caused it), `u8 level (0=debug,1=log,2=info,3=warning,4=error)`, `str message` |
| `5` | `CRANE_EVENT_NAVIGATION_FAILURE` | `u64 tab_id`, `str url`, `str message`, `opt_i32 status_code`, `bool is_offline` (§9.1) |
| `6` | `CRANE_EVENT_CONNECTION_STATE` | `u8 tag (0=launch,1=connecting,2=connected,3=disconnected(opt_str),4=error(NavigationFailure))` |
| `7` | `CRANE_EVENT_FONT_FACE` | `u64 tab_id`, `u64 node_id`, `str family`, `u16 weight`, `u8 style (0=normal,1=italic,2=oblique)`, `u8 display (0=auto,1=block,2=swap,3=fallback,4=optional)`, `opt_str src_url`, `opt_bytes font_bytes` *(raw SFNT binary bytes — NEVER base64 or UTF-8 string)*. `node_id` is the `<FontFace>`, or `0` for `@font-face`. `src_url` is the full address, or null if there is none or it is not valid. `family` is empty if the page has written none. Without one of the two, the client sends `error` to the element. The event comes after the commit that adds the element, and after each one that changes its `family`, `src`, `weight`, `fontStyle` or `display` (see below) |
| `8` | `CRANE_EVENT_OPEN_URL` | `u64 tab_id`, `str url`, `u8 target (0=browser,1=new window)`, `bool has_user_activation`, `opt_str window_name`: the name of the window, or null if the address always gets a new one (§9.1), `str window_features`: the third argument of `window.open`, or an empty text (§9.1) |
| `9` | `CRANE_EVENT_CALL` | `Call` (§7.4) |
| `10` | `CRANE_EVENT_MEASURE` | `u64 tab_id`, `u8 mode (0=stop,1=once,2=until stopped)` (§3.6) |
| `11` | `CRANE_EVENT_REQUEST_CANCELLED` | `u64 tab_id`, `u8 kind (0=dialog,1=call)`, `u64 id` (§7.4, §9.2) |
| `12` | `CRANE_EVENT_HOVER` | `u64 tab_id`, `bool is_wanted`: whether the page needs to know where the pointer is (see below) |
| `13` | `CRANE_EVENT_INVALID_CONTROLS` | `u64 tab_id`, `u32 count`, then `count` times `u64 node_id`, `str message`: the controls with a wrong value, in the order of the page, and what to say about each. With `count = 0`, the message on the screen goes (§4.5) |
| `14` | `CRANE_EVENT_DISMISS` | `u64 tab_id`, `u64 node_id`, `opt_str return_value`: this form closes the sheet or the dialog around it (§4.5) |
| `15` | `CRANE_EVENT_BEFOREUNLOAD` | `u64 tab_id`, `i32 entry_index`: the page that can ask before the user leaves it. This is its first entry in the history, `2147483647` if the page is outside of the history (§9.1), or `-1` if no page can (§9.5) |
| `16` | `CRANE_EVENT_TAB_DESTROYED` | `u64 tab_id`: the tab is closed, after `closeTab` or because a script has closed its window (§9.5) |
| `17` | `CRANE_EVENT_FILE` | `u64 id`, `u64 tab_id`, `str url`, `str name`, `str type`, `opt_u64 size`, `bool is_attachment`, `bool has_user_activation`: the server has answered with a file (§9.6) |
| `18` | `CRANE_EVENT_FILE_PROGRESS` | `u64 id`, `u64 tab_id`, `u64 received`, `u8 state (0=loading,1=complete,2=broken off,3=cannot be written)` (§9.6) |
| `19` | `CRANE_EVENT_NAVIGATION_STARTED` | `u64 tab_id`, `str url`, `opt_str entry_key`, `u8 presentation_hint (0..5)`, `opt_u64 source_node_id`: the tab begins to load another page (§9.1). `presentation_hint` and `source_node_id` are the same as in `CRANE_EVENT_NAVIGATION`. `entry_key` is the entry of a step through the history, or that of a page that is loaded again, and null for a new page |
| `20` | `CRANE_EVENT_NAVIGATION_ABORTED` | `u64 tab_id`, `u8 reason (0=something newer takes its place,1=stopped,2=nothing to show,3=a file,4=a failure,5=another website)`: that page does not come (§9.1) |
| `21` | `CRANE_EVENT_RESOURCE` | `u64 id`, `u64 tab_id`, `u8 part`, and what belongs to this part of a file that the client loads for a page (§8.2). `0` is what the server says: `str url`, `u16 status`, `str type`, `opt_u64 size`, `u64 offset`, `opt_str version`, `bool can_be_kept`. `1` are the next bytes: `bytes`. `2` is the end. `3` is the end without the file: `u8 reason (0=no answer,1=not allowed,2=too large,3=damaged)`. Only a font can be damaged (§10.1) |
| `22` | `CRANE_EVENT_ACTIVATED` | `u64 tab_id`, `u64 node_id`: the click of an `activate` is over, whatever comes of it (see below) |
| `23` | `CRANE_EVENT_REFRESHED` | `u64 tab_id`, `u64 node_id`, `bool has_waited`: the page is done with a `refresh`, and whether a script has said how long that takes (see below) |

**The End of a Click:** Native lists show a row as pressed until it is clear what comes of the tap. `CRANE_EVENT_ACTIVATED` says when that is: the page has heard the `click`, and what comes of it has begun.

- The engine MUST send exactly one for each `activate`, with the same `node_id`. It also comes if a script has stopped the `click`, if the link has no address or one that nobody opens (§5.3), and if the element is disabled or gone.
- Everything that the click itself has caused comes first: the commits of its scripts, and each event that the engine can send at once, such as `CRANE_EVENT_NAVIGATION`, `CRANE_EVENT_NAVIGATION_STARTED`, `CRANE_EVENT_OPEN_URL` or `CRANE_EVENT_INVALID_CONTROLS`. What a script does later is no part of it, for example when a server has answered it.
- If a script opens a dialog during the click, it waits for the answer, and what it does after that is still part of the click. So the event comes after that. If another page comes instead, the event follows right after `CRANE_EVENT_NAVIGATION`. The questions of the engine itself (§4.5, §9.5) do not hold it up.
- `click()` of a script has no such event. During a click of the user, it is a part of that one. If the tab closes during the click, nothing comes after `CRANE_EVENT_TAB_DESTROYED`.
- A client that shows what the user has pressed ends that with this event. If a `CRANE_EVENT_NAVIGATION_STARTED` has named the element before, it MAY go on until this page is there or does not come. A client that needs none of this ignores the event.

**The End of a Refresh:** After the user has pulled a view down, the spinner stays until the page has the new data. Only a script knows when that is. So the event of `refresh` has the method `waitUntil(promise)`, by the rules of [`ExtendableEvent`](https://w3c.github.io/ServiceWorker/#extendableevent-interface) (VML §6.2). This is an addition to the web, where only the events of a service worker have it.

- The engine MUST answer each `refresh` of the client with exactly one `CRANE_EVENT_REFRESHED`, with the same `node_id`. Until then, the spinner MUST stay, whatever changes on the page.
- **With `has_waited`,** a script has called `waitUntil()`, once or several times, and the last of these promises has ended, whether it has worked or not. The commits that the scripts have caused until then come first. The client MUST end the spinner now.
- **Without it,** no script has called that. Then the event comes as soon as the page has heard `refresh`, and the client ends the spinner by itself: with the next commit that changes something in the element, or at once if there has been one since the pull, and 1.5 seconds after the pull at the latest.
- `waitUntil()` MUST throw an `InvalidStateError` if the event is over and none of its promises runs any more.
- If a script opens a dialog while the page hears `refresh`, the event comes after the answer and the rest of the script. If another page comes, nobody waits any more, and the event follows right after `CRANE_EVENT_NAVIGATION`. If the tab closes, nothing comes after `CRANE_EVENT_TAB_DESTROYED`.
- In some toolkits, the page itself says whether the spinner is there, for example with `isRefreshing` in Jetpack Compose. Their clients ignore the event.

**Follow the Pointer Only When Asked:** Following the pointer over every element makes drawing and scrolling slower, and few pages need it. So a client MUST NOT do it by itself.

- A page needs the pointer while one of its rules has `:hover`, also a rule that does not apply now, or while a script listens for the pointer. The engine sends `CRANE_EVENT_HOVER` when that starts and when it stops.
- While `is_wanted` is true, the client sends `hover` for each element that the pointer enters or leaves. The pointer is over the element that a click there would reach, and over every element around it. Otherwise it does so only for an element with a modifier of its own for that, such as `onHover`. It never sends the same change twice.
- Every `reset_document` sets it back to false, also a full copy (§4.4). If the page needs the pointer, the event follows.
- After false, the engine forgets where the pointer was, because nobody says any more when it leaves an element.

**Prepared Elements:** The client prepares an element for the modifiers in `prepared_modifiers`, and for no others. Two kinds of elements MAY always be prepared: one that would lose something if it was built anew, such as what the user has typed, the focus or a scroll position, and one that has had such a modifier before. If `resolved_styles` is absent, it prepares it for those in its `style` attribute. It ignores bits without a name. An element whose byte stays the same MUST keep its view.

**One Font for Each `<FontFace>`:** A new event for an element replaces its font. A file that the client still waits for no longer counts. An element that a commit only moves gets no event and keeps its font. When an element goes for good, its font goes with it, and the engine sends nothing for that. A full copy repeats no font. When a page comes back from the history (`is_restored`), all its fonts come again, because the client may have dropped them. A client that still has the same font for the element does nothing, and sends no second `load`. The font of a stylesheet comes when its rule starts to apply, also if the rule has only been away for a while. If two fonts have the same name, weight and style, a `<FontFace>` counts before a stylesheet, and of two rules the one whose event came last. The engine does not say when a rule no longer applies, so a client MUST limit how many fonts of stylesheets it keeps for a page, for example to 100.

#### Everything Else That a Client Sends

```text
ClientProfile :=              // set_client_profile, create_tab (§2.2)
  str       dialect           // "swiftui"
  str       media_type        // "text/swiftui+vml"
  kv_list   params

DialectCapabilities :=        // set_dialect_capabilities (§6.4)
  str       dialect
  str_list  elements
  str_list  modifiers
  bool      has_signature_probe

ViewportMetrics :=            // A C struct: set_viewport
  f64       width             // In logical px/pt
  f64       height
  f64       scale_factor
  f64       refresh_rate_hz

CSSEnv :=                     // set_css_env: physical insets of CSS Environment Variables Level 1 (RTL-safe)
  f64       safe_area_top     // In logical px/pt
  f64       safe_area_right
  f64       safe_area_bottom
  f64       safe_area_left
  f64       keyboard_height

ReachabilityState :=          // set_network_reachability (§9.4)
  bool      is_connected
  bool      is_expensive
  bool      is_constrained
  str       interface_kind    // "wifi", "cellular", "wiredEthernet", "loopback", "other" or "none"

DialogResponse :=             // respond_dialog (§9.2)
  bool      accepted
  opt_str   text              // The answer to a prompt

CallResponse :=               // respond_call (§7.4)
  u8        tag               // 0 = value, 1 = error, 2 = bytes
  str       json              // Tag 0: the value that the promise gets
  str name, str message       // Tag 1: the DOMException that the promise gets
  bytes     data              // Tag 2: an ArrayBuffer

FileResponse :=               // respond_file (§9.6)
  opt_str   path              // Where the engine writes the file. Null if the client does not want it

ResourceRequest :=            // load_resource (§8.2)
  u64       id                // A number of the client
  u64       node_id           // The element that shows the file, or 0 if it belongs to no page
  u8        kind              // 0 = image, 1 = font, 2 = 3D model, 3 = video, 4 = what a playlist names
  str       url
  str       accept            // The types that the client can use, or empty for all
  opt_u64   max_bytes
  opt_str   known_version     // The version of the file that the client still has
  bool      has_range         // Only for a part of a video
  u64 offset, opt_u64 length  // With has_range. Without a length, everything from there on

WebFrame :=                   // The answer to web_frame (§8.2). Empty if the page may not show the website
  str       url               // The full address
  str       policy            // What the policies of the page say about websites inside of it
  str       referrer_policy   // "no-referrer" for example, or empty
```

### 4.3 Threading, Locking, FFI & Resource Safety Invariants

1. **Lock-Free FIFO Callback Dispatch:** Engine hosts (`crane-mock` and Crane) ALWAYS deliver delegate events (`on_event`) and invoke hooks (`dynamic_route_fn`, `probe_fn`, `input_hook`, `dialog_hook`, `call_hook`, `profile_hook`, `destroy_ctx`) **after releasing internal engine locks**, in strict FIFO order.
2. **No Re-Entrant Calls Under Client Locks:** Native client bridges MUST NOT invoke `crane_mock_host_*` or `crane_tab_*` while holding an outer mutex that a synchronous callback (`on_event` or `probe_fn`) might acquire. Real Crane explicitly returns `CRANE_ERR_WRONG_THREAD` if a tab call is issued re-entrantly from its Browser event thread (with the documented exception of `crane_tab_answer_dialog`).
3. **Calls Return at Once:** An engine MUST return from `dispatch_input` and from every other call of the client before the page has reacted to it. A script can wait for a dialog in the middle of its reaction to a tap. So the client MUST be able to send `respond_dialog` at any time, and MUST NOT put it behind calls that have not returned yet.
4. **Owned vs. Borrowed Buffers:**
   - Every `crane_bytes_t` slice passed into a callback is **borrowed** for the callback duration only; the bridge MUST decode or copy its bytes synchronously before returning.
   - Every `crane_owned_bytes_t` returned by `crane_*` MUST be freed with `crane_bytes_free(bytes)` (safe on `{NULL, 0}`).
   - Every embedder callback returning owned bytes back to Zig (`dynamic_route_fn`) MUST allocate the returned buffer via `crane_alloc_bytes(len)`.
5. **Zero Unwind Across FFI / cgo / JNI Boundaries:**
   - Unwinding a host-language panic or exception across a C ABI frame is undefined behavior / process abort (and on TUI clients leaves the terminal stuck in raw/alternate-screen mode).
   - **Rust:** Every `unsafe extern "C"` callback trampoline (`on_event`, `probe_fn`, `dynamic_route_fn`, `input_hook`, `dialog_hook`, `call_hook`, `profile_hook`, `destroy_ctx`) MUST wrap its entire body in `std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| ...))`, converting any panic into a safe fallback return (`false`, empty/error `crane_owned_bytes_t`, or structured diagnostic).
   - **Go:** Every `//export` cgo callback trampoline MUST install `defer func() { if r := recover(); r != nil { ... } }()` so Go panics never unwind across C frames.
   - **C++ / JNI:** C++ `extern "C"` trampolines MUST wrap bodies in `try { ... } catch (...)`; JNI callbacks MUST check and clear pending JVM exceptions (`ExceptionCheck` / `ExceptionClear`) before returning to native code.
   - **TUI Raw-Mode Safety:** Terminal clients MUST pair raw-mode / alternate-screen entry with RAII drop guards, panic hooks, and signal cleanup so panics or exits always restore normal terminal state.
6. **UI-Thread Isolation & Zero Blocking I/O or `runBlocking` on UI / Render / Main Threads:**
   - All UI widget and `FyreNodeStore` mutations MUST execute on the toolkit's designated UI thread/actor (`@MainActor` in SwiftUI, Compose `Main` dispatcher, Qt GUI thread, Bubble Tea `Update` loop, Ratatui main loop).
   - **Strictly FORBIDDEN on UI / Render / Main Threads:** Clients MUST NEVER execute blocking network requests, synchronous disk I/O, or blocking bridge waits such as Kotlin `runBlocking` on a Main/UI/Render dispatcher or frame callback:
     - **Calls** (§7.4), especially those that show a system dialog or read a sensor (`fyre.filePicker`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`). The answer goes back whenever it is ready, so nothing has to wait for it.
     - **Images, fonts, 3D models and videos:** The client MUST call `loadResource` (§8.2) and decode what comes on background worker threads/executors, and deliver decoded results back to the UI thread asynchronously.
     - **Tier-2 `<head>` lifecycle disk cache I/O** (§9.3) MUST perform file reads/writes asynchronously off the UI/render thread so commit application never stalls 60/120 fps frame rendering.
7. **Handle Lifetime Read/Write Guards & GC-Cycle Teardown:**
   - **UAF-Safe Native Handle Locks:** Every wrapper around a native FFI/JNI/cgo handle (`crane_mock_host_t*`, `crane_geometry_t*`) MUST guard access with a lifecycle read/write lock (`ReentrantReadWriteLock`, `std::shared_mutex`, `sync.RWMutex`, `RwLock`) or equivalent atomic lifetime barrier: regular API calls acquire a shared/read lock and verify the handle is live, while `destroy()` / `Close()` / `shutdown()` acquires an exclusive write lock, atomically zeroes/invalidates the handle, and only then invokes `crane_mock_host_destroy` / `crane_geometry_destroy` — eliminating use-after-free races on concurrent teardown.
   - **GC-Cycle Breakage on `Close()` / `shutdown()`:** Before releasing or destroying the native handle, bridges MUST explicitly unregister/clear all registered engine callbacks (`setDelegate(null)`, `setDialectCapabilities(..., null)`, `setInputHook(null)`, etc.) so `destroy_ctx` fires deterministically and breaks cyclic references between native handles and host-language closures / GC roots.
8. **Deterministic GPU, Font, CSS & Network Resource Hygiene:**
   - Every dynamically allocated GPU texture (decoded `<AsyncImage>` textures), toolkit stylesheet object (e.g., GTK `CssProvider`), and font atlas rebuild (`ImFontAtlas`, `CoreText` descriptors, `QFontDatabase` entries) MUST have bounded, deterministic eviction and deallocation.
   - A client has no HTTP client of its own. Everything that a page shows comes from the engine (§8.2).
   - GPU texture uploads/evictions, `CssProvider` swaps, and `ImFontAtlas` rebuilds MUST occur strictly **outside** locked render / frame-recording passes (preventing GPU driver traps, texture leaks, and unbounded CSS provider accumulation).

### 4.4 Atomic Commits, Incremental Reconciliation, Stack Safety, Memory Pressure & Application Lifecycle

1. **Commit Sequencing & Repair:**
   - `commit.sequence == 0` MUST be rejected as invalid (`FYRE-BRIDGE-001`).
   - A commit that starts with `reset_document` is a full copy of the page. The client MUST accept it with any number that is newer than the last applied one, and goes on counting from there. A number is newer if it is greater, or if it is `1` and the last applied one is `UInt64.max`. The first commit of a tab is such a copy.
   - Every other commit MUST have the next number: `(lastAppliedSequence == UInt64.max) ? 1 : (lastAppliedSequence + 1)`.
   - A commit with a number that has already been applied is ignored.
   - If a number is missing, or a commit cannot be decoded or applied (§4.2), the client MUST emit `FYRE-BRIDGE-001`, keep its tree, and call `host.requestResync(tabID)` once. If the commit cannot be decoded, the tab is the one that the host names next to the message. The engine answers with a full copy. Until it arrives, the client drops every other commit of the tab without another request. After 5 seconds without a copy, it asks again.
2. **Iterative DFS Stack Safety (Depth >= 2,000):**
   - `FYRE_WIRE_V2` encoding/decoding, `SubtreeNode` cloning, `FyreNodeStore` insertion/teardown, and copying a page MUST use **explicit heap stacks** — never unbounded call-stack recursion — so trees at depth **2,000+** succeed cleanly on mobile threads with small stack limits (512 KB–1 MB).
   - **Nesting Limit:** Most toolkits draw an element inside the one around it, on the stack of the main thread. So a client MUST draw 50 plain containers, such as stacks, inside each other, counted from the children of `<body>`, and MUST NOT draw an element that has 50 or more elements around it. Text nodes do not count. What a sheet, a popover or a pushed view shows is counted from its own start. A client MAY stop earlier where elements inside each other need much more of the stack or of the time than a plain container, or where the toolkit cannot show them, such as a button in a button or a picker in a picker. It leaves out the element with all that is in it, and emits `FYRE-VIEW-002` with the depth of the page and the place of the element. The client decides this again after every update: an element for which there is room again MUST come back. It MUST NOT crash.
3. **Intra-Subtree Duplicate ID & DAG Rejection:**
   - Before inserting a `SubtreeNode` (in `ResetDocument` or `InsertSubtree`) or encoding a shared-reference in-memory tree to `FYRE_WIRE_V2`, clients MUST run an iterative `seenIDs` check. Duplicate `NodeID`s within a subtree or DAG cycles MUST be rejected in O(N) without exponential expansion or corrupting existing parent pointers (`FYRE-BRIDGE-001`).
4. **Incremental Reconciliation Invariants (No Full-Tree Teardown):**
   - Native UI widgets MUST be keyed by stable `FyreNodeID` and reconciled **in place** on every incremental commit (`!documentReset`).
   - Clients MUST **NEVER** tear down and recreate the native widget tree on:
     - Incremental `RenderCommit` batches (`InsertSubtree`, `RemoveNode`, `SetAttribute`, `RemoveAttribute`, `SetText`, `SetControlState`, `SetFocus`, `SetInteractionStates`, `SetResolvedStyles`, `SetInternedStyles`),
     - Raw `Hover`, `Focus`, or `Key` input events, or
     - Shell chrome state transitions such as switching Source Inspector tabs or toggling diagnostic overlays.
   - **No `navigate()` / Full `ResetDocument` on Form Control Edits:** Clients and showcase route handlers MUST **NEVER** call `navigate()` or emit a full `ResetDocument` in response to form control edits (`TextField`, `Toggle`, `Checkbox`, `Slider`, `Stepper`, `Picker`, `DatePicker`, `ColorPicker`). Doing so wipes active keyboard focus, destroys IME state, causes visual flicker, and pollutes back-stack history. Form edits MUST propagate exclusively via `InputEvent.EditControl` (`tag = 1`, carrying monotonic `edit_revision`) and reconcile via targeted incremental `RenderOp`s.
5. **Typing:**
   - A text control counts its edits: `local_edit_revision` goes up by one with each `edit_control`, which carries it. Moving the cursor or the selection sends none.
   - The engine answers every `edit_control` with a `set_control_state`. Its `acknowledged_edit_revision` decides what the client does with it:

     | `acknowledged_edit_revision` | The value | The client |
     |---|---|---|
     | `0` | The page has set it by itself. | shows it |
     | less than `local_edit_revision` | It answers an older edit. | ignores it |
     | equal to `local_edit_revision` | It answers the newest edit. | shows it, if it differs from what the user sees |
     | greater than `local_edit_revision` | The client has built the element anew, for example after "back". | shows it, and goes on counting from that number |

   - Where the value is the same as what the user sees, the client MUST NOT touch the text. It changes the selection only if `acknowledged_edit_revision` is `0` and the value has positions: then the page has selected something. An answer to an edit never moves the cursor in a text that stays the same.
   - A new text without positions puts the cursor at its end, as in a browser.
   - The client MUST NOT compare texts, or use the time, to find out what a value answers. Only the number says that. A text that comes from an attribute has no number, so [VML, Section 6.3](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#63-strictly-unidirectional-presentation--control-events-no-two-way-binding) has a rule of its own for it.
   - The unfinished word that a user composes with an input method (IME) can already go to the engine in `edit_control`, between `ime` with `start` and `end`. The page then gets `input` events with `isComposing`, as in a browser. During that time, a new value waits until the word is finished. If the client sends a new edit at the end of the word, only a value with `0` is still shown then, because the engine answers the new edit.
   - A full copy of the page (`reset_document`) contains every element that the page still has under the same node ID. An engine MUST NOT use a node ID again for another element of the same tab. So such an element keeps its view, its focus, its text and its numbers. If the engine has not answered the newest edit yet, the client ignores the value in the copy and waits for the answer.
   - When the user goes back to a page that the engine has kept (§9.1), it sends what a full copy has, in a commit of its own, and a navigation event with `is_restored`.
   - If the `root` of the copy has the same node ID as before, it is still the same page. Then the client keeps everything that belongs to the page, such as its files (§8.2), and makes no picture of it for going back. With any other `root`, the user is on a new page, even if the client was waiting for a copy.
   - The answer may have been in the commit that got lost. So the commit with the copy also has, after `reset_document`, a `set_control_state` for each control that the user has edited, with the number of the newest edit that the engine knows. The client treats it like every other answer.
6. **Durable Unidirectional Property Sync on Retained Toolkits:**
   - Retained and declarative-property UI toolkits (e.g., Qt Quick / QML, GTK 4, WinUI 3, AppKit/UIKit) MUST synchronize downward host `RenderCommit` state into native control properties and modal visibility using **durable declarative downward expressions or guarded property sync** (such as QML `Binding` objects or `onIncomingChanged` guards), while dispatching user interactions strictly **upward** via standard DOM events (`EditControl` / `CustomEvent`).
   - Clients MUST **NEVER** perform two-way client-side DOM attribute writebacks, AND MUST **NEVER** use destructive one-shot imperative property assignments (e.g., QML `checked = ...`, `value = ...`, or `visible = ...` that silently overwrite and break a declarative downward binding expression), which bricks interactive controls or prevents modals/dialogs from reopening after the first interaction or `Escape` dismissal.
7. **Scoped Layout Isolation & Exact Key Event Consumption:**
   - **Scoped Layout Isolation:** Nested layout containers (`Box`/`ZStack`, `Row`/`HStack`, `Column`/`VStack`, `Grid`) MUST isolate their layout scopes cleanly so parent scope properties or receivers (such as Compose `BoxScope`, `RowScope`, `ColumnScope` alignment/weight modifiers) NEVER leak into nested descendant containers of a different layout type.
   - **Exact Key Event Consumption:** Native keyboard handlers MUST mark handled key events as consumed at the target control/scope and MUST NOT let a single keystroke bubble up through `N` ancestor container handlers — preventing `N×` duplicate character entry, `N×` shortcut firing, or `N×` `InputEvent.Key` amplification.
8. **Memory Pressure & Storage Flush:**
   - Clients MUST expose `handleMemoryPressure(level)` (`0 = warning`, `1 = critical`) forwarding `notifyMemoryPressure(level)` to the host AND trimming client-side caches (`ModifierParser` LRU, `FyreImageLoader` decoded cache, `NavigationCoordinator` covered pages, and `FyreNodeStore.shrinkIfNeeded()`). The files that the user has given to a covered page MUST stay (§8.2), because the engine can still have this page with its scripts.
   - Clients MUST expose `flushStorage()` (wired to app backgrounding / termination hooks) calling `host.flushStorage()` and flushing pending Tier-2 `<head>` lifecycle cache writes.
   - On a desktop, an app is often not in the background when the user is in another one, and not before it ends, either. There, the client MUST do this when the app loses the focus, and once more when it ends. Many pages store something when they hear that they are hidden. So at the end, the client first calls `setVisibility(tabID, false)` for every tab, and waits until the engine has done that and has written. It SHOULD NOT hold the app for more than a second.
9. **Multi-Window Coordination (`FyreWindowCoordinator`):**
   - On multi-window conformance classes (desktop, tablet, spatial), `FyreWindowCoordinator` tracks open secondary scenes/windows spawned via `window.open` (`CRANE_EVENT_OPEN_URL` with `target = 1`), and their names (§9.1). On single-window targets (TV, wearable, TUI), window-open requests MUST degrade gracefully to in-place navigation or host delegate callback.
10. **Deep-Link Sanitization (`FyreDeepLinkConfiguration` & `FyreDeepLinkRouter`):**
    - Incoming Universal Links, App Links, and custom URL schemes MUST pass through `FyreDeepLinkConfiguration.resolve(url)`:
      - Always reject `javascript:`, `vbscript:`, `data:`, null bytes (`\0`, `%00`), ASCII control bytes (`< 0x20`, `0x7F`), backslashes (`\`, `%5c`), and in a custom scheme also `.` and `..` segments.
      - Reject userinfo (`user:pass@`) and port overrides on custom-scheme rewrites (`customSchemeToOrigin`).
      - Accept only addresses of the app's own sites (§9.1), and custom schemes that the app maps to one of them.
      - Rejected deep links MUST emit `FYRE-NAV-003` and MUST NOT navigate.
    - Clients MUST NOT pass a raw incoming address to a page, and MUST NOT offer a page-level modifier, event or script hook that receives one or chooses which window receives it. An incoming address reaches a page only as a navigation to the URL that `FyreDeepLinkConfiguration.resolve(url)` returns.
11. **Bounded Restorable Session State (`FyreRestorableSessionState`):**
    - The system ends an app that waits in the background when it needs the memory, and opens its windows again later. As in a browser, a window then has its whole history again: the page in front, every page behind it, what the user has typed there, and where they have scrolled to (§9.1). Clients SHOULD persist `{ schemaVersion, url, title, history, stacks }` for that, where the system keeps the state of a window (e.g., `@SceneStorage`, `SavedStateHandle`, session JSON). `history` is what `saveTab` returns, and only the engine can read it. `stacks` is what the client knows of its native pages: for which entries each one stands, how it was opened, its title, in which stack it is, and all sheets and covers that are in front of each other (§9.2).
    - The client MUST save again when the app goes to the background. What the user has typed last has to be with the engine before that. A desktop often reads the state of a window before it tells the app that it ends. There, the client MUST save a moment after the user has typed, and when the app loses the focus.
    - Encoded state MUST be hard-capped at **64 KiB (`65,536` bytes)**. If there are too many native pages, the client leaves out the oldest ones. All room that is left belongs to `history`. On restore, clients MUST validate `schemaVersion` and check that every address belongs to one of the app's own sites (§9.1), dropping corrupt or oversized payloads cleanly with `FYRE-NAV-003`. If the engine cannot read `history`, the client opens `url`.
    - `history` and `stacks` say where the user was and what they have typed. The client MUST NOT write any of it into a log, give it to a page or to system search, or send it to another device. When the user continues on another device, that one only gets the address and the title.
    - A restored or continued URL MUST also pass `FyreDeepLinkConfiguration.resolve(url)`. Clients MUST NOT offer a page to system search, or hand the query or the fragment of its URL to another device, unless the app opts in.

### 4.5 Forms

[VML, Section 6.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#65-forms) says what `<WebForm>` does for a page and its user. The engine does the work, because it has the document and the values. It MUST follow [Section 4.10 of the HTML Standard](https://html.spec.whatwg.org/multipage/forms.html), except where VML or this section says something else. Where Chrome, Firefox and WebKit do something else than the standard, the engine MUST do what they do, because this is what pages count on. If they disagree, most of them count, and the standard only decides a tie. A client MUST NOT collect, check, reset or send the values of a form itself. It draws a `<WebForm>` as a group without a look of its own, tells what the user does (§4.2), and does what this section says.

#### What Each Element Is

The manifest says it (§3.4). For the algorithms of the standard, that means:

| In the manifest | In the standard |
|---|---|
| `form_role = 1` | A `form` |
| `form_role = 2` and the schema `text` | An `input` with the `type` that the element has. With `value_is_secret`, one with `type="password"`. If it is `multiline`, a `textarea` |
| `form_role = 2` and `checked` | An `input` with `type="checkbox"` and the value `true`. The value says whether it is on, so it names no other |
| `form_role = 2` and `selection` or `multi_date` | A `select`. The values in the `ControlState` are its selected options. They are sent in the order of the rows: the engine looks for each one in the `tag` and the `id` of the elements inside, and in the text of an element without a `tag`. One that it does not find comes at the end. A disabled row is not sent, as a disabled `option` in HTML |
| `form_role = 2` and `numeric` | An `input` with `type="range"` |
| `form_role = 2` and `date` | An `input` with `type="datetime-local"`, `"date"` if it is `day_only`, or `"time"` if it is `time_only`, with `step="1"` if it also has `seconds` |
| `form_role = 2` and `color` | An `input` with `type="color"` and `alpha` |
| `form_role = 2` and `json` | A form-associated custom element whose submission value is the JSON. With `sends_each_member`, it is one with a `FormData` of the members, under the names of [VML, Section 6.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#65-forms). `required` is wrong without a value |
| `form_role = 3` | A `button`. But without `type="submit"` or `type="reset"`, it has `type="button"`, and not `submit` as in HTML |
| `form_role = 2` and `files`. Also `form_role = 0`, or `3` with `type="button"`, and one of `file_modifiers` in the `style` attribute | An `input` with `type="file"` |
| `disabled` on any element (§3.4) | A `fieldset` with `disabled` around everything in it |

- The attributes in VML 6.5 have the same names in every dialect. So the engine reads them itself, and the manifest does not list them.
- **`hidden`:** A control that has the attribute `hidden` itself is never checked, does not count for the Return key, and can have the name `_charset_`, as with `type="hidden"` in HTML. In all else it stays what the table says. If only an element around it has `hidden`, it is a control like any other.
- **Ranges:** A number or a date is never outside of its range (§3.4), so it is never wrong because of it. A value between two steps stays where it is, because the toolkit shows it there. Only a text with `type="number"` can have one of these mistakes.
- **Scripts** find the properties and methods of the element in the right column, but not its class. `type` is the word that HTML has for it, such as `checkbox`, `range` or `select-one`. The engine does not know the choices of a selection. So there is no `options`, and it does not check whether there is a choice for a value. For `required`, a single empty value counts as nothing, like the placeholder of a `select`, also in a list. The property `value` is the first selected row in the order of the page, also if it is disabled.
- **Clicks of a script:** `click()` on a toggle, a button or a link does the same as in HTML. The page hears `click`, and the toggle has already switched by then. If a listener cancels the `click`, the toggle goes back. Otherwise, the page hears `input` and `change` from the toggle, the button sends or resets its form, and the engine follows the link (§9.1). On a disabled element, `click()` does nothing. `dispatchEvent` does all this, too, if the event is a `click` and a `MouseEvent` or a `PointerEvent`. With a plain `Event`, the listeners hear it, and nothing else happens. There is one difference between the two: an event of `dispatchEvent` also arrives at a disabled element. It switches a disabled toggle, as in all browsers, but never presses a disabled button or link. When the user switches a toggle, there is no `click` (§4.2).
- An element that a script defines with `customElements.define` and `formAssociated` takes part as in the standard. Its class extends `VMLElement`.
- `elements` returns a `VMLFormControlsCollection`, a subclass of `HTMLCollection`. Interfaces without HTML in their name are the ones of the standard: `FormData`, `SubmitEvent`, `FormDataEvent`, `ValidityState`, `RadioNodeList` and `ElementInternals`. Where one of them names an `HTMLElement`, as `submitter` does, it is an `Element` here.

#### The Text in a Field and Its Value

The `ControlState` has the text that stands in the field. What a script and the form get can be different:

1. With `type="email"` and `type="url"`, the engine takes the spaces around the value away, as the standard says, and writes the domain of an email address with ASCII letters only (`ada@xn--bcher-kva.example`). But it MUST NOT send this value as the answer to an edit, because letters would vanish while the user types.
2. With `type="number"`, a client sends a number like `1234.5`, whatever the number format of the user is, and shows it in that format. It sends no positions with it. Anything else, such as a single `-`, it sends as it was typed. Then the value is empty, and the control has `badInput`.
3. A format of the dialect, such as `format="percent"` in SwiftUI, stays in the client in the same way. The `ControlState` has the value: `0.25`, and a date as in §3.4.
4. When the page changes the `type`, the engine fits the text to the new one, as the standard says, and sends it with `set_control_state`. A name is no number, so the field is empty after a change to `number`, and nothing is wrong with it.

#### The Return Key

A client sends the same with and without a form (§4.2). When `submit` comes from a text control that belongs to a form, the page does not hear it. Instead, the engine submits the form implicitly from this control, as the standard says: it clicks the first submit button. Without one, it submits the form if no other field counts. So the page hears one `submit`, from the form, with the right `submitter`.

- The fields that count are the text controls that are not `multiline` and do not have `hidden` themselves.
- If the page cancels the `keydown` of this key, nothing happens (§4.2).
- If the same key also presses a button, such as one with `keyboardShortcut(.defaultAction)` in SwiftUI, the client sends the last edit of the field, if its text has changed, and then the `activate` of the button. It MUST NOT send `submit`, or the form would be sent twice. An event with a name of its own, such as that of `onSubmit(action: saved)`, still comes.
- In an alert, some systems answer this key themselves: on an iPhone, it goes to the next field, or presses a button of the alert. Then the client sends no `submit`, only the last edit of the field and the `activate` of the button.
- On a TV (`input` is `focus`), this key is the way out of a field, and mostly another field follows. So if the form has a submit button, the engine does nothing there.
- In a `multiline` control with a form, `submit` does nothing.
- Without a form, the page hears `submit` from the control, as a `CustomEvent`. The `submit` of a form is always a `SubmitEvent`.

#### Wrong Values

When the values of a form are checked before it is sent, or when a script calls `reportValidity()`, the engine sends `CRANE_EVENT_INVALID_CONTROLS`. It has every wrong control whose `invalid` event the page has not cancelled. If there is none, the engine sends nothing. The event comes after the commits with all that the page has changed until then, so that a page can first open what is closed.

1. The client takes the first control that it can show. It scrolls to it, also if it has to build the row of a long list first. It gives it the focus if it can have one, and reports that with `focus`. It shows the message at the control, or in an alert where the platform has no better place. The focus that such an alert takes from the control and gives back is not reported. A screen reader goes to the control, too, and reads the message. If the focus alone would choose a value, as with the segments of a `<Picker>` on an Apple TV, the control gets neither this focus nor that of a screen reader, because a client MUST NOT choose for the user. The screen reader reads the message in the alert.
2. The message stays until the user changes the value or leaves the control, until the element goes, or until the next event of this kind in the tab. The engine sends one with `count = 0` as soon as one of the controls in the last event is no longer wrong without an edit by the user, for example after `reset()`.
3. A client cannot show a control if it, or an element around it, has `hidden`, if it is in a sheet, a section, a tab or another view that is not open, or if a sheet or a cover is on top of it. It MUST NOT open or close anything by itself, because only the page decides that. For each of these controls it emits `FYRE-FORM-001`.

**The length of a text** (`minlength` and `maxlength`) only counts once the user has typed it, as in HTML. If the page then writes the same text into the attribute, as live pages do after each letter, it is still the user's. It is not any more as soon as the page writes another text, a script sets the property `value`, or the form is reset.

**The texts** come from the client, because it speaks the language of the user, and scripts read them with `validationMessage`. The client MUST give all of them in `validation_messages`. The engine puts the values in the place of the names in braces, and writes numbers for the `locale` of the window. Each text has to fit every number, because there are no plural forms. If a control has several mistakes, the first one in this table counts. A text from `setCustomValidity()` comes before all of them.

| Key | The mistake | Names |
|---|---|---|
| `badInput` | The text is no number | |
| `valueMissing` | A text is empty | |
| `valueMissing.checked` | A toggle is off | |
| `valueMissing.selection` | Nothing is selected | |
| `valueMissing.files` | No file is chosen | |
| `typeMismatch.email` | The text is no email address | |
| `typeMismatch.url` | The text is no address with a scheme, such as `https:` | |
| `patternMismatch` | The text does not fit the `pattern`. A `pattern` that the engine cannot read, or that takes too long, is ignored, and the console says so | |
| `patternMismatch.title` | The same, and the control has a `title` | `{title}` |
| `tooLong` | The text is too long | `{maxlength}`, `{length}` |
| `tooShort` | The text is too short | `{minlength}`, `{length}` |
| `rangeUnderflow` | The number is too low | `{min}` |
| `rangeOverflow` | The number is too high | `{max}` |
| `stepMismatch` | The number is between two steps | `{nearest}`: the nearest number that is right |

#### Where a Form Is Sent

1. **Addresses:** A form can go to `https`, `http` and `mailto`, which the system opens (§9.1). With every other scheme, nothing is sent. Neither is a `post` to `http`, unless the page itself comes from `http` on the same computer (§5.3), and nothing goes to an address with a user name or a password (§5.3). The engine MAY refuse an address that is longer than 2 MiB.
2. **`get` to another website** is a link: the engine sends `CRANE_EVENT_OPEN_URL` with `target = 0` (§9.1).
3. **`post` to another website:** The engine sends the data and looks at the answer. A redirect to one of the app's own sites navigates the tab. A redirect to another website ends in `CRANE_EVENT_OPEN_URL` with `target = 0`. But if the data has to go on with it, as with `307` and `308`, the engine sends it there itself first, and looks at that answer. A file goes to the user (§9.6). A page is not shown, and nothing changes for the user. The console says so, also for an error status. If the other website does not answer at all, the engine sends `CRANE_EVENT_NAVIGATION_FAILURE`.
4. **An own site** can answer with `422` and the same form, to say what is wrong: a page is shown whatever its status is (§9.1). After `post`, the answer is an entry of its own in the history, also if it has exactly the address of the page with the form. So "back" leads to the form as it was. By the standard, the answer would take the place of that page, but no browser does that. After `get`, it does (`presentation_hint = 2`), as in Firefox and WebKit. The answer also takes the place of a page that passes the user on, for example to a payment: a script sends its form before the page has finished loading. If the user has sent the form, or a script right after a tap, the page stays in the history, as in Chrome and WebKit. If a form with `get` leads to the page that is there already, and the new address has a fragment, the engine sends nothing. It only changes the fragment, as after a link. An own site can also answer with a file, such as an export. Then the form stays as it is (§9.6).
5. **`target`:** `_self`, `_parent` and `_top` are the tab itself. `_blank` opens the answer in a new window, and any other name in the window with this name, as `window.open` does (§9.1). Both only work with `get`, and only if no control with `value_is_secret` is part of the data. Otherwise, the answer comes in the same tab, because a new window only gets an address.
6. **`Content-Security-Policy`:** `form-action` and `sandbox` in this header of the page work as in a browser. A form only goes to an address that `form-action` allows, also with `mailto:` and after each redirect. With `sandbox` and without `allow-forms`, nothing sends a form of the page, and the page hears no `submit`. Only after the method `submit()`, it hears `formdata`, as in Chrome and WebKit.
7. **More than one plan:** A form goes out when the scripts that run right now are done. The address of a link, and one that a script opens with `location.href`, `location.assign()` or `location.replace()`, wait for that, too, and so do `location.reload()` and a step through the history, such as `history.back()`. Of all that leads the tab elsewhere, only the last one counts, also if that is another website. So if a script loads the page again in `submit`, the form goes out. By the standard, the reload would win, but Chrome and WebKit send the form, and Firefox does most of the time. A form for another window and a mail go out in any case, and another place on the same page comes at once.
8. **A step through the history** counts more than a plan. If it leads to another page, nothing else happens, whatever comes first, as in Chrome and Firefox. WebKit sends a form that comes after the step, and does not take the step. Only an address or a reload that a script plans after the step, and right after a tap, counts more, as in Chrome and WebKit. If the step leads to another entry of the same page, the page hears `popstate`, and a form then still goes out. By the standard, its data would be lost, but Chrome and Firefox send it. An address only opens if a script has planned it after the step, and a reload then takes the place of the step.
9. **`mailto:`:** With `post`, the data is the text of the mail. The engine encodes all its signs, such as `&` as `%26`, as every browser does. By the standard, a mail app would lose everything after the first `&`. With `get`, the data takes the place of the headers in the address, and a space is `%20`, as the standard says. Browsers write `+` there, and many mail apps then show it.

Whenever the engine does not do what the page has asked for, it says why with `CRANE_EVENT_CONSOLE`, as an error.

#### Never Twice Without Asking

An engine MUST NOT send a `post` a second time without asking the user, because an order could then happen twice. It asks with `CRANE_EVENT_DIALOG_REQUEST` and `kind = 4` (§9.2):

- when the user or a script reloads a page that came from a `post`,
- when the user presses "Retry" after such a navigation has failed: `retry(tabID, true)`,
- when the user loads a file again that such a form has asked for: `retryFile(fileID)` (§9.6),
- when the user goes back to such a page, and the engine has neither the page (§9.1) nor its answer in the cache.

If the user says no, everything stays as it is. After "back", the engine then sends `CRANE_EVENT_NAVIGATION` for the page that stays, and the client shows this page again, without a banner (§9.1). `retry(tabID, false)`, which a client calls when the network returns, never sends a `post` and never asks. If the page goes while the question is open, the engine sends `CRANE_EVENT_REQUEST_CANCELLED`. The data is only in memory, and an engine MAY drop old data when it needs too much. Then it opens the address with `get`. A window that the system restores opens the address with `get`.

#### `method="dialog"`

The engine checks the values, the page hears `submit`, but no `formdata`, as in Chrome and WebKit, and the engine sends `CRANE_EVENT_DISMISS`. The client closes the innermost sheet, cover, popover, inspector, alert or confirmation dialog around the form, as if the user had closed it. It does so even where the user cannot, as with `interactiveDismissDisabled()` in SwiftUI. It sends `dismiss` with `is_from_user = false`, and puts the `return_value` into `detail`, if there is one (§4.2). It is the `value` of the button. If a script sends the form without a button, it is an empty text, as in every browser. As always, the client changes no attribute itself.

- If it has closed in the meantime, as an alert does after every tap, the client does nothing.
- If a navigation has opened the sheet or the cover (§9.2), closing it goes back in the history, as always. Then nobody hears the `return_value`.
- If there is nothing around the form, nothing happens.

#### Files

- The user chooses files with one of `file_modifiers` (§3.4), such as `fileImporter` or `photosPicker`. The client sends the event of the modifier as always, with the files in `detail` (§8.2), and nothing more. If the element is a file field with a form, the engine makes these files its value, also when there are none any more, because the user has taken all photos away. An event without files changes nothing if `success` is false or if it has texts. Files that the user drops or pastes on the same element count, too.
- The page first hears `input` and `change` from the element, and then the event of the modifier. The event of `photosPicker` and of an element for files is a `change` itself, so the page hears `input` and then this one.
- A script finds the files in the property `files` of the element, and can set it, as on a file field in HTML. `reset()` takes the files away, and the client hears that with `set_control_state` (§4.2).
- While the engine sends the form, it reads the files with `fyre.files` `read` (§8.2). If one of them is no longer there, it sends nothing but `CRANE_EVENT_NAVIGATION_FAILURE`. Because the server has got nothing then, `retry(tabID, true)` reads them again without a question, and `retry(tabID, false)` does nothing. If the tab goes to another page meanwhile, the reading ends with `CRANE_EVENT_REQUEST_CANCELLED`.
- A `type` of a file with anything but printable ASCII characters counts as none, so that nobody can add a header to the data with it.
- The files stay as long as the page (§8.2). When it is built again, for example after a reload or in a restored window, there are none.

#### What a Client Does by Itself

- **`maxlength`:** A text takes no more characters than that, also from the clipboard. The client reads the number by the [rules for parsing non-negative integers](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#rules-for-parsing-non-negative-integers): `10px` means 10, and with `-1` or without a number there is no limit. It counts UTF-16 code units, as a script does. A word that the user composes with an input method is only cut when it is finished.
- **`readonly`** on a text or a date: the user can read, select and copy the value, but not change it.
- **`type`** chooses the on-screen keyboard. With `email` or `url`, the client also switches off capital letters and autocorrection, as browsers do. **`autocomplete`** of the control, or else of its form, says what the system can offer, such as a name or a saved password, and with `off` it offers nothing. A modifier for the same thing wins, such as `keyboardType` or `textContentType` in SwiftUI.

---

## 5. VML Client-Side Parsing, Sanitization & Responsibility Boundary

### 5.1 Crane Core vs. Native Client Parsing Boundary

Conformant clients backed by Crane or `crane-mock` MUST NOT write a duplicate general-purpose VML parser. Responsibility is strictly partitioned:

| Parsing / Validation Concern | Owner | Notes |
|---|---|---|
| Full VML tokenization, entity decoding, DTD rejection, `<vml>`/`<head>`/`<body>` envelope parsing | **Crane / `crane-mock`** | Exposed via `crane_vml_parse_ex` and `LocalVMLMockHost` |
| Live DOM tree, `<script>` execution, incremental diff generation, `RenderCommit` emission | **Crane / `crane-mock`** | Native client only mirrors `RenderOp`s |
| What belongs to a form, whether its values are right, and what it sends (§4.5) | **Crane / `crane-mock`** | The client shows what is wrong |
| Cold-start Tier-2 / Tier-3 `<head>` lifecycle template parsing before engine/network boot | **Client calling `crane_vml_parse_ex(..., extract_envelope = true)`** | Reuses `crane-mock`'s exact VML parser — zero duplicate parsers! |
| Attribute value typing & bounds sanitization (`NaN`, `±Inf`, ranges, URL schemes) | **Native Client (`SafeAttributes`)** | Emits `FYRE-ATTR-001` on invalid values. The engine reads and reports the value and the range of a control (§3.4) |
| Exact case-sensitive tag lookup, typo suggestions, slot lookup, view fault isolation | **Native Client (`FyreElementRegistry` & Renderer)** | Emits `FYRE-TAG-001..004`, `FYRE-VIEW-001..002` |
| Native `style="..."` & resolved VSS statement modifier parsing | **Native Client (`ModifierParser`)** | See §6 |

### 5.2 Cold-Start `<head>` Envelope Extraction

To render branded `launch`, `connecting`, `disconnected`, and `error` templates before the network or Service Worker responds (Tiers 2–3 in §9.3), the client extracts lifecycle templates by invoking `crane_vml_parse_ex(vml, &next_id, /*extract_envelope=*/true, &wire, &err, &line, &col)` (or its bridge wrapper). Only **direct child elements of `<head>`** carrying `template="launch" | "connecting" | "disconnected" | "error"` are extracted as lifecycle templates (VML §5.3). Extracted templates MUST be genuinely rendered through the client's VML/VSS renderer rather than discarded in favor of hardcoded native fallback cards (§9.3).

### 5.3 `SafeAttributes` Sanitization Contract

Native UI toolkits frequently assert, trap, or exhibit undefined layout behavior when handed `NaN`, `±Infinity`, negative dimensions, inverted ranges (`min > max`), or dangerous URLs. Every client MUST centralize attribute parsing behind a `SafeAttributes` helper enforcing:

1. **Finite Numbers:** Parse decimal numbers after trimming surrounding ASCII whitespace; reject `NaN`, `Infinity`, `-Infinity`, hex floats, and non-numeric strings with a `FYRE-ATTR-001` warning and safe default fallback.
2. **Non-Negative Extents:** Dimensions (`width`, `height`, `spacing`, `cornerRadius`, `lineWidth`, `padding`) MUST clamp or reject negative/non-finite values (`FYRE-ATTR-001`). Every finite length beyond ±100,000 points, of an attribute or a modifier, MUST be limited to that. A larger one can overflow the layout of the platform and end the app.
3. **Safe Closed Ranges:** Both ends of a range are attributes of their own, such as `min` and `max`, for numeric range controls (`<Slider>`, `<Stepper>`, `<Gauge>`) as for all others. No attribute holds the range syntax of a language (`in="0...100"`). If the bounds are inverted (`min > max`), the range MUST still be safe. For a control with a `ControlState`, the engine swaps them and sends the warning (§3.4). For all others, such as `<Gauge>`, the client does both, with `FYRE-ATTR-001`.
4. **Addresses:** A client MUST parse each address with the [WHATWG URL algorithm](https://url.spec.whatwg.org/), relative to the document that it is written in, and check the result. In a modifier, that is always the page, because the engine completes every relative address of a stylesheet before the client gets the statement ([VSS, Section 6.2](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md#62-addresses-in-a-modifier)). It MUST NOT search the text for `..` or `//`: `../logo.png` and `//cdn.example/a.png` are ordinary addresses. The engine has this algorithm and offers it as `crane_resolve_url(address, base)`, which needs no tab and works on every thread. It returns the full address in its normal form, its scheme, host and port, and whether it has a user name or a password, or it says that the address is not valid. So every client reads an address exactly as the engine does.

   | Used for | Allowed |
   |---|---|
   | A page (`<NavigationLink>`, a deep link, a restored session) | The app's own sites (§9.1) |
   | A link (§9.1), checked by the engine, and what comes with `CRANE_EVENT_OPEN_URL` | `https`, `http`, `mailto`, `tel` |
   | `<WebForm>`, checked by the engine (§4.5) | `https`, `http`, `mailto` |
   | `<ShareLink>`, `fyre.share` | `https`, `http` |
   | An image | `https`, and `data:` with a raster image |
   | A font | `https`, and `data:` with a font |
   | A 3D model | `https` |
   | A video | `https` |
   | What the playlist of a stream (HLS) names: a part, its start, a key, or another playlist | `https`, and `data:` of any type |
   | A website inside of a page, checked by the engine (§8.2) | `https` |

   - What a playlist names belongs to its video. So each rule for a video below goes for it, too.
   - `http` counts like `https` for an image, a font, a 3D model, a video or a website inside of a page if the page itself comes from `http` on the same computer, as during development.
   - A user name or a password MUST be refused in every address. `https://bank.example@evil.example/` leads to `evil.example`. The engine refuses it where the client never sees the address: for a link, for a stylesheet and the fonts in it, for a form, and for a script or a redirect that leads to an own site (§9.1). The console says why nothing happens, and does not show the password. After a redirect, there is a `CRANE_EVENT_NAVIGATION_FAILURE`, and `pushState()` throws a `SecurityError`.
   - The `item` of a `<ShareLink>` is an address if it starts with a scheme of this table, `/`, `./` or `../`. Everything else is a text.
   - Every redirect MUST pass the same check before it is followed.
   - For an image, a font, a 3D model and a video, the engine makes this check, because it loads the file (§8.2). A client MAY also refuse such an address by itself, with `FYRE-ATTR-001`.
   - A page MUST NOT load an image, a font, a 3D model, a video or a website from the network of the user. The engine refuses `localhost`, `0.0.0.0`, `[::]`, and private, link-local and loopback IP addresses, unless the page comes from the same host. It also refuses a host name that leads to such an address, after a redirect, too. There is one exception: if the host of the page itself leads into the network of the user, as in a company, the page may load from other names there. It may still not load from the computer of the user, unless it comes from there.
   - What a page has loaded MUST only be there for pages of the same origin (scheme, host and port). For every other page, the client MUST behave as if nobody had loaded it, and ask the engine again, with all checks of this section. Otherwise a page could tell from the time that a download takes which files another site has loaded. This goes for finished files, for downloads that are still running, and for every cache in memory or on disk. What the app itself brings is there for every page.
   - A `<NavigationLink>` to another website is not refused: it opens in the browser (§9.1). So does a mail or a phone number in the app that the system has for it.
   - Everything else is refused with `FYRE-ATTR-001`, and a deep link with `FYRE-NAV-003`: `file:`, `javascript:`, `vbscript:`, `intent:`, `data:text/html`, and an address that cannot be parsed. If it is the address of a link, the engine does that, and the console says why nothing happens.
   - The name of a file on disk (temporary files, caches) MUST come from the validated content or from a hash, never from an address. Only a file that a server sends to the user has the name of §9.6. In the rewrite of a custom scheme (§4.4), `.` and `..` segments are refused.
   - The client MUST make this check **before** it hands an address to the system: one that comes with `CRANE_EVENT_OPEN_URL`, and that of a link in a Markdown text, which has no element and never reaches the engine.
5. **Strict Boolean Attribute Semantics (VML §3.4):** The engine reads and reports the booleans that hold the value of a control (§3.4). The client does it for all others:
   - *Presence booleans* (`disabled`, `hidden`, `checked`, `required`, `readonly`, `multiple`, `novalidate`, `formnovalidate`, plus `autofocus`, `decorative`, `rich`, `primaryAction`): `false` when absent or explicitly `"false"` or `"0"`; `true` when present with `""`, `"true"`, `"1"`, or matching attribute name (any other value emits `FYRE-ATTR-001` and falls back to `false`).
   - *Explicit-value booleans* (`isOn`, `isPresented`, `isExpanded`, `animate`, `showsIndicators`, `aria-hidden`, `aria-disabled`, `aria-selected`, `aria-expanded`): parse `"true"` / `"1"` as `true` and `"false"` / `"0"` as `false` (any other value emits `FYRE-ATTR-001` and falls back to the element's default).
6. **Data, and No Code:** No attribute holds the syntax of a language: no leading dot, no call, no list of values as the language writes it, and no range (VML §10.2). A client MUST NOT read such a value, not even as a second form. It ignores it with `FYRE-ATTR-001`, and the message says which form is right. The syntax of the dialect is only for `style` and stylesheets.

### 5.4 Case-Sensitive Tag Lookup, Fault Isolation & Covered Pages

1. **Exact Case-Sensitive Lookup (`FYRE-TAG-001` & `FYRE-TAG-002`):**
   - `FyreElementRegistry` resolves `node.tagName` with exact byte-wise case sensitivity (`<VStack>` matches; `<vstack>` does not).
   - If no builder is registered for `node.tagName`:
     - Check the O(1) ASCII case-insensitive index (`suggest(tagName)`).
     - If a canonical casing match exists (e.g., `<vstack>` → `<VStack>`), emit `FYRE-TAG-002` with hint `"Did you mean <VStack>?"`.
     - Otherwise emit `FYRE-TAG-001`.
     - Render the node's child elements **transparently** inside a neutral group container without applying the unknown node's modifiers to unrelated children (VML §15).
2. **Template Slot Lookup (`FYRE-TAG-003`) & Reserved Tag Collision (`FYRE-TAG-004`):**
   - When a view or modifier references `:slotName` (e.g., `overlay(content: :badge)`) and no direct child element carries `template="slotName"`, emit `FYRE-TAG-003` and omit the missing slot cleanly.
   - Attempting to register any of the 9 exact lowercase reserved envelope tags (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template`) as a dialect Custom Element MUST reject registration (`CRANE_MOCK_ERR_INVALID_ARGUMENT`) and emit `FYRE-TAG-004`.
3. **Fault-Isolated View Builders (`FYRE-VIEW-001` & `FYRE-VIEW-002`):**
   - Throwing or panicking custom/built-in view builders MUST be caught at the node boundary (`do/catch` in Swift/Kotlin, `try/catch` in C++, `std::panic::catch_unwind` + `Result` in Rust, `defer/recover` + `error` in Go), emit `FYRE-VIEW-001`, and degrade to an empty/placeholder view without disrupting sibling nodes.
   - Structural toolkit limits (e.g., an unsupported inline child inside `<Text>`, excessive `<Text>` nesting depth) MUST degrade cleanly and emit `FYRE-VIEW-002`.
4. **Covered Pages Send Nothing:** A page that is covered, or that waits for the engine after the user has gone back to it, looks as before, but nobody can use it. An event from one of its elements MUST NOT reach the engine, whose page has other nodes by now. The client drops it with `FYRE-EVT-002`.

### 5.5 Passwords

What a user types into a `<SecureField>` stays between the field, the script of the page, and the server that a form sends it to:

1. It travels only in the `ControlState` of `edit_control` and `set_control_state`. It never becomes the attribute of the value.
2. The client and the engine MUST leave it out of diagnostics, logs, the DevTools, the MCP server and saved state. A tree that they show to somebody has `•••` in its place, whatever its length. The same holds for a `nonce`, for the `content` of a `<meta>`, and for the attributes of the value (§3.4) of an element with the `hidden` attribute.
3. Neither `attr()` nor a selector sees it ([VSS, Section 8.3](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md#83-attr-dom-attribute-substitution-vss-core)).
4. The client lets go of the text when another page covers the page (§9.1), and when the field goes. The covered page shows as many dots as before. After "back", the field has the text that the engine sends.
5. A form with `get` writes it into the address, as in HTML. Whenever the engine tells the client this address, it MUST leave out the query: in navigation events, in `reset_document`, in failures, in calls and with files. So the password is in no history, no log and no saved window, and it goes to no other device. The engine MUST NOT write the whole address or the answer to a disk, either, except a file for the user (§9.6). Only the browser gets the whole address, if the form goes to another website.

---

## 6. VSS Dialect Parsing, Modifier Engine & `@supports` Contract

### 6.1 Crane VSS Core vs. Native Dialect `ModifierParser` Boundary

Per [VSS §1.4](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md#14-responsibility-boundary-vss-engine-vs-native-dialect-renderer), clients MUST NOT re-implement outer VSS stylesheet parsing or cascading:

| VSS Stage | Owner | Notes |
|---|---|---|
| `<link rel="stylesheet">`, `<style>`, `@import` (max depth 8, cycle check), CORS, PWA caching, `Content-Type` dialect filtering | **Crane / `crane-mock` VSS Core** | Skips foreign `text/<other>+vss` sheets cleanly |
| Comment stripping, `@layer`, `@media`, `@font-face`, `&` nesting desugaring, brace disambiguation | **Crane / `crane-mock` VSS Core** | Framework-agnostic |
| Case-sensitive selector matching (CSS Selectors 4 + `::slot(...)`), specificity `(A,B,C)`, interactive pseudo-classes | **Crane / `crane-mock` VSS Core** | Incremental subtree invalidation |
| Two-pass cascade: Phase 1 `--*` inheritance/override; Phase 2 ordered modifier accumulation, `reset;`, `var()` & `attr()` expansion, addresses of a stylesheet, inline `style="..."` folding | **Crane / `crane-mock` VSS Core** | Emits pre-split statements + interned `RenderCommit.style_table` |
| Parsing & executing native dialect modifier statements (e.g., `padding(16)`, `foregroundStyle(.primary)`, `fillMaxWidth()`) | **Native Client (`ModifierParser`)** | Zero-dependency, LRU-cached, DoS-bounded |
| VSS §11 context-specific modifier partitioning (when toolkit requires it) | **Native Client** | See §6.3 |
| Answering signature-level `@supports (...)` probes | **Native Client (`crane_supports_probe_fn`)** | Lock-free; memoized by engine |

### 6.2 Lexer/Parser Architecture, LRU Cache & Security Budgets

Every client's native `ModifierParser` MUST satisfy the following engineering and security invariants:

1. **Zero-Dependency Lexer/Parser:** Built in the host language with zero external parser-generator or scripting-engine dependencies. MUST accept both dot-chaining (`.padding(16).bold()`) and semicolon separation (`padding(16); bold()`), permissive whitespace, single- and double-quoted strings, CSS color shorthands (`#RGB`, `#RRGGBB`, `#RRGGBBAA`, `rgb(...)`, `rgba(...)`, `hsl(...)`), and reject host-language declarations (`struct`, `func`, `let`, `var`, `if`, `for`, `switch`, trailing closures `{ ... }`) with `FYRE-MOD-004`.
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
   - Whenever a custom modifier is registered (§7.2), `FyreElementRegistry` MUST increment `modifierGeneration`, so that no entry from before is used again.
   - Statements containing dynamic `attr(...)` expressions evaluated natively (when not already expanded by Crane VSS Core) MUST bypass the static LRU cache so attribute mutations take effect immediately.
4. **Performance Target:** Cold parsing of a typical 4-modifier chain (e.g., `padding(16).background(#1e293b).cornerRadius(12).opacity(0.95)`) SHOULD complete in **< 50 µs** in Release builds, and LRU cache hits in **< 1 µs**.

### 6.3 Value Resolution (`SyntaxConvertible`) & VSS §11 Partitioning

1. **Typed Argument Resolution (`FYRE-MOD-001` & `FYRE-MOD-002`):**
   - Each modifier decodes typed arguments (colors, lengths, edges, alignments, fonts, shapes, animations, one-way `attr(...)` reads, `:slot` references) via idiomatic value converters (`SyntaxConvertible` / argument decoders). Two-way `$`-prefixed binding syntax MUST be rejected with `FYRE-MOD-004`.
   - An unrecognized modifier name emits `FYRE-MOD-001` and skips ONLY that modifier call.
   - A recognized modifier whose arguments fail type, arity, or bounds validation emits `FYRE-MOD-002` and skips ONLY that modifier call.
2. **Modifiers That Only Fit One Type of Element (VSS §11, `FYRE-MOD-003`):**
   - For toolkits with typed modifier return constraints (such as SwiftUI `Text`/`Image`/`Shape` modifiers returning `Text`/`Image`/`Shape` rather than `some View`, or Jetpack Compose separating Material 3 text/container properties from `Modifier` chains):
     - The client applies the modifiers that only exist for the type of the element first, and all others after them. Each group keeps its order. It makes no difference whether they come from one chain, one rule or several.
     - Applying a context-only modifier (e.g., `resizable()` on a `<VStack>`, or `fill(...)` on a `<Text>`) to an incompatible element type MUST emit `FYRE-MOD-003` and skip that modifier.

### 6.4 Lock-Free `@supports` Probe Callback & Memoization

To evaluate VSS `@supports (<modifier-call>)` signature queries accurately (e.g., `@supports (glassEffect())`, `@supports (tabViewStyle(.sidebarAdaptable))`), the client supplies a `crane_supports_probe_fn` callback when calling `setDialectCapabilities`:

```c
typedef bool (*crane_supports_probe_fn)(void *ctx, crane_bytes_t modifier_statement);
```

**Normative Probe Contract (1:1 `@supports` Truth Rule):**
1. **Lock-Free & Pure:** The callback MAY be invoked from any Crane engine thread during VSS stylesheet evaluation. It MUST NOT acquire UI-thread locks, MUST NOT call back into `crane_mock_host_*`, MUST NOT mutate DOM/view state, MUST NOT unwind across FFI (§4.3), and MUST NOT emit user-facing warnings for intentionally probed unsupported modifiers.
2. **Exact Visual/Behavioral Truth Semantics (Zero Ghost/Dead Modifiers):** Return `true` **if and only if**:
   - The client's `ModifierParser` recognizes the modifier name AND validates that exact signature/arity/argument types on the current platform & OS version (for a custom modifier, only the name: §7.2), **AND**
   - The native toolkit renderer genuinely consumes and visually/behaviorally applies the modifier's effect (zero unimplemented stubs, zero no-op fallback returns, and zero silent parser↔renderer key drift such as a C++ `ModifierParser` producing a property key never read by QML `FyreNodeRenderer`).
   - Any modifier that is unimplemented, dead, or silently dropped by the renderer MUST NOT appear in `DialectManifest.modifiers` (§3.4) and MUST return `false` from `crane_supports_probe_fn`.
3. **Engine Memoization:** Crane / `crane-mock` memoizes probe results per `(capabilities_version, normalized_query)` against the boot-time immutable `DialectManifest` / `DialectCapabilities` (§3.5). (In test harnesses that replace the mock manifest, incrementing `capabilities_version` clears the memoization cache.)

---

## 7. Client Extensibility APIs (Custom Views, Modifiers, Styles & JS Bindings)

A core promise of Fyre is that applications can extend any native client with proprietary native views, custom modifiers, runtime stylesheets, and JS↔Native RPCs without forking the client library or modifying Crane.

### 7.1 Custom Views & Elements

Every client MUST allow host applications to register custom native UI views on `FyreElementRegistry`:

1. **Exact PascalCase Registration & Boot Manifest Inclusion:** Registering a custom view accepts the exact case-sensitive `tagName`, an optional `ElementDescriptor` (carrying `observedAttributes`, `formRole`, `controlStateSchema`, `defaultAriaRole`, `templateSlots`, `jsProperties`, `jsMethods`, `dispatchedEvents`), and a native builder/renderer closure. Registration MUST occur before `FyreEngine.start()` (§3.5), MUST reject reserved lowercase envelope tags (§3.2), and MUST be included in the boot-time `DialectManifest` published to the engine host.
2. **Fault Isolation (`FYRE-VIEW-001`):** Throwing/panicking view builders MUST be caught at the node boundary and isolated (`FYRE-VIEW-001`).
3. **Pre-Boot Override:** Re-registering an existing tag name before `start()` replaces the active builder (latest wins), allowing applications to override built-in views cleanly before the dialect manifest is frozen at boot.
4. **Read Only:** A custom view reads its element, and the client MUST NOT offer it a way to change one. What the user does goes to the page as an event or as an edit of a control (§7.4), and the page decides what is different then.
5. **Form Controls:** An application registers a form control with the type of its value and the attribute that `value` is an alias of, or none if it is `value` itself, and gets all that a control of the client has ([VML, Section 6.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#62-form-controls--single-source-of-truth)). The client registers its own controls with the same public function, so it has no private way. The view gets the value in a type of the toolkit, or in one of the application, and tells a new one with one call, never with a binding that writes into the page. It can say that the value is wrong (`set_validity`). `readonly` does for each type what VML says ([Section 6.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#65-forms)), in a control of the application as in one of the client: the user cannot change a text, a date or a value of the application's own, and can still change the others.

#### Verified Cross-Language Reference Signatures

| Client | Language | Custom View Registration API |
|---|---|---|
| **`fyre-swiftui`** | Swift 6 | `registry.registerView("BadgeCard", descriptor: ...) { node in ... }` (the closure can throw) |
| **`fyre-jetpack`** | Kotlin | `registry.registerElement("BadgeCard", descriptor, renderer)` · `registry.registerDescriptor(desc)` · `registry.registerThrowingPrep("Chart") { ... }` |
| **`fyre-qt`** | C++20 / QML | `registry.registerView("BadgeCard", descriptor, builder)` |
| **`fyre-ratatui`** | Rust | `engine.register_widget("BadgeCard", descriptor, builder)` · `engine.register_throwing_widget("Chart", descriptor, builder)` |
| **`fyre-bubbletea`** | Go | `engine.RegisterElement("BadgeCard", descriptor, renderer)` |

### 7.2 Custom Modifiers

Every client MUST allow applications to register custom native modifiers usable in both inline `style="..."` and external/inline VSS stylesheets:

1. **Name, Function & Arguments:** An application registers a modifier under a name, together with a function that gets the arguments of a call and returns a modifier of the native toolkit. The function reads an argument by its label or its position, as a value of the toolkit or as a choice of the application, such as `.calm` or `.loud`. It never sees the syntax of the style, and it gets the value of an `attr(...)`, not its name.
2. **Wrong Arguments:** An argument that is missing, that cannot be read, or that the function has not asked for MUST be reported like one of a built-in modifier: with `FYRE-MOD-002`, the name of the modifier, and the label or the position of the argument. The element then appears without this modifier. The function MUST get the name of an event only after the check in §4.2 ("Events From Styles").
3. **LIFO Override & Fallback:** Multiple handlers registered for the same modifier name MUST evaluate in **LIFO order** (most recently registered handler first). If an override handler rejects a call's arguments (parse/type mismatch), evaluation SHOULD fall back to the next handler in the stack before emitting `FYRE-MOD-002`.
4. **Context Targeting:** Toolkits with context-specific modifier rules (§6.3) MUST expose context-typed registration (`registerViewModifier`, `registerTextModifier`, `registerImageModifier`, `registerShapeModifier` in SwiftUI; `register_context_modifier(name, allowed_tags, handler)` in Ratatui; `allowedTags` parameter in Bubble Tea) so VSS §11 partitioning and `FYRE-MOD-003` enforcement work identically for custom and built-in modifiers.
5. **Cache Invalidation & Boot `@supports` Visibility:** Registering custom modifiers MUST occur before `FyreEngine.start()` (§3.5) and MUST increment `modifierGeneration` (invalidating any pre-warmed LRU entries) so the boot-time `DialectManifest` / `DialectCapabilities` and `crane_supports_probe_fn` immediately report `@supports (myCustomModifier(...))` as `true`. For a custom modifier, only its name counts there, whatever the arguments are: the function of the application belongs to the UI thread, and the probe MUST NOT wait for it (§6.4).

#### Verified Cross-Language Reference Signatures

| Client | Language | Custom Modifier Registration API |
|---|---|---|
| **`fyre-swiftui`** | Swift 6 | `registry.registerViewModifier("card") { arguments in ... }` · `registerTextModifier(...)` · `registerImageModifier(...)` · `registerShapeModifier(...)` |
| **`fyre-jetpack`** | Kotlin | `registry.registerModifier("glowBorder") { call, node, chain -> ... }` |
| **`fyre-qt`** | C++20 | `registry.registerModifier("acrylicBlur", handler)` |
| **`fyre-ratatui`** | Rust | `engine.register_modifier("neonFrame", handler)` · `styleRegistry.register_context_modifier("sparkColor", &["Sparkline"], handler)` |
| **`fyre-bubbletea`** | Go | `engine.RegisterModifier("neonFrame", allowedTags, handler)` |

### 7.3 Custom Stylesheets & Token Overlays

Clients and servers compose styling through four standard VSS layers (no proprietary `<Style url="..."/>` elements):

1. **External Dialect Stylesheets:** `<link rel="stylesheet" type="text/<dialect>+vss" href="/styles/app.vss"/>` fetched and PWA-cached by Crane.
2. **Shared Dialect-Agnostic Token Sheets:** `<link rel="stylesheet" type="text/vss" href="/styles/tokens.vss"/>` or `@import url("/styles/tokens.vss") layer(tokens);` defining `--*` custom properties, `@media` breakpoints, and `@font-face` rules shared across all 5 clients verbatim.
3. **Inline `<style>` Blocks:** `<style type="text/<dialect>+vss">...</style>` or `<style type="text/vss">...</style>` inside `<head>`.
4. **Host Stylesheet Registration & Runtime Token Overlays:** Against `LocalVMLMockHost` (or embedder host overrides), applications MAY register bundled/virtual stylesheets with the host's `registerStylesheet` (in Swift `host.registerStylesheet("/styles/app.vss", vss: "...")`) and drive runtime theme overlays by updating `--*` tokens via `setClientProfile` (triggering `@media (prefers-color-scheme: ...)` / `@media (theme: ...)`) or emitting incremental `SetAttribute` / `SetResolvedStyles` commits.

### 7.4 Strict Unidirectional Data Flow, `attr()`, `CustomEvent` & `NativeFunction`

#### 1. Strict Unidirectional Data Flow (Two-Way Client-Side Binding FORBIDDEN)
In every client, data flows in **one direction**, whatever framework drives the page:

- **Downward (One-Way Reads Only):** Authoritative state flows strictly downward from the engine via `RenderCommit` (`SetAttribute`, `SetControlState`, `SetResolvedStyles`, etc.) and one-way `attr(name [type(<type>)][, fallback])` reads on the **same element** (e.g., `padding(attr(data-pad, 14))`, `sheet(isPresented: attr(showSheet), content: :details)`, `searchable(text: attr(query))`).
- **Upward (One-Way DOM Events Only):** Native controls and framework APIs that internally take a toolkit binding (such as SwiftUI's `Binding<Bool>` on `.sheet(isPresented:)` or `Binding<String>` on `.searchable(text:)`) MUST wrap it in a one-way adapter whose getter reads the authoritative DOM attribute/state and whose setter **MUST NEVER** mutate the DOM attribute directly. Instead, the setter ONLY dispatches standard upward DOM events (§4.2) via `InputEvent.EditControl` (`tag = 1`) or `InputEvent.CustomEvent` (`tag = 6`). The engine, page JavaScript, or server is the single source of truth and decides whether to accept, reject, or transform the user interaction and emit the next `RenderCommit`.
- **Explicit Anti-Pattern Prohibition:** **Two-way client-side data binding is FORBIDDEN in all Fyre client runtimes.** Clients MUST NOT support `$`-prefixed binding syntax, client-side optimistic DOM attribute writebacks, synthetic attribute-change auto-writebacks, or wire-level client attribute mutations.

#### 2. Reactive One-Way `attr(...)` Expressions
- VSS §8.3 defines the 9 types, what `attr()` inserts with and without a type, and what happens if the attribute is missing.
- The engine puts in the values, for stylesheets and for `style="..."`, and sends the statement again whenever an attribute in it changes. In arguments that take a name (§3.4), it leaves `attr(...)` as it is written.
- What is left for the client is `attr(...)` in those arguments, and in the `style="..."` of a bundled lifecycle template, which no engine has seen. The client reads it strictly one-way from the attributes of the **same node** (never ancestors or siblings), and MUST NOT keep the parsed statement in a cache that ignores them.

#### 3. Strict `CustomEvent` JSON Validation (`FYRE-EVT-001`)
Before dispatching `InputEvent.CustomEvent` (`tag = 6`), the client MUST validate that `detail_json` (when present) is well-formed UTF-8 JSON containing only finite numbers (never `NaN` or `±Infinity`). Invalid payloads MUST be dropped cleanly and emit `FYRE-EVT-001`.

#### 4. Calls From a Page to the App

A page calls native code through one object, `fyre`. Every call returns a promise, so the app can take as long as it needs, for example until the user has picked a file.

```js
const draft = await fyre.call("deleteDraft", { id: 5 });   // A native function of the app
const { text } = await fyre.clipboard.read();              // A capability (§8.2)
await document.querySelector("PlayerView").pause();        // A method of a custom element (js_methods)
```

- **`fyre.call(name, argument)`** calls the native function that the app has registered under `name`.
- **`fyre.<name>.<method>(argument)`** calls a method of the capability `fyre.<name>`. For any other capability ID, `fyre.capability(id)` returns an object with the same methods, or `undefined` if nobody has registered it.
- `argument` is a JSON value. The result is a JSON value or an `ArrayBuffer`. The promise is rejected with a `DOMException`:

| Name | Reason |
|---|---|
| `NotFoundError` | Nothing is registered under this name, the capability has no such method, or there is no such file |
| `NotAllowedError` | The page may not make this call (see below), or the user or the system has refused |
| `DataError` | The argument is not what the call expects |
| `NotReadableError` | The device has no such hardware, or it gives no value right now |
| `OperationError` | The native code failed |

On the wire, a call is an event, and its answer is a request of the client, like a dialog (§9.2):

```text
Call :=                         // CRANE_EVENT_CALL
  u64   id                      // For the answer
  u64   tab_id
  u64   node_id                 // The element whose method was called, or 0
  str   origin                  // "https://app.example", or "null"
  str   url                     // Address of the page
  bool  has_user_activation     // The user has just tapped or pressed a key
  str   target                  // Name of the native function, or ID of the capability
  str   method                  // Method of the capability; empty for a native function
  str   argument_json           // null if the page passes nothing; a capability reads that as {}
```

```c
/* crane_mock.h */
void crane_mock_host_respond_call(crane_mock_host_t *host, uint64_t call_id, crane_bytes_t response_wire);

/* For tests and showcases: a page makes a call, and hears the answer. */
typedef void (*crane_call_hook_fn)(void *ctx, uint64_t call_id, crane_bytes_t call_response_wire);
void crane_mock_host_emit_call(crane_mock_host_t *host, crane_bytes_t call_wire);
void crane_mock_host_set_call_hook(
    crane_mock_host_t *host,
    crane_call_hook_fn hook,
    void *ctx,
    crane_destroy_ctx_fn destroy_ctx
);
```

- **JNI Binding:** `nativeHostRespondCall`, `nativeHostEmitCall`, `nativeHostSetCallHook`.
- **A Page That Is Gone:** If nobody waits for an answer any more, for example because the page has gone to another address, the engine sends `CRANE_EVENT_REQUEST_CANCELLED` with the `id` of the call. The client closes what it shows for the call, such as the file picker, stops the work and sends no answer. An answer that is already on its way does no harm. The same goes for a dialog (§9.2).
- **A Page That Another One Covers** (§9.1) is not gone, so its calls go on, and it gets the answers when it comes back. Only a dialog of the system, such as the file picker, closes. The client answers its call as if the user had cancelled it. An open `alert`, `confirm` or `prompt` closes, too, because nobody sees any more what it is about: the engine sends `CRANE_EVENT_REQUEST_CANCELLED`, and for the script the user has cancelled it.
- **Who May Call:** The client MUST answer with `NotAllowedError` if `origin` is not one of the app's own sites (§9.1), or if the call needs a tap (§8.2) and `has_user_activation` is false. It emits `FYRE-CALL-001`. A native function gets the origin, the address, the element and `has_user_activation` along with its argument, so it can refuse more.
- **One Answer:** The client MUST answer every call exactly once. The engine drops the answer if the page is gone.
- **Cross-Language API:** `registry.registerFunction("name", handler)` (Swift, Kotlin, C++), `engine.register_function("name", handler)` (Rust), `engine.RegisterFunction("name", fn)` (Go).
- Native functions MUST be registered before `FyreEngine.start()` and are frozen in `DialectManifest.native_functions` at boot (§3.5).

---

## 8. Client Capabilities & Privacy-Isolated Module Architecture

### 8.1 Capability Registry & Host Invocation Bridge

Native OS services (clipboard, file picker, share sheet, haptics, geolocation, motion sensors, local notifications) are exposed uniformly through a **Capability Registry** (`registerCapability`, `unregisterCapability`, `capability(for:)`). A page calls them as described in §7.4:

```c
/* crane_mock.h */
void crane_mock_host_register_capability_id(crane_mock_host_t *host, crane_bytes_t capability_id);
void crane_mock_host_unregister_capability_id(crane_mock_host_t *host, crane_bytes_t capability_id);
```

- **JNI Binding:** `nativeHostRegisterCapabilityId`, `nativeHostUnregisterCapabilityId`.
- **Registration & Runtime Observability Lifecycle (§3.5):**
  1. Applications register built-in and opt-in capabilities on `FyreElementRegistry` before `FyreEngine.start()`, publishing initial genuinely implemented capability IDs in `DialectManifest.capability_ids`.
  2. Unlike boot-frozen element definitions, modifier signatures, and native function names, **runtime capability provider availability** (`registerCapabilityID` / `unregisterCapabilityID`) and **OS permission status** (`granted` / `denied` / `undetermined`) are dynamically observable after `engine.start()`.
  3. A call whose `target` is the ID of a capability goes to the registered provider. The client answers it with the result, or with an error of §7.4.
- **Live Capability I/O Honesty & Canonical ID Mandate:**
  1. **Real OS / Terminal I/O Required in Live Apps:** Only genuinely implemented capabilities backed by real OS or terminal I/O MAY be advertised in `DialectManifest.capability_ids` or `registerCapabilityID`. Clients MUST NOT ship disconnected/no-op default wirings that report fake success — specifically forbidding `writer == nil` silently printing `[Copied!]`, `emit_to_stdout: false` in live terminal apps, stubbed OS clipboard/haptics returning `{ "ok": true }` without executing OS/terminal I/O, hardcoded fake geolocation/motion values, or dropped `UriLauncher` / external URL open handlers. (Automated unit tests MAY inject an explicit in-memory test double, never as the live runtime default.)
  2. **Exact Canonical Dot-Separated Capability IDs:** Every client MUST register capabilities under the exact canonical dot-separated IDs: `fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, and `fyre.notifications`. Registering drifted or non-canonical identifiers (such as `file_picker` or `file-picker`) in `DialectManifest.capability_ids` is strictly FORBIDDEN.
  3. **Non-Blocking Execution:** Capability handlers MUST NEVER call `runBlocking` or block the UI/Main thread (preventing `FILE_PICKER` / `MOTION` deadlocks when OS activity/sensor callbacks deliver results on the Main dispatcher).

### 8.2 Standard Capability IDs, Canonical JSON Schemas & Resource Fetchers

Fyre standardizes **8 canonical capability IDs** with **locked wire JSON request/response schemas** partitioned strictly into two privacy tiers, plus one way to load **the files of a page**. Every conformant client advertising a capability MUST honor these exact method names, field names, types, and security prohibitions:

#### Which Calls Need a Tap

| Call | Needs a tap |
|---|---|
| `fyre.filePicker` `pick`, `fyre.files` `save`, `fyre.share` `share` | Yes: the client refuses it if `has_user_activation` is false (§7.4). The call uses up the tap, as in a browser. The engine MUST NOT give the same tap to another call, address or file, so a page cannot open one picker after the other |
| `fyre.clipboard` `read` and `write`, `fyre.notifications` `requestPermission` | Yes, but they leave the tap to others |
| `fyre.files` `read`, `fyre.haptics` `trigger`, `fyre.geolocation` `getCurrentPosition`, `fyre.motion` `requestCurrentMotion`, `fyre.notifications` `post` | No |

Only the app's own sites can call anything. They share the permissions of the app, because the system asks the user once for the whole app. So a client does not ask again for each site.

#### Files

A page never learns where a file is, because the path can contain names of people and projects. The client keeps the file and gives the page a **file record**:

```json
{ "id": "k3v9x1", "name": "draft.pdf", "type": "application/pdf", "size": 48213 }
```

- `id` is random. It works only for the page that got it, and only for as long as the user can come back to this page (§9.1). Then the client lets go of the file.
- `name` is the last part of the path, `type` the MIME type or `""`, and `size` the number of bytes.
- File records come from `fyre.filePicker`, and in the event of a modifier that takes a drop, a paste or a chosen file (in SwiftUI `onDrop`, `dropDestination`, `onInsert`, `pasteDestination`, `onPasteCommand`, `importsItemProviders`, `importableFromServices`, `<PasteButton>`, `fileImporter` and `photosPicker`). Its `detail` is `{"files": [file record], "text": string[], "success": bool}`, plus what the modifier adds, such as the place of the drop. A folder is not a file, so the client leaves it out, and that is no failure.
- What the user drops or pastes can take a moment to load, for example if another app has to download a film first. Every drop and every paste MUST end with one event, as soon as each thing has come or has failed. It has all that have come, and `success` is false if one is missing. An element hears of its drops and pastes in the order in which the user has made them. Nothing waits for them in the meantime, as in a browser. If there is nothing in it for a page, such as only a folder, there is no event.
- What a page offers to a drag, the clipboard or a service of the system is a text, a web address or an image of the app, and never a file of the user.
- A file that a server sends is for the user. The page gets no file record for it (§9.6).
- In JavaScript, the engine puts a `File` object in the place of each file record. So a page uploads it as on the web: with `fetch`, in a `FormData`, with its framework, or with a `<WebForm>` (§4.5). When the page reads the content, or a form sends it, the engine calls `fyre.files` `read`.
- `fyre.files` comes and goes with `fyre.filePicker`. Without them, drops and pastes only carry texts. A page can have files even then, from a view of the app or a `<PhotosPicker>`, and the client MUST still answer `fyre.files` `read` for them, so that a form can send them, also on a system without a file picker, such as an Apple TV.
- A modifier that opens a dialog for files by itself, such as `fileImporter`, `photosPicker`, `fileExporter` and `fileMover`, MUST only work if the app has registered `fyre.filePicker`. Otherwise it does nothing and emits `FYRE-CALL-001`. The `detail` of its event has `success` (`bool`). It never has the error of the system, which can name a folder. If one of the files chosen in a `fileImporter` cannot be read, `success` is false and there are no files. The `file` of `fileMover` is the `id` of a file record, and `files` is a list of them. `items` of `fileExporter` is a list of texts, each of which it saves in a file of its own. For its `defaultFilename`, the ending, and the mark for files from the internet, the rules for a file from a server count, as for `save` (§9.6). The first of its `contentTypes` is the type. Both lists can be written in the style, or as JSON in an attribute. If the user closes such a dialog without choosing, the client also sends the event of `onCancellation:`, if the modifier has one, with an empty `detail`.
- `photosPicker` has no name for its event, because SwiftUI only has the binding `selection` there. So it sends `change`, as other modifiers with a binding do. Its `detail` also has the `attribute` that `selection` names, and the `value` that this should have now: the `id` of the file record, or a list of them if the user can choose several photos. When the dialog opens, the photos that the attribute names are selected. What the page writes into the attribute while the dialog is open counts the next time that it opens. The dialog stays open until the photos are loaded, as in a browser. The page first hears `change`, and then `dismiss` and the event of the button, such as `photosPickerOnPrimaryAction`. If the user cancels before that, or the page closes the dialog, the loading ends, and the page hears no `change`. If a photo cannot be loaded, for example without a network, `success` is false, there are no files, and `value` is the old one.

#### Tier A — Built-In Privacy-Safe Capabilities (MAY Ship in Layer 2 Core)
These capabilities require zero static App Store / Play Store privacy usage-description keys (`Info.plist`, or dangerous permissions in the manifest of an Android app) in the core library. A client registers them by default, on every platform where they work. An app can leave some of them out.

| Canonical ID | Normative Method & JSON Schema | Security, Privacy & Platform Rules |
|---|---|---|
| **`fyre.clipboard`** | `read({})` → `{"text": string\|null}`<br>`write({"text": string})` → `{"ok": true}` | `UIPasteboard` / `NSPasteboard` / `ClipboardManager` / `QClipboard` / GTK `Clipboard` / OSC 52 terminal clipboard. `read` is rejected with `NotAllowedError` if there is a text, and the user or the system does not hand it over. |
| **`fyre.files`** | `read({"id": string, "offset": number, "length": number})` → the bytes, as an `ArrayBuffer`<br>`save({"name": string, "type"?: string, "text"?: string, "base64"?: string})` → `{"saved": bool}` | Comes with `fyre.filePicker`. `read` gives at most 1 MiB for each call, and less at the end of the file. `NotFoundError` for an unknown `id`, `NotReadableError` if the file is gone, or if it has changed since the user has chosen it. `save` takes either `text` or `base64`, and answers with `DataError` otherwise. It shows the dialog in which the user chooses the place. The page does not learn it. An Apple Watch has no such dialog, so `save` is a `NotFoundError` there. For the name, its ending and the mark for files from the internet, the rules for a file from a server count (§9.6), but the client cleans the name itself. |
| **`fyre.filePicker`** | `pick({"accept"?: string[], "multiple"?: bool, "source"?: "files"\|"photos"})` → `{"files": [file record], "cancelled": bool}` | `photos` shows the photo library where the system has a picker for it, which needs no permission. A `source` that the system does not have, such as `files` on watchOS, is a `NotFoundError`. User-initiated picker ONLY (`UIDocumentPickerViewController`, `NSOpenPanel`, `OpenDocument`, `QFileDialog`, XDG portal, interactive TUI file selector). **Arbitrary directory `"list"` methods are STRICTLY FORBIDDEN!** A picker that fails is an `OperationError`, and not `cancelled`. |
| **`fyre.share`** | `share({"title"?: string, "text"?: string, "url"?: string})` → `{"shared": bool, "cancelled"?: bool}` | System share sheet (`UIActivityViewController`, `NSSharingServicePicker`, Android `Intent.ACTION_SEND`, XDG portal). When `url` is provided, it **MUST pass a strict `http`/`https` allowlist; `file://` (and `javascript:`/`intent://`) is STRICTLY FORBIDDEN** (`FYRE-ATTR-001`, answered with `DataError`). `DataError` also if there is no title, no text and no address. |
| **`fyre.haptics`** | `trigger({"style": "light"\|"medium"\|"heavy"\|"selection"\|"success"\|"warning"\|"error"})` → `{"ok": true}` | `UIImpactFeedbackGenerator` / `UINotificationFeedbackGenerator` / `NSHapticFeedbackManager` / `HapticFeedback` / terminal visual/BEL feedback |

#### Tier B — Mandatory Privacy-Isolated Opt-In Modules (MUST Ship in Layer 3 Separate Targets)
Core runtime targets (`FyreSwiftUI`, `fyre-jetpack`, `fyre-qt`, `fyre-gtk`, `fyre-iced`, `fyre-gpui`, `fyre-dear-imgui`, etc.) **MUST NEVER** statically link, dynamically link, or merge permissions for these frameworks. Each MUST live in a dedicated opt-in module:

| Canonical ID | Opt-In Module Name | Normative Method & JSON Schema | Security, Anti-Stub & Isolation Rules |
|---|---|---|---|
| **`fyre.geolocation`** | `FyreLocation` / `:fyre-location` / `fyre-location` | `getCurrentPosition({"enableHighAccuracy"?: bool, "timeoutMs"?: number})` → `{"latitude": number, "longitude": number, "accuracy": number, "timestamp": number}` *(rejected with `NotAllowedError` without the permission, and with `NotReadableError` if there is no position)* | Isolates `CoreLocation`, Android `ACCESS_*_LOCATION`, `Qt6::Positioning`, GeoClue. **Hardcoded fake coordinates are STRICTLY FORBIDDEN** — reject the call when hardware or permission is absent! The time that the user takes to allow it does not count towards `timeoutMs`, which is kept between 0 and 4294967295, as in a browser. |
| **`fyre.motion`** | `FyreMotion` / `:fyre-motion` / `fyre-motion` | `requestCurrentMotion({})` → `{"acceleration": {"x": number, "y": number, "z": number}, "rotationRate": {"alpha": number, "beta": number, "gamma": number}, "timestamp": number}` *(rejected with `NotReadableError` if there is no sensor)* | Isolates `CoreMotion`, Android `SensorManager` / `BODY_SENSORS`, `Qt6::Sensors`. **Finite numbers ONLY** (never `NaN`/`±Inf`); **hardcoded fake sensor readings are STRICTLY FORBIDDEN**! |
| **`fyre.notifications`** | `FyreNotifications` / `:fyre-notifications` / `fyre-notifications` | `requestPermission({})` → `{"status": "granted"\|"denied"\|"undetermined"}`<br>`post({"id"?: string, "title": string, "body"?: string})` → `{"delivered": bool, "id"?: string}` | Isolates `UserNotifications`, Android `POST_NOTIFICATIONS`, DBus `org.freedesktop.Notifications`. `post` is rejected with `NotAllowedError` if the user has not allowed notifications. `delivered` is false if the client knows that nobody gets to see the notification, for example because the app is in front and shows none then. *(TUI OSC 9 / OSC 99 terminal notifications require zero OS permissions and MAY ship in Layer 2.)* |

> **Normative Canonical Capability ID Rule:** ALL Fyre clients — GUI, Spatial, TV, Wearable, Embedded, and TUI alike — MUST register and publish the exact canonical dot-separated IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`) in `DialectManifest.capability_ids` and `registerCapabilityID`. Drifted IDs such as `file_picker` or `file-picker` MUST NOT be registered or advertised.

#### The Files of a Page
An image, a font, a 3D model and a video come through the engine. The client asks for each of them with `loadResource`, also for each part of a video, and MUST NOT load any of them by itself. The one exception are the parts of a stream, which the player of the system can load (§10.2). Only the engine knows what the server of the page allows. It also has the cookies, the HTTP cache, the Service Worker of the page, the certificates and the proxy. For tests, a client MAY have an interface with which a test brings its own files.

1. **The Request** (`ResourceRequest`, §4.2):
   - `id` is a number of the client. No other file that still loads can have it.
   - `node_id` is the element that shows the file. So the engine knows which page wants it, also if another page covers that one. For the font of a stylesheet, it is the root of the page. With `0`, the file belongs to no page, but to a screen of the app. Then the page in front counts, if there is one.
   - `kind` is `3` for a video, and also for the playlist of a stream (HLS). Everything that a playlist names has `4`: a part, its start, a key, or another playlist. The rules are those of a video, with one exception: a playlist can hold all of these itself, in a `data:` address of any type. Then nothing goes over the network, and the policy of the page does not count, as in the browsers that play streams. Nothing can be relative to such an address, so a playlist in one can only name full addresses.
   - `accept` says which types the client can use, as in the HTTP header: only the client knows whether it can show an AVIF image.
   - `max_bytes` is how much the client takes at most (§10.1, §10.2).
2. **The Answer** comes with `CRANE_EVENT_RESOURCE`, on the thread of the engine: first what the server says, then the bytes in small pieces of at most 256 KB, and then the end. The first event can come before `loadResource` returns. Neither side needs the whole file a second time, just to hand it over. An address in the file, for example in the playlist of a stream, is relative to `url`, which is where the redirects have led. What a `status` means is up to the client.
3. **What a Page May Load:** For each address, also after each redirect, the engine MUST check
   - the table of §5.3, also where the name of the host leads,
   - `Content-Security-Policy` of the page: `img-src`, `font-src`, `media-src`, and for a 3D model `connect-src`. If one of them is not there, `default-src` counts. After a redirect, the path in a policy does not count, as in a browser, so that a page cannot find out where a redirect leads. Browsers have nothing for 3D models yet, and WebKit checks nothing there. This is different on purpose: a server has to be able to forbid them, and the standard uses `connect-src` for everything that has no directive of its own,
   - for a font and a 3D model, whether another website allows it, with `Access-Control-Allow-Origin` (CORS). An image and a video need no permission, because no page can read them.

   If one of them says no, nothing loads. The client hears `reason = 1`, and the console says why. A page keeps its own rules while another page covers it. What it has begun to load goes on by its rules when it goes away.
4. **As in a Browser:** The engine asks the Service Worker of the page first, and sends cookies as a browser does: with an image and a video, also to another website if the cookie allows that, and with a font and a 3D model only to the own one. An image that needs a login therefore comes. The rest is up to the [Fetch Standard](https://fetch.spec.whatwg.org/).
5. **A File That the Client Still Has:** Each new page asks for its files again (§10.2). With `known_version`, the client gives back the `version` that has come with the file, for the same address and for a page of the same origin. If the server still has this file, the `status` is `304`, and no bytes come. Only the address from which the file has come, after all redirects, hears of it. Without `can_be_kept`, because of `Cache-Control: no-store`, the client MUST NOT use the file for another page.
6. **The Parts of a Video:** With a range, the engine only asks for this part. If the `status` is `200` and not `206`, the server has no parts, and the whole file comes, beginning with `offset = 0`. The file can change between two parts, so the client MUST compare the `version` of all of them.
7. **Until It Is Over:** A file goes on until it is complete, until it fails, until the client calls `cancelResource`, or until the tab closes. The client MUST cancel what nobody needs any more, for example when the element goes away, or when the user jumps to another place in a video. After that, no event comes about it. Whether a video still loads while another page covers it is up to the client.
8. **Asking First:** The player of a system can load the parts of a stream (HLS) itself. The rules of the page count for them, too, as in a browser that plays streams. The client still loads each playlist with `loadResource`. Before the player hears of the parts in it, the client MUST ask with `checkResources` whether the page may load them, and the player MUST NOT hear of an address with a no.
   - The client names the element, the kind of file (`4`) and the address from which the playlist has come, and gives the engine all addresses in it at once. They are relative to that one. The engine answers at once, yes or no for each address, in the same order.
   - Each answer is the one that `loadResource` gives before it asks a server, by the rules of item 3. The path in a policy counts, also if the playlist itself has come after a redirect. If the element or its page is gone, the answer is always a no.
   - Nobody hears of the question. So the engine cannot say where the name of a host leads, and the client MUST check that itself (§5.3).
   - The console says why, as for a load, but only once for each website and each reason, and at most 100 times for one page. A playlist can have thousands of parts, and that of a live stream comes again every few seconds.

#### A Website Inside of a Page
A page can show a website (HTML) if the dialect has an element for it, such as `<WebView url="…">` in SwiftUI. A client shows it with a web view of its system. It is an opt-in module, and no app without it links the web view.

**A website may do what it may do in an `<iframe>` of a browser**, apart from the differences that this section names. The page and the website know nothing of each other, and neither of them trusts the other. All of this comes from what Chrome 159, Firefox 161 and WebKit of macOS 27.3 do.

1. **Asking the Engine:** Before a website loads, the client MUST call `webFrame(tabID, nodeID, url)` with the element and the address as the page has written it. Nobody hears of the question. The engine checks
   - the table of §5.3,
   - `Content-Security-Policy` of the page: `frame-src`, or else `child-src`, or else `default-src`. With `upgrade-insecure-requests`, `http:` first becomes `https:`, unless it leads to the computer of the user.

   If one of them says no, or if no page has the element any more, the answer is empty, and the client MUST NOT load anything. The console says why.
2. **The Answer** (`WebFrame`, §4.2) has what the web view needs to go on by the same rules, because the engine never sees a redirect or a link inside of the website:
   - `url` is the full address.
   - `policy` is the text of a `Content-Security-Policy`. Each policy of the page has one part there, with a comma between them. It only holds `frame-src` (also in place of a `child-src` or `default-src`), `sandbox` and `upgrade-insecure-requests`. All of them count for a website inside of the page in a browser, too. The engine leaves out everything else, above all a `nonce`, and of the words in quotes it only leaves `'self'` and `'none'`.
   - `referrer_policy` is the last word in the `Referrer-Policy` of the page that the engine knows, and empty if there is none.
3. **The Frame:** The website MUST stand in a real `<iframe>`, in an empty page that the client makes itself. As the page of the web view itself, a website would have rights that it has in no browser: its own cookies, `X-Frame-Options` would not count, and `target="_top"` would look like any other link. The empty page
   - has the origin of the page around it and the path `/`. Without this origin, `X-Frame-Options: SAMEORIGIN`, `frame-ancestors` and `'self'` would mean something else, and `http:` would load. A website of the same origin can read its address and change it. So nothing else MUST be in it: neither the path of the page, nor anything of its content.
   - has `policy` and `referrer_policy` as headers. If the web view only takes a `<meta>`, the flags of `sandbox` go into the attribute of that name of the `<iframe>`, because a `<meta>` cannot say them.
   - forbids the website to ask for the location, the camera, the microphone, the screen, and the sensors for motion (`allow="geolocation 'none'; …"`), also if it has the origin of the page. A page only gets them as capabilities (§8.1), and a web view would ask the user in the name of the app.
4. **What Follows From That** is up to the web view, and a client MUST test it:

   | In the website | What happens |
   |---|---|
   | An address with `http:`, also after a redirect | It never loads |
   | The server does not want to be inside of another website: `X-Frame-Options`, or `frame-ancestors` | It is not shown. The console says why |
   | A redirect, a link or a script leads to where `frame-src` of the page says no | It does not load. The console says why |
   | A frame inside of the website | Its own policy counts, and not that of the page |
   | A link without a `target` | It opens inside |
   | A sound before the user has clicked, tapped or pressed a key there | It does not play, also not for a website of the same origin. `play()` throws a `NotAllowedError` |

5. **Out of the Website:** Three things lead out of it, and all of them need the user: a link with `target="_blank"`, one with `target="_top"`, and an address for another app, such as `tel:`.
   - `_top` counts like a link of the page (§9.1): an own site opens in the app, and every other one in the browser. For `_blank`, the browser opens. Every address goes through the table for links (§5.3).
   - The user MUST have clicked, tapped or pressed a key in a website of the same origin as the one that wants this, at most 5 seconds ago. Each tap counts once. Otherwise, a script could open the browser again and again, or an advertisement inside of the website could wait for the next tap next to it.
   - The website MUST NOT be able to say by itself that there was a tap. A script can press a link with `click()`, and a web view can report that like a tap of the user. The client gets this from the web view, or from events with `isTrusted` in a script that the website cannot see.
   - Chrome also tries to open an address of another app without a tap. A client MUST NOT.
6. **Apart From the Page:** The website MUST NOT see the page, the engine, a capability or a cookie of the engine, and nobody in it hears who is signed in in the app. The cookies of all websites are in a store of the web view that belongs to nobody else, neither to the engine nor to other web views of the app. Within it, what a website stores counts for the site of the page around it only, as in Firefox and WebKit. The page only hears `load` at the element, each time when something has loaded, and also if the website is not shown. It MUST NOT hear anything else: no title, no address after the first one, no size, no scroll position and no error. The modifiers of a dialect for those are not there.
   - What the user does in the website is nothing for the page. It could be a password. While the user types there, the page MUST NOT hear any key: neither a `keydown`, nor through a modifier of the dialect, nor through a shortcut without a command key. It also hears no tap there, and no place of the pointer. All it can hear is that the pointer is over the element, as in a browser.
   - A native toolkit does not do this by itself. A key goes through every view around the web view. SwiftUI also tells `onContinuousHover` the place of the pointer over it, and on an iPhone, a `simultaneousGesture` around it the place of each finger.
7. **Dialogs:** The client shows `alert()`, `confirm()` and `prompt()` of a website, as all three browsers do for a frame.
   - The dialog MUST name the host of the website that asks, however many own sites the app has. For a frame without an origin of its own (`sandbox`), it names the host of the website around it. Otherwise the user could take it for a question of the app, such as one for a password.
   - They wait in the queue of §9.2, but behind every dialog of the page. The rules there count for them, too. From the second dialog of a website on, the user can block all others of this website. That does not block those of the page.
   - If the website goes, or if another page covers it, the client MUST take its dialogs away and answer as if the user had cancelled. So no script waits for ever.
8. **What Is Different From a Browser:**
   - If a server wants a name and a password (`401`), nobody asks the user for it. The website shows what the server has sent with it.
   - If the web view tells its app nothing about `beforeunload`, the website does not ask before the user leaves it.
   - Nothing lands on the disk. A download does not start, and the console says that.
   - The user can only choose files for `<input type="file">` if the app has the capability `fyre.filePicker`, as for a page.
   - If the web view has no setting for sounds, a client MAY hold back every film and sound until the user does something in the website, so also a film without sound.
   - "Back" leads to the page before, and not back inside of the website, as in every app. A dialect can have a gesture for the way back inside.

### 8.3 Reference Client Capability Support Matrix

Only genuinely implemented capabilities backed by real OS/terminal I/O are advertised; platforms lacking the underlying hardware/OS primitive omit the capability truthfully (§1.3 & §3.5):

| Capability | `fyre-swiftui` | `fyre-jetpack` | Desktop GUI (`fyre-qt`, `fyre-gtk`, `fyre-iced`, `fyre-gpui`, `fyre-dear-imgui`) | Embedded (`fyre-lvgl`) | TUI (`fyre-ratatui`, `fyre-bubbletea`) |
|---|---|---|---|---|---|
| **`fyre.clipboard`** | Built-in (`UIPasteboard` / `NSPasteboard`) | Built-in (`ClipboardManager`) | Built-in (`QClipboard` / GTK / OS clipboard) | Skipped (no OS clipboard on embedded) | Built-in (OSC 52 terminal clipboard) |
| **`fyre.filePicker`** | Built-in (`UIDocumentPicker` / `NSOpenPanel` / `PhotosPicker`; only photos on watchOS; skip tvOS) | Built-in (`OpenDocument`; skip Wear/TV) | Built-in (`QFileDialog` / XDG portal / native picker; `pick` only) | Skipped (no arbitrary file picker) | Built-in (interactive TUI `pick` modal; `"list"` forbidden) |
| **`fyre.share`** | Built-in (`UIActivityViewController` / `NSSharingService`) | Built-in (`Intent.ACTION_SEND`) | Built-in where OS share portal exists; else omitted (`http`/`https` URLs only) | Skipped | Skipped (no OS share sheet) |
| **`fyre.haptics`** | Built-in (`UIImpactFeedbackGenerator` / `NSHapticFeedbackManager` / `WKInterfaceDevice`) | Built-in (`HapticFeedback` / `Vibrator`) | Skipped unless haptic hardware exists | Target-dependent haptic driver | Built-in (terminal BEL / visual flash) |
| **`fyre.geolocation`** | Opt-in `FyreLocation` (`CoreLocation`) | Opt-in `:fyre-location` (`FusedLocationProvider`) | Opt-in `fyre-location` (`QtPositioning` / GeoClue / CoreLocation — never fake coords!) | Target-dependent opt-in GPS driver | Skipped (no GPS hardware) |
| **`fyre.motion`** | Opt-in `FyreMotion` (`CoreMotion`) | Opt-in `:fyre-motion` (`SensorManager`) | Opt-in `fyre-motion` (`QtSensors` / OS IMU — returns `unavailable` if no IMU!) | Target-dependent opt-in IMU driver | Skipped (no IMU hardware) |
| **`fyre.notifications`** | Opt-in `FyreNotifications` (`UserNotifications`) | Opt-in `:fyre-notifications` (`NotificationManagerCompat`) | Opt-in `fyre-notifications` (DBus / `UserNotifications` / WinRT) | Target-dependent alert banner | Built-in (OSC 9 / OSC 99 terminal toast — zero OS permission) |

### 8.4 Mandatory Build-Time Privacy Isolation Audit Gate

Every GUI Fyre client shipping opt-in privacy modules MUST enforce an automated **Privacy Isolation Audit** on Release builds of its core runtime & starter app:

- **Apple (`fyre-swiftui`):** Run `otool -L` on Release binaries linked only against `FyreSwiftUI` + `FyreBridge` and assert **ZERO** linkage against `CoreLocation.framework`, `CoreMotion.framework`, `UserNotifications.framework`, `Contacts.framework`, or `Photos.framework`, and no use of the classes of `AVFoundation.framework` for the camera and the microphone (the framework itself plays the videos of `<VideoPlayer>` and asks for nothing), AND ship a valid `PrivacyInfo.xcprivacy` manifest that names every required-reason API that the client or its engine library calls, each with its reason.
- **Android (`fyre-jetpack`):** Run `aapt2 dump permissions` on the core AAR / starter APK built without opt-in modules and assert **ZERO** merged dangerous permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `POST_NOTIFICATIONS`, `BODY_SENSORS`, `CAMERA`, `READ_CONTACTS`).
- **Desktop / C++ (`fyre-qt`):** Inspect `CMakeLists.txt` target link libraries (`INTERFACE_LINK_LIBRARIES`) and `otool -L` / `ldd` on `libfyre-qt` and assert **ZERO** linkage against `Qt6Positioning`, `Qt6Sensors`, or DBus notification daemons unless the opt-in library target is explicitly linked.

---

## 9. Navigation, History, Modals, Dialogs & 4-Tier Lifecycle / PWA Offline

### 9.1 `NavigationCoordinator`, History & Covered Pages

Every `FyreTabSession` owns a `NavigationCoordinator` synchronized with Crane's session history:

1. **Navigation Event Kinds (`NavigationKind` `0..3`):**
   - `0 = committed`: Full document navigation committed. `presentationHint` says where the client shows it (§9.2). After a reload, the page keeps its entry, but it has another `url` if the server has redirected.
   - `1 = same_document_push`: `history.pushState`, or a link to another place on the page (item 8) — appends history entry without resetting document root. Without a push, it needs no native page of its own (item 9). An entry of the same document that comes back from outside of the history (item 4) has this kind, too.
   - `2 = same_document_replace`: `history.replaceState`, or a link to the place at which the page is already (item 8) — updates top history entry URL/title in place. With a `presentation_hint` other than 0, a script says only now how the entry in front opens (item 7).
   - `3 = same_document_traverse`: Back/forward traversal (`popstate`) — moves cursor to matching `entry_index` / `entry_key`.
2. **History Traversal Bounds:**
   - `goBack()` dispatches `goHistory(-1)`; `goForward()` dispatches `goHistory(+1)`; `goHistory(delta)` MUST clamp `delta` to **`[-1024, +1024]`** (rejecting `0` as a no-op) to prevent integer overflow or pathological history walks. The user leaves every page that such a step goes back over (§9.5).
   - A step counts from the entry to which the tab is on its way, also while a page still answers to `beforeunload` (§9.5) or loads. So two quick steps back lead two pages back, whatever thread calls the engine. If the next step leads back to the page in front, the user stays there, and nobody is asked about the step before any more.
   - The engine MUST keep at least the last 200 entries of a tab, so that the user can go back that far. A script only sees the last 50 of them, as in Chrome and Firefox. If a step of the client is too long, the engine goes as far as it can, and always says where the user is then: with the event of this step, or with `kind = 3` for the page that stays if it cannot go in this direction at all. The client shows that page, also if it has expected another one. If a step of a script is too long, nothing happens, as in a browser.
   - `popToRoot()` leads to the first native page. If that one stands for several entries (item 9), it goes to the one at which the page was last. The client computes the exact negative delta to it, or calls `returnToEntry` (item 4), which also works for an entry that the engine does not have any more. It unwinds the native navigation stack cleanly.
3. **Covered Pages:**
   - A page that another page, a sheet or a cover hides stays as it is: its elements, scroll positions, cursor and running animations. Nobody can use it, and it sends no events (§5.4). It MUST NOT keep passwords or other secrets (§5.5).
   - When the user comes back, the client changes only what is different. An element is the same if it has the same kind, tag and `id` at the same place, even if its node ID is new. It keeps its view, and with it the scroll position and the keyboard.
   - After `same_document_traverse`, a script or a server often needs a moment to bring the page back. So the page that the user has left with "back" gives way at once, and the one below stays as it was until the next commit, but no longer than one second.
   - The client keeps the last **16** pages. An older one is empty until the engine sends it again. What is in front of it MUST NOT notice that: it stays in the same back stack, and keeps its views, the cursor and the keyboard. So the client remembers what decides about the stacks around the page, such as tabs or stacks of its own (item 4). As long as a view of the page is open in a back stack, such as the `destination` of a link, the client keeps the page, too, because this view goes with it. Of an older page, one that has gone because memory is short (§4.4), and one that has made room for another one (item 9), it still needs the files that the user has given to it (§8.2). The engine sends all the rest.
   - The engine keeps the last 8 pages of all tabs for ten minutes, the last 3 when memory is short, and none when it is critical. A covered page that can ask (§9.5) does not count among them: it stays until memory is critical, because the user would lose something without a question. A page goes with its last entry. While it waits, nothing in it changes. When it comes back, its styles fit the window and the stylesheets of that moment, no element is hovered or pressed, and the same one has the focus. Everything that the user has typed is still there, also in a control with `autocomplete="off"`, as in Chrome and Firefox. By the standard, such a control would start anew. The engine sends all its fonts again (§4.2). A page can have several entries in the history. If it comes back for another one than the one at which it was, its script hears `popstate`, because it has to show what belongs to this entry, and then `hashchange` if the fragment is another one. A page that the engine no longer has is built again, with new node IDs. Its scripts start anew, but what the user has typed or chosen is there again before they run, as in Chrome and Firefox: texts, toggles, selections, selected rows and the selected tab. The commit already has these values. A control gets its value if it has the same element, `type` and `name`, or else `id`, in the same order within a form with the same `action`. Its place on the page does not matter. Passwords, files, open sections and everything with `autocomplete="off"`, on the control or on its form, start anew. So does the answer to a form that is sent again (§4.5), a page after a redirect, and every page after a reload. The engine MAY limit how much it keeps for each page. A client whose native stack destroys the views of a page when the user leaves it with "back" MAY build them again for "forward".
   - **Connections:** Many pages always have one open, so that is no reason to drop a page. When another document covers the page, the engine MUST close each `WebSocket`, `WebTransport` and `EventSource` in it as if the network were lost, but keep the page. When the page comes back, it hears that: `error` and `close` from the `WebSocket`, and a rejected `closed` from the `WebTransport`. So its script connects again as after any lost connection. An `EventSource` does that by itself. A request that is still running goes on, such as an upload with `fetch`, and the page gets the answer when it comes back. The engine MAY end one that takes too long or needs too much memory, and then it fails as without a network. None of this changes `ConnectionState` (§9.4). Here, the engine differs from the HTML Standard, which drops a page with an open `WebSocket` and ends every `fetch` as soon as a navigation begins. Chrome already differs in the same way, and changes to the standard are proposed ([`WebSocket`](https://github.com/whatwg/html/pull/12349), [`fetch`](https://github.com/whatwg/html/issues/4489)).
4. **Back Stacks:**
   - The history is one list, as in a browser. The client MUST show every page in a native back stack, and MUST NOT expect a page to contain one.
   - If the outermost element of a page is the stack of the dialect, it stands for the client's stack. `<body>` and elements that show nothing themselves do not count as outermost: a group such as `<Group>`, a `<WebForm>`, and an element that the client does not know, whose children it draws in its place. The client's stack is around them, too, so their `style` applies to this page, as that of the stack does. What this `style` says does not matter here, because it can change at any time. Next to the stack, an element with a `template` does not count, and neither does one that never shows anything, such as `<style>` or `<FontFace>`. The client decides this when the stack comes. What a script later puts next to it changes nothing ([VML](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md), Section 7.1).
   - Stacks further inside of a page only decide where an entry is shown ([VML, Section 7.1](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#the-back-button)). The client remembers for each entry in which stack it was, also for `goForward()`. If that stack is gone, the entry covers everything. No page is at two places: when it covers everything, it leaves the stack in which it was, and that one shows the page before it.
   - "Back" in a stack leads to the entry that this stack showed before. For that, and when the user goes to another stack that is still there, such as that of another tab, the client calls `returnToEntry(tabID, entryKey, url, left)`. It does not have to know where the entry is. `left` has the keys of the entries that no stack shows any more after that, because the user goes back from them, the last one first. If a native page stands for several entries (item 9), these are all of them. Otherwise, the engine thinks that the user can still come back to the page, and does not ask about it (§9.5). `left` is empty after a step to another stack. The engine ignores a key that it does not know. A client with a single stack does the same. `goHistory` counts from the entry that the engine has in front, and that can already be another one, for example if the answer to a link has come in the same moment. Then the user would end at the page that they have just left. The answer of the engine only names the entry, and the engine can skip a step. So the client MUST wait with a second step to the same entry until the first one has ended.
   - If a script goes back, the pages that this step goes over go off their stacks, and all others stay. A step forward takes nothing off a stack, with one exception: the page to which it leads can have others in front of it in the stack of another tab, because the user has gone from there to this one. Then those go off that stack, and its tab comes, so that the user always sees the page that the engine has. They are still in the history, so a step forward brings them back. If the first page of a stack is gone, the one that is now in front takes its place.
   - **The selected tab** ([VML, Section 7.1](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#the-back-button)): When another page comes, only the client knows in which tab the user stays, or which one it shows because a script has led to a page there. So right after `CRANE_EVENT_NAVIGATION`, the client MUST send `edit_control` with this tab and `is_from_user = false`, if the page has selected another one. From then on, a script finds the tab that the user sees, and every full copy of the page (§4.4) has it. The engine MUST dispatch no `input` and no `change` for that, and it is no user activation. Nothing on the page counts as touched, so it still cannot ask before the user leaves it (§9.5). If the page has selected a tab since this event, that one counts more: the engine keeps it, and answers with it. If the new page does not have the tab of the user, the client shows the one that the page has selected, and sends nothing.
   - **Entries that another stack still shows:** As in a browser, a new page drops all entries after the current one from the history. But the user can still see some of them in another stack. The engine MUST keep those that the user has not left (§9.5) outside of the history: the address, the state of `pushState`, the scroll positions, and the page itself as a covered one. The same goes for the first entries of a history that gets too long. No script knows of them. The engine keeps at most 100 of them for each tab. If a page makes more, its oldest ones go.
   - **Coming back to an entry:** One that is in the history stays where it is, and the history goes to it. Those after it stay in their order until the next page opens. One from outside comes to the end of the history, right after the last entry that the user has not left. It has the same key and a new index. So `history.length` does not grow when the user leaves the page in front, and `history.back()` never leads to a page that the user has just left. The page is as it was (`is_restored`). If it belongs to the document that is in front, the event has `kind = 1`, and its script hears `popstate`. If the engine does not have the entry any more, it makes a new one with this key from `url`.
   - When an entry is not in the history, and no native page in a stack stands for it, the client calls `forgetEntry(tabID, entryKey)`. That happens, for example, when a page without tabs takes the place of the one with the stacks.
   - If a toolkit cannot show a back stack inside of another one, the client shows a page that has stacks of its own without one around it, and gives it a back button.
   - Where the device or its remote has a "back" button, that one does the same as the button of the stack. On the first native page, it leaves the app, as in a native app.
   - If an app shows the client inside of a back stack of its own, the client MUST put its pages into that one, so that there is only one bar. The client finds out by itself where the app shows it.
   - **A view that a page opens by itself,** such as the `destination` of a link, belongs to the page, whether it appears in a back stack, on a sheet, in a popover or on a cover. The client MUST disable it together with every element around the one that opens it, and give it the `lang` and `dir` of the page. A toolkit can hand something from around a back stack to the views in it. In SwiftUI, that is the environment, such as the font and the tint, and the styles of controls. A view in the client's own stack gets the same from the `style` of the stack of the page and of everything around that, or else from the one of `<body>`.
   - **A page that starts at its end** (`defaultScrollAnchor(.bottom, for: .initialOffset)`) MUST stand exactly there, with and without a bar, opened alone or in place of another page. Many toolkits only count the first layout for that, and the bar above the page gets its height later. Stock SwiftUI then stops up to 106 points past the end, or before it. That is a bug of the toolkit (FB26135579), and the client does not copy it. While nobody has scrolled, it also shows the end of rows that come later, as in SwiftUI.
5. **Navigation Watchdogs & Error Banner (`FYRE-NAV-001`..`003`):**
   - If a pushed navigation destination or modal sheet fails to mount within the watchdog timeout (e.g., blocked by a colliding host presentation), emit `FYRE-NAV-001`.
   - If a popped destination remains mounted after `pop` / `popToRoot`, emit `FYRE-NAV-002`.
   - The engine shows a page whatever its status is, as a browser does. So a server can say in its own words that something is not there (`404`) or that a value is wrong (`422`). An error status without a page is a failure (`CRANE_EVENT_NAVIGATION_FAILURE` with this status). So is an HTML page, whatever its status is, such as the one of a proxy with `200`, because Fyre renders no HTML. An answer with another type is a file (§9.6), and leaves the page as it is. `204` and `205` change nothing at all, as in a browser. If the first address of a tab answers like that, or with a file, a retry asks for it again.
   - When a navigation fails while a healthy `<body>` is already visible (`CRANE_EVENT_NAVIGATION_FAILURE`), surface a non-blocking error banner (with Retry, which calls `retry(tabID, true)`, and Dismiss) and emit `FYRE-NAV-003` instead of destroying the user's current screen. If the client has already gone back when the engine reports the failure, it MUST show the pages, the sheet or the cover again that the user had left, usable as before, with the banner.
   - A step through the history can also end where it has begun: because the user wants to stay (§9.5) or does not want to send a form again (§4.5), because a question is still open, because the server answers with `204`, with a file (§9.6) or with a redirect to another website, because it is stopped or something newer takes its place (item 10), or because a script cancels the `navigate` event of the Navigation API. Then the engine sends `CRANE_EVENT_NAVIGATION` with `kind = 3` and `is_restored = false` for the page that stays, and no commit. If the client has already gone back, it MUST show this page again in the same way, without a banner.
6. **The App's Own Sites:**
   - An app has a list of **own sites**: the origin (scheme, host and port) of the first address that it opens, and every origin that its developer adds. An app that can start with any of its sites, for example in a restored window, MUST add all of them. An own site MUST be `https`. `http` counts only for `localhost`, `127.0.0.1` and `[::1]`.
   - Only own sites are shown in the app. Every other website opens in the browser of the system, where the user sees its address. A page of another site could look exactly like the app.
   - The client MUST give the list to the engine with `setSites(sites)` before it opens the first tab, and again whenever it changes. The engine MUST NOT load a document of any other site into a tab. `about:blank` is allowed.
7. **Links, Scripts & Redirects:**

   | What leads to the address | An own site | Another site |
   |---|---|---|
   | A link with `link_opens = 2`, such as `<Link>`, also inside `<Text>` | The engine sends `CRANE_EVENT_OPEN_URL` with `target = 0` | The same |
   | A link with `link_opens = 1`, such as `<NavigationLink>` | Navigates the tab as a push (`presentation_hint = 1`) | The engine sends `CRANE_EVENT_OPEN_URL` with `target = 0` |
   | A link with `link_opens = 0` | Navigates the tab in place (`presentation_hint = 0`) | The engine sends `CRANE_EVENT_OPEN_URL` with `target = 0` |
   | A form with `get` | Navigates the tab | The engine sends `CRANE_EVENT_OPEN_URL` with `target = 0` |
   | A form with `post` | Navigates the tab | The engine sends the data, and the answer decides (§4.5) |
   | A script or a redirect | Navigates the tab | The engine ends the navigation and sends `CRANE_EVENT_OPEN_URL` with `target = 0` |
   | `window.open` | The engine sends `CRANE_EVENT_OPEN_URL` with `target = 1` | The same with `target = 0` |

   - **A tap on a link** goes to the engine as an `activate` (§4.2), and the page hears `click`, as from a button. If no script stops it, the engine follows the link, as in a browser: to a page of an own site, to a place on the page (item 8), to a file (§9.6), or out of the app with `CRANE_EVENT_OPEN_URL`. The same goes for `click()` of a script. A disabled link does nothing. `CRANE_EVENT_ACTIVATED` says that the click is over, also if nothing comes of it (§4.2). So the client MUST NOT call `navigate` for a link. It never opens the browser for one by itself, except for a link in a Markdown text, which has no element. The view of `template="destination"` is already on the page. The client opens it and sends nothing.
   - **Routers:** The router of a framework stops the `click`, loads what the next page needs, and then calls `pushState` itself. That is a push, too: after the `click` of a link with `link_opens = 1`, the next new entry that a script makes gets the hint of this link, however long that takes. Its address can be another one, for example `/login`. As soon as the user does something else on the page (`activate`, `edit_control`, or a `custom_event` with `is_from_user`), only an entry with the address of the link still gets it. It ends with this entry, and also with the `click` of another link, a form, a step through the history and a new page. `replaceState` makes no new entry, so it changes nothing here. All other entries that a script makes come in place, unless it says something else.
   - **A script says how its page opens** with [`document.startViewTransition({ types, update })`](https://drafts.csswg.org/css-view-transitions-2/), as on the web. Four names in `types` mean something here, with exactly these letters: `push`, `sheet`, `fullScreenCover` and `popToRoot` (`presentation_hint` 1, 3, 4 and 5). The first one of them counts. All others belong to the page. Without one of the four, nothing changes: the page comes in place, or as the link says.
     - The hint goes to the first new entry that a script, a form or a link of the page makes while `update` runs, until its promise has settled. `transition.types` counts as it is at this moment. A page from the server takes the hint when it begins to load, and has it however late it comes. `replaceState`, `location.replace`, a step through the history and another website take nothing from it. `skipTransition()` and a second transition do not end `update`. If several transitions can give a hint, the last one counts first.
     - It counts more than the hint of a link, and that one is used up, too. `source_node_id` still names the link. A place on the page is never a push, whatever a script says (item 8).
     - **Some routers make the entry first,** and call `startViewTransition()` when they have loaded what the next page needs. So if `update` makes no new entry, the hint is for the entry in front. That only goes for one that a script of this page has made in place, if the user has done nothing on the page since (`activate`, `edit_control`, or a `custom_event` with `is_from_user`), and if no other `update` has begun since. The engine MUST send `CRANE_EVENT_NAVIGATION` for this entry again before the first commit with a change that `update` has made, or when `update` is over: with `kind = 2`, the same `entry_key` and the hint.
     - **What the client does then:** Its native page in front has shown this entry in place, together with those before it. The page has not changed since `update` began, so the client MUST now do the same as for a new entry with this hint (§9.2). With 1, 3 and 4, it opens a native page, a sheet or a cover for this entry alone, with the transition of the platform, and the commits after this event are for that one. Below it is the native page that was in front before the entry. It stands only for the entries before this one again, looks as it does at this moment, and is a covered page (item 3). So nothing is on the screen twice, no page appears a second time, and the back button leads to where the user was. With 5, all other native pages go, and the first one stands for this entry alone. In every case, `entry_index` says where the entry is now. The page hears nothing of this, and neither the focus nor a scroll view moves by itself. If the user has gone back from this entry in the meantime, the client MUST do nothing.
     - The engine MUST have `document.startViewTransition()` as in a browser, also for a page that names none of the four. It calls `update` a moment later, when the script is done. Then `updateCallbackDone`, `ready` and `finished` settle in this order. What `update` opens does not wait for its promise. `CSS.supports("selector(:active-view-transition-type(a))")` MUST be true. Routers look for both, and otherwise leave the types out. No client animates the transition itself.
   - **`source_node_id`** names the link, or the button that has sent the form, also for the entry that a router makes later. The element belongs to the page that was in front before. So a client with several stacks knows in which one the entry belongs. It is null if a script or the app has done it alone, and after a step through the history.
   - **What a push is** depends on the element. In SwiftUI, a `<NavigationLink>` in the sidebar of a `<NavigationSplitView>` pushes nothing, but shows the page in the next column. The client knows that from `source_node_id`, and shows the page in place. Where the screen has only room for one column, as on an iPhone, SwiftUI then slides in the next column, with a back button to the sidebar. That button only changes the column and not the page, so the engine hears nothing of it.
   - **The app** can also say how it wants to show an address, with `presentationHint` of `navigate`, for example as a push after a tap on a notification.
   - A dialect whose toolkit has only one control for links uses it for both, with `link_opens = 0`: an own site navigates the tab, and another site opens in the browser.
   - `has_user_activation` says that the user has just tapped or pressed a key (the transient activation of the HTML Standard, which a redirect keeps). A tap counts for five seconds, and the first address of a tab has none. If a server leads to the address, the moment counts when the navigation began, however long the user or the server has needed since. So a payment page also opens if the server is slow. `retry(tabID, true)` counts like a tap for this, because the user has pressed "Retry", and `retry(tabID, false)` does not. The event uses up the tap, as `window.open()` does in a browser. So one tap is only good for one website, one window, one file (§9.6), or one of the calls that use it up (§8.2). If `has_user_activation` is false, the client MUST NOT open anything and emits `FYRE-NAV-004`. So `click()` of a script on a `<Link>` opens nothing, unless the user has just tapped. An address that the app itself opens never needs a tap: the client checks whether it is one of the own sites before it asks the engine, and opens every other one in the browser at once. So a page cannot open the browser by itself.
   - **Names of windows:** `window_name` is the `target` of a form, or the one of `window.open`. If a window that this app has opened with this name is still there, the client MUST show the address in it and bring it to the front. Otherwise, it opens a window and remembers the name. `print` and `Print` are two names. `window_name` is null for `_blank`, or if the script has named no window: then each address gets a new one. It is also null for the browser.
   - **How a new window looks:** `window_features` is the third argument of `window.open` as the script has written it, such as `width=400,height=600`, and an empty text without one. The engine MUST NOT change it, and the client MUST pass it on to the app. The app decides what it means, because a window belongs to the app. A window that is there already stays as it is, as in a browser.
   - **While a page still loads,** an address that its script opens takes the place of the page in the history (`presentation_hint = 2`), unless the user has just tapped on this page (HTML, 7.2.4). So "back" never leads to a page that only passes the user on.
   - **The fragment after a redirect:** If the new address has none, that of the address before it stays, as in a browser. `/comments#new` becomes `/article#new` if the server answers with `Location: /article`.
   - If the tab has shown no document yet, the client also shows the `error` screen (§9.3). This happens when the first address of the app redirects to a site that is not on the list. A retry opens the address that the app asked for, not the one it was led to.
   - Where the system has no browser, as on Apple TV and Apple Watch, the client MUST show the address to the user instead, for example in an alert.
   - `mailto:` and `tel:` links go to the system, too, whatever `link_opens` says.
8. **Places on a Page:**
   - An address that differs from the one of the page only in its fragment, such as `#prices`, names a place on the page. As in a browser, the engine loads nothing. That goes for a link, a form with `get` and `location.hash`. `pushState` and `replaceState` only change the address.
   - The place is the first element with this ID. The engine compares it first as it stands in the address, and then with its letters decoded. If there is none, an empty fragment and `top`, in any letters, stand for the start of the page.
   - The engine first sends `CRANE_EVENT_NAVIGATION`: with `kind = 1`, or with `kind = 2` if the page is at this place already or a script calls `location.replace`. Then the page hears `popstate`. After that, a commit of its own leads there: `ScrollIntoView(element, anchor = top)` and `SetFocus(element)`, or `ScrollTo(root, 0, 0)` for the start of the page. At last, the page hears `hashchange` if the place is another one. If nothing on the page fits, there is no commit.
   - A place on the page is never a push, whoever makes the entry, because the page is already there. If nothing on the page fits, as with `#/orders/5` of some routers, the address stands for another page, and a link with `link_opens = 1` pushes it.
   - A new page whose address names a place gets the same commit right after its navigation event, and hears nothing of it. A reload and a step through the history lead back to the positions of before instead (§10.4).
   - The client MUST carry out this commit, also if it still has the views. If the user scrolls before the element is on the screen, the client MAY drop the command.
9. **Pages in Place:**
   - An app is no browser, so a transition only comes where the developer has asked for it. Every new entry comes in place (`presentation_hint = 0`), unless the link is one for a push, or a script or the app says something else (item 7). That goes for links, forms, redirects, scripts with `pushState` or `location.href`, places on a page, deep links and `navigate`.
   - In place means: the client shows the new page where the one before it was, without a transition, and MUST NOT open a native page for it. The native page that is there stands for the new entry, too. For the history, it is an entry like any other, with `history.length`, `history.back()` and `popstate`. The screen changes in one step. Nothing on it moves or fades, whatever the `style` of the page says.
   - Only the event that makes an entry says how it comes, and no later step. So the client MUST remember by `entry_key` for which entries a native page stands, also after the user has gone back from it. A step from one of them to another one opens and closes no native page. A step from elsewhere to any of them opens one for all.
   - The back button of the native stack leaves a native page with all entries for which it stands, in one step. `goBack()` and `history.back()` go one entry. The first native page has no back button, as in a native app. If the user needs a way back from there, the page or the app has a button for it.
   - **What is on both pages keeps its view.** Two elements are the same as after a step back (item 3): same kind, tag and `id`, at the same place. A text field also needs the same `name`. So the tabs, the bars, a sidebar with its position and the keyboard stay as they are. What the user presses or opens, such as a button or a menu, gets a new view, so that nothing of that acts on the next page. So does a field for a password.
   - **Only the view stays, and nothing that the user has done with it.** A field shows the value of the new page, also if that is empty. What the user has typed, selected or not finished composing is gone, and "undo" does not bring it back. A sheet, a popover or a dialog that a modifier has opened closes, unless the new page opens the same one.
   - **The page begins at its start.** That goes for the scroll view that a `ScrollTo` for the root element moves (§10.4), but not for a column with another one behind it, such as a sidebar. If nothing in it has changed, or if the user is typing in it, it stays where it is. So do all other scroll views. After a step through the history, the engine says where the page was (§10.4).
   - **A screen reader** hears that there is another page, with its title, as when a native page opens. If its cursor is in a field that stays, it only hears the title.
   - With `presentation_hint = 2`, the new page takes the place of a single entry. All others of the native page stay. After `location.replace("/home")` at `/login#form`, `history.back()` leads to `/login`.
   - The hint counts from the entry that the engine had in front. If the user has already gone back from this native page, because the answer was on its way for too long, the client does not show the new page. The engine follows the user right after, with `returnToEntry` (item 4).
   - If the page before was in a stack inside of a page (item 4), the new one comes in this stack, and the elements around it are those of the new page. If the new page has no stack at this place, for example because it has no tabs, the whole native page shows it, also without a transition. What was in the stacks is there again when the history leads back to it.
   - A page in a sheet or a cover makes room for the next one in the same sheet. If a step from outside leads to one of these entries, the event has the hint of the sheet again.
10. **While a Page Loads:**
   - The app can always ask whether the tab loads something, and stop it. For a page in place, the client shows nothing by itself.
   - The engine says when a tab begins to load another page, whatever the reason is: a link, a form, a script, a call of the client, or a step to a page that it does not have any more. `CRANE_EVENT_NAVIGATION_STARTED` comes when the page in front has agreed to be left (§9.5), and before the server gets the request. For a form with files, it comes before the client reads them (§8.2). So the client can show the next screen of a push at once. The page in front stays, and the user can still use it.
   - A tab loads one page at a time. If this page comes, `CRANE_EVENT_NAVIGATION` with `kind = 0` says so, maybe with another address, because the server has led there. If it does not come, `CRANE_EVENT_NAVIGATION_ABORTED` says why. What there is to say about a failure, a file or another website comes right before that, with an event of its own. If the tab closes, nothing more comes.
   - There is no such event if nothing has to be loaded: for `pushState`, for a place on the page or another entry of it, for a page that the engine has kept, and for an address that opens outside of the app.
   - **Something newer takes its place.** That is another page, a step of the user through the history, or an address that opens in the browser or in another app. The answer of the server to the older one then counts for nothing. What a script does on the page itself does not end it, such as `pushState`, `location.hash` or `history.back()` within the page. Neither does a new window. Browsers are not all the same here, and this is what most of them do.
   - **If the user is asked first** whether to leave the page (§9.5), the older page still loads until the answer. After a yes, it does not come any more. After a no, it comes after all, because this page had agreed to be left for it before.
   - **`stop(tabID)`** ends it, for example with a button such as the one in a browser, and so does `window.stop()` of a script. As in most browsers, that also takes back what the same script has planned before, such as an address or a form, but no step through the history. The server can have the data of a form already.
   - **The next screen:** With a hint of 1, 3 or 4, and without an `entry_key`, the client MUST open the native page, the sheet or the cover at once, unless the page of the link comes in another column (item 7). It is no entry of the history. The engine still has the page below it in front, so what the user still sees of that page works as before, such as the tabs or a sidebar around the stack. The screen shows, in this order: the element with `template="destination"` in the link that `source_node_id` names, the `connecting` screen of the site, or a spinner. This element belongs to the page below. Nobody can use it, and it has no events. A page that is there in the same moment opens as if there had been no such screen. A toolkit chooses the transition when the screen opens. So if the page itself names one, such as a zoom out of a picture, it is too late for that. Then the client SHOULD say so with `FYRE-MOD-002`, unless what the screen has shown until then has named one, and point to `template="destination"`.
   - When the page comes, it takes over this screen, without a transition. A push opens in the stack that is in use (item 4). If the new page has no such stack, it covers everything instead, also without a transition.
   - If the page fails, the screen MUST stay, and show the `error` or the `disconnected` screen of the site, or one of the client, with a button for `retry`. The page below shows nothing of the failure. If the page does not come for another reason, the screen goes away. After `reason` 2, 3 and 5, nothing moves, because a file or the browser opens in front of the page before. After 0, another page can come in the same moment, for example when the user has tapped the link twice. It takes over the screen.
   - If the user goes back from a screen whose page is not there yet, the client MUST call `stop`, and not `goHistory`. The history has no entry for this screen, so a step would go one page too far. If the page was already on its way to the client, it does not come as a screen of its own. The engine follows the user right after, with `returnToEntry` (item 4). After a failure, nothing loads any more, and only the screen goes away.
   - **What the client has begun is the wish of the user:** `navigate`, `reload`, `retry` and a step. No script of the page in front ends that by itself, neither with `window.stop()` nor with an address, a form or a step to another page. Only when the user has done something on that page since, a script can do so. This is on purpose, although Firefox and Safari let the script win: in an app, the address from a notification must not lose against a timer of the page. Chrome does the same.
11. **After a Restart (§4.4):**
   - **`saveTab(tabID, maxBytes)`** returns all that a tab needs to come back, in at most `maxBytes`: each entry, in the history and outside of it (item 4), with its key, its address, the state that a script has given to `pushState`, the positions of its scroll views, and what the user has typed there. `sessionStorage` is there, too. No script runs for that, and no server is asked. Only the engine reads these bytes, so it decides how they look. It is empty if the tab has no page yet.
   - **`restoreTab(tabID, saved, entryKey)`** puts this history in place of the one that the tab has. All entries keep their keys. Then the engine loads the page of `entryKey`, or without one the page that was in front, as after a step through the history: `CRANE_EVENT_NAVIGATION_STARTED` has the key, and the page comes with `is_restored = false`, because its scripts start anew. What the tab has shown so far is gone at once, and nobody is asked (§9.5). Every other page only loads when the user or a script goes there. If the page does not come, the history stays, and `retry` tries it again.
   - **The client** shows all its native pages at once, with their titles, although they have no elements yet. So "back" works from the start. If the page in front was on a sheet or a cover, the user also sees the page below. The client MUST restore that one first, and call `returnToEntry` for the other one when it is there. If there are several in front of each other (§9.2), they open one after the other, from the lowest one on, each as soon as the page below it is there. So nobody finds an empty sheet behind another one. If the user goes elsewhere before that, or a page does not come, the rest stays closed.
   - **What the user has typed** follows the rules for a page that is built again (item 3), so passwords, files and controls with `autocomplete="off"` start anew. The bytes lie on the disk for longer than a page waits in the memory. So the engine MUST also leave out a control whose `autocomplete` has `current-password`, `new-password`, `one-time-code` or a name that starts with `cc-`, and a password in an address. The answer to a form with `post` comes back by its address, without the data and without what the user has typed there, because that can be another page.
   - **If there is not enough room,** what counts most goes first: the page in front, with its address, then what is typed there, its state and the positions of its scroll views. After that come the addresses of the other entries: those before it, from the last one on, then those outside of the history, and then those after it. No entry can be missing between two others. Then come their states, then `sessionStorage`, then the positions on the other pages, and at last what is typed there. Half of a `sessionStorage` could confuse a script, so each site has everything or nothing there, and the site in front comes first. What does not fit is left out, and something smaller that comes after it can still be there.
   - **The bytes can be damaged, or from somebody else.** The engine MUST check each length, and MUST NOT crash, whatever is in them. If it cannot read them, or if there is no entry with this key, `restoreTab` says so, and nothing changes. An entry whose address is not on one of the app's own sites any more is left out.
   - Browsers do not all do the same after a restart. In Chrome and Firefox, the states and `sessionStorage` are there again, but not in WebKit. What the user has typed is there again on every page in Chrome, on the page in front in Firefox, and nowhere in WebKit. Chrome also brings back a code and the number of a card. Here, an app does more for the user than most browsers, and less with secrets than Chrome.

### 9.2 Modal Presentations & FIFO Dialogs

1. **Presentation Hints (`PresentationHint` `0..5`):**
   - `0 = none`: in place, without a transition and without a native page of its own (§9.1). This is the default
   - `1 = push`: a native page of its own on the navigation stack, with the transition of the platform. Only after a link with `link_opens = 1`, or if a script or the app asks for it (§9.1, item 7)
   - `2 = replace`: in place, and the entry of the page before goes from the history
   - `3 = sheet` (present destination in a native modal sheet; dismissing via swipe/Escape syncs `history.back()` to the engine)
   - `4 = full_screen_cover` (present destination in an opaque full-screen cover distinct from `sheet`; dismissing syncs back to history)
   - `5 = pop_to_root`: the user is at the start again. All other entries go from the history, and all other native pages with them. This entry is the first one, and the first native page stands for it, without a push. What closes looks the same until it is off the screen
   - **Several in front of each other:** A page on a sheet or a cover can open the next one in the same way, such as "Choose a customer" from "New order". A new entry with hint 3 or 4 MUST then open in front, on a sheet or a cover of its own, and the one below stays open: a sheet on a sheet, a cover on a sheet, and a sheet or a cover on a cover. The page below is a covered one (§9.1, item 3), so everything that the user has typed there is still on it. Closing the one in front leads to the entry that the one below shows. `left` then names only the entries of the one that closes (§9.1, item 4). If one further below closes, everything in front of it closes with it. The same goes for a step through the history: it closes only what is in front of the page to which it leads. A toolkit that can only show one at a time shows the one in front, and brings the one below back as it was
   - A push on a sheet or a cover opens in the stack there, or else it closes all of them ([VML](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#the-back-button), Section 7.1)
2. **FIFO Pending Dialog Queue (`alert`, `confirm`, `prompt`, "Leave?" and "Send again?"):**
   - Incoming `CRANE_EVENT_DIALOG_REQUEST` payloads (`kind: 0=alert, 1=confirm, 2=prompt, 3=beforeunload, 4=send a form again`) MUST be enqueued in a strict FIFO `pendingDialogs` queue keyed by `requestID: u64`.
   - `origin` is the site that asks. If the app has more than one own site (§9.1), the client MUST show its host in the dialog, except with `kind = 3`.
   - With `kind = 3`, the client asks whether the user wants to leave the page. §9.5 says how.
   - With `kind = 4`, `message` and `default_text` are empty, because the question does not come from the page. The client asks in its own words, in the language of the user, whether to send the data of the form a second time, and says that something can then happen twice, such as an order (§4.5). `accepted` means yes.
   - A dialog MUST appear above everything that the page has open, also above a sheet, a cover or a popover that a modifier has opened.
   - Only its buttons answer a dialog. If the content that shows it closes, the client MUST NOT answer, and shows the dialog in what is left.
   - A script waits for its dialog, and the page does nothing until then. So if the toolkit does not have the dialog on the screen after 3 seconds, the client MUST emit `FYRE-VIEW-003` and show it once more, above what the user really sees. These seconds only count while the app is in front, nothing moves on the screen, and no other window or dialog of the app or the system is in front of the page. A client whose toolkit cannot say what is on the screen leaves this out.
   - Only the head dialog is presented natively at a time. When the user confirms, cancels, or submits prompt text, the client invokes `host.respondDialog(requestID, DialogResponse{ accepted, text })`, dequeues the exact matching `requestID`, and advances to the next queued dialog.
   - Closing a tab MUST auto-cancel any pending dialogs belonging to that tab so Crane's JS execution thread never deadlocks waiting for a response.
   - From the second `alert`, `confirm` or `prompt` that a page shows, the dialog MUST offer to show no more of them, with a checkbox or with a button such as "Block Dialogs", which also cancels it. If the user chooses this, the client MUST answer every other one of the page at once, as if the user had cancelled, until another page opens, as HTML allows with ["cannot show simple dialogs"](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#cannot-show-simple-dialogs). The questions with `kind` 3 and 4 MUST still appear.

### 9.3 4-Tier `<head>` Lifecycle Template Cascade & Per-Origin Disk Cache

Per [VML §5.4](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#54-four-tier-resolution-cascade), clients MUST strictly partition **BOTH Tier 1 (live in-memory `<head>`) AND Tier 2 (persisted disk cache)** by **canonical origin (`scheme://host[:port]`, normalizing default ports `80`/`443`)** so navigating across origins NEVER bleeds prior-origin lifecycle UI into a new origin, and MUST resolve lifecycle templates for `(kind: launch | connecting | disconnected | error, origin)` in strict priority order:

1. **Tier 1 (`liveRemoteHead` — Strictly Per-Origin In-Memory Map):** The `templates` of the most recent `reset_document` whose `url` has the canonical `origin` (§4.2), in the current process session. No other message says whose templates they are. MUST be keyed by canonical origin (never a single tab-global unkeyed slot that leaks across origin transitions).
2. **Tier 2 (`persistedRemoteHead` — Per-Origin Disk Cache):**
   - Only the templates of the app's own sites (§9.1) are saved, because no other site is shown.
   - A saved template counts for **30 days** after its site has last sent it (`updatedAt`), also in Tier 1. A document with `is_from_cache` changes nothing here, because the site has not sent anything: it saves no template, renews none, and removes none with `template="none"`. After that, Tiers 3 and 4 count. Each template has a date of its own: a site that sends only one of them does not renew the others. So a template that somebody has smuggled into a page does not stay forever, even if the site never sends templates itself.
   - Persisted per canonical origin (`scheme://host[:port]`) using a deterministic **SHA-256** hex filename hash inside the app's cache/application-support directory.
   - JSON envelope MUST carry `schemaVersion = 1`, `origin`, the serialized `<head>` lifecycle templates (`launch`, `connecting`, `disconnected`, `error`), and an `updatedAt` for each of them.
   - Hard disk budgets: **`<= 128 KiB` (`131,072` bytes) per origin** and **`<= 32` origins LRU** (evicting least-recently-used origins atomically, but never the site of the first address that the app opens).
   - The cache folder MUST belong to one app. Where the platform does not separate apps, its path MUST contain an identifier of the app, such as the bundle identifier.
   - **Asynchronous Off-UI-Thread I/O:** Tier-2 disk reads and writes MUST execute asynchronously off the UI/render thread (§4.3) so writing updated `<head>` caches never causes 60/120 fps frame hitches.
   - **Non-Destructive Merge Rule:** A page whose `<head>` omits lifecycle templates MUST NOT wipe previously cached Tier-2 templates for that origin. A page with `template="none"` on a direct child of its `<head>` (`clears_saved_templates`) removes them all, in memory and on disk. Templates of the same page are saved after that. An engine also sets `clears_saved_templates` for a page that comes with the header `Clear-Site-Data: "storage"` or `"*"`. Corrupt, oversized, or wrong-schema cache files MUST be discarded silently with `FYRE-LIFECYCLE-001` (never crashing cold start).
3. **Tier 3 (`bundled`):** VML that comes with the app, which hands it to its `FyreEngine` at the start. It guarantees branded offline UX on a fresh install with zero connectivity.
4. **Tier 4 (`builtIn`):** Minimal native toolkit fallback UI used **ONLY** when Tiers 1–3 do not supply `kind`.

**When `error` Is Shown:** Only when a navigation has failed, or when the first one of a tab has led out of the app or to a file (§9.1, §9.6). A page with an error status is shown itself, and the lifecycle templates in its `<head>` count like those of every other page.

**Styles of a Lifecycle Template:** A template can be shown before the engine has started, when no stylesheet can be read. So the engine sends each template with its finished `resolved_styles`, and the client saves them with it. The styles in a bundled file (Tier 3) come from `style` attributes only.

**What a Lifecycle Template Can Do:** It shows something, and offers the three actions of [VML, Section 5.6](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#56-offline-local-actions--dynamic-error-context): `retry`, `reload` and `back`. Links, text fields and all other controls in it do nothing, and its events go nowhere. That includes everything that talks to the system by itself, such as sharing, pasting, signing in, dragging and the dialogs for files. People can still select and copy its text, for example the number of an error. It loads nothing from the network: it can show symbols, images of the app and `data:` images. The client reads these by itself, because it can show a template before the engine has started.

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
   - `<Button action="retry">` — Calls `retry(tabID, true)`: the engine repeats the last navigation that has failed, or reloads the page if none has. Before it sends a form a second time, it asks (§4.5). If there is no tab yet, the client opens it again.
   - `<Button action="reload">` — Reloads the active tab session.
   - `<Button action="back">` — Dismisses an uncommitted failure cover over an intact `<body>`, or traverses history backward if no `<body>` is rendered.
   - The elements of a lifecycle template are not elements of the live document. A client MUST NOT send their node IDs to the engine. It drops every other input from such a screen, in-app links included, and emits `FYRE-EVT-002`.
   - `<Text context="errorMessage | statusCode | failedURL">fallback</Text>` — Substitutes the live runtime error string, HTTP status code, or failed URL when non-null; otherwise renders the element's static child text.
4. **PWA `autoReloadOnReconnect` Policy:**
   - When `FyreReachabilityMonitor` transitions from offline to online:
     - If `ConnectionState` is `disconnected` or `error` (or a navigation failed while offline), the session SHOULD automatically retry the failed route with `retry(tabID, false)` (when `autoReloadOnReconnect` is enabled, default `true` for failed/disconnected states).
     - If `ConnectionState` is already `connected` (e.g., an active offline PWA page), the client MUST NOT blindly force-reload the page unless the host application explicitly opts in.

### 9.5 Leaving a Page

[VML, Section 7.4](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#74-leaving-a-page) says how a page asks before the user leaves it: it cancels the event `beforeunload`. The engine MUST follow the [HTML Standard](https://html.spec.whatwg.org/multipage/browsing-the-web.html#preventing-navigation), except where this section says something else. The engine finds out whether a page wants to ask, and the client asks the user.

A page is **left** when it goes off the screen, and nobody sees a way back to it. A page that another one covers is not left: the user knows that it is still below. So it hears `beforeunload` as in a browser, but nobody asks the user. The same goes for a page that another stack still shows. Going back leaves a page, because most apps have no way forward. So does a page that comes in place (§9.1), as in a browser, although the history can still lead back. If the engine cannot keep a page, this one is left as soon as another one covers it.

#### When the Page Hears It, and When the User Is Asked

| What happens | The page hears `beforeunload` | The user can be asked |
|---|---|---|
| Another page comes in place of this one (`presentation_hint = 0`): after a link, a form, `location.href`, a deep link or `navigate` of the app | Before the request is sent | Yes, for all entries of this page |
| Another page takes its entry, too: after `location.replace()`, after a link or a form with `get` to the address of the page itself (§4.5), when a script opens it before this page has loaded (§9.1), or with the hint `replace` | Before the request is sent | Yes, for this entry, unless the page has another one that stays |
| Another page comes with the hint `pop_to_root` | Before the request is sent | Yes, for all pages |
| Another page covers this one, with the hints `push`, `sheet` and `full_screen_cover` (§9.2) | Before the request is sent | No |
| The user goes back, by one page or by several, or closes a sheet or a cover that a navigation has opened. A script calls `history.back()` | At once | Yes |
| The user goes to a page in another stack that is still there, such as that of another tab | At once | No |
| The user or a script loads the page again | At once | Yes |
| The window closes, the user quits the app, or a script calls `window.close()` | At once | Yes |
| The page stays: after `pushState`, also with the hint `pop_to_root`, after a link to a place on it, with another website in the browser, or with `mailto:` | No | No |

1. **Before the Request:** As in a browser, the page hears `beforeunload` before anything is sent, and the user is asked then. After a no, the server hears nothing of it. After a yes, nobody is asked again when the answer comes. The answer can also be a file (§9.6), `204` or a failure. Then the page stays after all.
2. **Covered Pages** run no scripts, so they hear nothing. The engine remembers for each of them whether it has cancelled the event when it was covered. That counts when the user goes back from it, when the window closes, and with the hint `pop_to_root`. A page that has made room for one in place does not ask while it is off the screen: the user has agreed to that. When it comes back, everything is there that the user has typed, and it can ask again.
3. **Something to Lose:** Nobody is asked about a page on which the user has done nothing. Only what gives a user activation counts (§4.2), and only on this page. The standard also hands an activation on to the next page of the same site. That does not count here, because in an app nearly all pages belong to one site.
4. **One Question:** The user is asked at most once each time, for all pages together. Until the user has answered, the engine ignores everything else that leads out of the page, except `closeTab` with `promptUnload = false`. After a no, a script can only lead to a question again when the user has done something on the page since. Until then the page stays, and the console says why. If a page that came from a `post` is loaded again, there can be two questions (§4.5), and the one about leaving comes first.
5. **One Second:** The engine waits at most one second for the page in front, and then goes on as if this page had not cancelled the event. So a script that hangs cannot hold the user. What covered pages have said still counts. If the user has to be asked about one of them anyway, the engine does not wait for the page in front. After a call of the client, such as `goHistory`, this second begins with the call. While the question is open, no time counts.
6. **Nothing Goes Too Early:** If the user says no, nothing changes. If the user wants to go somewhere else while another page is on its way, that one still loads until the user has agreed (§9.1, item 10). If its answer comes while the question is open, it waits. After a yes, it is dropped. After a no, the page comes as it was asked for, also the answer to a `post`. If the user says yes and the other page then does not load, this page is still there (§9.1).
7. **Without the User:** `retry(tabID, false)` asks nobody (§4.5). If the page cancels the event, it stays.

If a page that is left has cancelled the event and nobody is asked, or if a page answers too late, the engine says so with `CRANE_EVENT_CONSOLE`, as a warning. It also says so if the client forgets such a page, if there are too many entries outside of the history, or if a script goes back to the start with `pushState` and `popToRoot` (§9.1).

#### What the Client Knows Before

A swipe begins before anybody can ask. So the engine tells the client beforehand which page can ask, with `CRANE_EVENT_BEFOREUNLOAD`. `entry_index` is the first entry that this page has in the history. If several pages can ask, it is the one nearest to the user. If there is none, as at the start, it is `-1`. For a page outside of the history (§9.1), it is `2147483647`.

- The page in front can ask if it listens for `beforeunload`, and the user has done something on it.
- A covered page can ask if it has cancelled the event, and the user has done something on it and has not left it since.

The event comes whenever this changes, for example with the first letter that the user types. After a navigation, it comes after the navigation event. It does not say that the page will ask: a page can listen and have nothing to lose. Only the page knows that, and it says so when the user wants to leave.

While a page can ask, the client MUST ask the engine first if the window closes, and if the user leaves this entry. With `goHistory`, the target is then before `entry_index`, and `entry_index` is not after the entry in front. With `returnToEntry`, the entry is in `left`. If `entry_index` is `2147483647`, that goes for every entry in `left` that is not in the history. Every other step, such as one in another stack, goes on as always.

1. It takes nothing away by itself. The page, the sheet and the window stay. What a finger has already moved waits there, or springs back.
2. It calls `goHistory`, `returnToEntry` or `closeTab`. If nobody has to be asked, the navigation event or `CRANE_EVENT_TAB_DESTROYED` comes at once. Then the client takes the page or the window away, with the animation that it always has.
3. If neither this event nor the question has come after two seconds, the client goes on without the engine. It takes the page away, or closes the tab with `promptUnload = false`.

Every other step works as always: the page follows the finger, and the client goes back before the engine has answered.

Some toolkits cannot hold a page or a sheet, and a page can begin to listen in the last moment. Then the client has already gone when the question comes. It MUST bring back what the user has left, as after a failure (§9.1), and ask there.

#### The Question

It comes as `CRANE_EVENT_DIALOG_REQUEST` with `kind = 3`. `message` and `default_text` are empty, because the page does not choose the words. The client asks in the language of the user whether to leave the page, and says that changes may be lost. A page can also have another reason, such as an upload that is still running, and the words have to fit that, too. The dialog looks like the one with which apps on this platform ask about unsaved changes. `accepted` means that the user leaves.

#### Going Back and Closing

```c
/* crane_mock.h */
crane_mock_status crane_mock_host_create_tab(crane_mock_host_t *host, crane_bytes_t initial_url, crane_bytes_t profile_wire,
                                             bool is_script_closable, crane_tab_id *out_tab_id);
void crane_mock_host_go_history(crane_mock_host_t *host, crane_tab_id tab_id, int64_t delta);
void crane_mock_host_return_to_entry(crane_mock_host_t *host, crane_tab_id tab_id, crane_bytes_t entry_key, crane_bytes_t url,
                                     crane_bytes_t left_wire);
void crane_mock_host_forget_entry(crane_mock_host_t *host, crane_tab_id tab_id, crane_bytes_t entry_key);
void crane_mock_host_close_tab(crane_mock_host_t *host, crane_tab_id tab_id, bool prompt_unload);
```

- **`goHistory`** leaves every page that a step back goes over. **`returnToEntry`** leaves the pages of the entries in `left`, and no others. The engine asks once for all of them. If the user stays, nothing has moved, and the client hears that as after `goHistory`: an event with `kind = 3` for the page that stays.
- **`promptUnload`:** If it is true, the engine asks as for a step back. When the tab is closed, `CRANE_EVENT_TAB_DESTROYED` comes, and only then the client closes the window. If the user says no, nothing comes. If it is false, for example because the window is already gone, the tab closes at once, and no page hears `beforeunload`.
- **Several tabs in one window:** If several tabs of a window can ask, or one that the app does not show right now, the client MAY ask once for all of them, because a closed tab cannot come back.
- **`window.close()`** only works in a tab that the client has made with `isScriptClosable`. Then `CRANE_EVENT_TAB_DESTROYED` tells the client to close the window. The client MUST pass true for a window that it opens after `CRANE_EVENT_OPEN_URL` with `target = 1`. It MAY do so for others that it can close, such as a window of the app with a "Done" button in its page. Everywhere else, `window.close()` does nothing, and the console says why. The HTML Standard also allows it in a window with a single entry in its history. That does not count here, because an app could lose its only window.
- **What Is Around the Tab:** The client does the same if the tab goes together with something else, for example with a sheet of the app, or when the user goes back from the first page to a screen of the app. If the user quits the app, the client closes one tab after the other, and stops when the user wants to stay.
- **When the System Asks:** Some systems ask by themselves, and an app can only tell them beforehand to do so. An iPad does that when a window closes. The client tells the system so while a page can ask. It MAY let the system ask elsewhere, too, for example with `dismissalConfirmationDialog` in SwiftUI. The page itself is not asked there. If the engine then asks, the client answers yes by itself, so that nobody is asked twice. If a page has such a dialog of its own, with a modifier of the dialect, this one counts, and the client asks nothing.
- **When Nobody Can Ask:** A phone can end an app in the background, and some systems close a window without asking the app. Then the page hears nothing.

### 9.6 Files From a Server

[VML, Section 7.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#75-files-from-a-server) says what the user gets when a server answers with a file. The engine loads the file and writes it to the disk. The client says where, shows how much of it is there, and gives it to the user.

Nothing changes in the tab: not the page, the address, the title or the history. As after `204`, the page hears nothing when the file comes. It has only heard `beforeunload` before the request, as before every other page (§9.5). It does not learn what the user does with the file.

#### Which Answers Are Files

The first row that fits counts:

| The answer | What it is |
|---|---|
| `204` or `205`, also with `Content-Disposition`. A browser saves an empty file then, which helps nobody | Nothing (§9.1) |
| A status of success (`2xx`) with `Content-Disposition: attachment`, whatever its type is, also VML or HTML | A file |
| VML of the dialect, whatever its status is | A page (§9.1). Without any content, it is a failure |
| A status below 200 or from 400, also with `attachment` | A failure (§9.1) |
| HTML, XHTML, VML of another dialect, or nothing at all: no type and no content | A failure |
| Everything else: a PDF, a picture, a video, an archive, a text, JSON, an unknown type | A file |

- The type is the computed type of the HTML Standard, without parameters. So the engine finds it out from the content if the server sends none.
- An unknown word in `Content-Disposition` means the same as `attachment`, but `inline` changes nothing ([RFC 6266, Section 4.2](https://datatracker.ietf.org/doc/html/rfc6266#section-4.2)).
- Another website opens in the browser, whatever it sends, also after a redirect (§9.1). Only its answer to a `post` can be a file. If it is none, §4.5 says what happens.
- Some servers send a page with the wrong type. If a file begins like a VML page, the engine SHOULD say so with `CRANE_EVENT_CONSOLE`, as a warning.

#### From the Engine to the Client

1. **The Offer:** `CRANE_EVENT_FILE` comes as soon as the headers are there, and the first bytes, if the type depends on them. The engine loads no more until the client has answered. It MAY limit how many files a tab loads at once, but not to less than ten. One more is a failure.
2. **The Answer:** The client calls `respondFile(fileID, path)`. It MUST do so at once, before it asks the user anything, because a server does not wait for long. `path` is the full path of a file that does not exist yet, in a folder that the client has made for this file alone. Without a `path`, the client refuses the file, and the engine ends the connection.
3. **The Content:** The engine writes it into the file as it comes. A file can have many gigabytes, so the engine and the client MUST NOT hold all of it in memory.
4. **How Much Is There:** `CRANE_EVENT_FILE_PROGRESS` says it, at most ten times a second, and once at the end. `received` counts the bytes in the file. It gets smaller if the engine has to start again. If nothing more comes for a while, the last number still comes within a tenth of a second. `size` is missing if the server does not say it, or if it compresses the content.
5. **Cancelling:** The client calls `respondFile` again, without a `path`. After that, no event comes for this file.
6. **A Broken Connection:** The engine SHOULD go on where it has stopped, as browsers do: with `Range` and `If-Range`, only if the server has sent a strong `ETag` or a `Last-Modified`, at most five times for each file, and never by itself for the answer to a `post`. If the server has another version by now, the engine starts again. A part with the `ETag` of another version does not count. If nothing of this works, or if the file ends too early, `state` is `2`.
7. **Trying Again:** After `state = 2`, the client can call `retryFile(fileID)`, when the user wants it. The file keeps its `id` and its path, and the engine goes on where it has stopped, or starts again. For the answer to a `post`, it asks first (§4.5). If the server now answers with something else, `state` is `2` again. The engine keeps what is on the disk until the client calls `respondFile` without a `path`, or until the tab closes.
8. **A Disk That Is Full:** If the file cannot be written, `state` is `3`, and the file has ended.

The engine deletes every file that has ended without being complete.

A file belongs to the tab and not to the page, so the user can go on to other pages. When the tab closes, its files end, too. `retry(tabID, …)` has nothing to do with them.

#### Safety

1. **Only After a Tap:** `has_user_activation` says whether the user had just tapped or pressed a key when the navigation began (§9.1), however long the server has needed since. It is also true if the client has begun the navigation, for example with a deep link. If it is false, the client MUST refuse the file and emits `FYRE-NAV-004`. The event uses up the tap for everything that needs one, so a page cannot load several files with it, or open the browser as well.
2. **The Name** comes from the server. The engine finds it as the [HTML Standard](https://html.spec.whatwg.org/multipage/links.html#downloading-resources) says: in the header, or else in the last part of the address. In `filename`, it also decodes escapes such as `%20`, as Chrome and Firefox do, if the whole name is valid UTF-8 then, and words as in an old mail, such as `=?UTF-8?B?w5xiZXI=?=` (RFC 2047, with `B` or `Q`). Such a word stands between white space, and white space between two of them goes. One that is broken, or whose encoding the engine does not know, stays as it is. It MUST take only the last part of a path. As Chrome and Firefox do, it MUST write `_` for signs that no file can have on some system (`"`, `*`, `:`, `<`, `>`, `?` and `|`), for control characters, and for signs that nobody sees or that change the direction of the text (U+00AD, U+061C, U+200B to U+200F, U+2028 to U+202E, U+2060 to U+206F, U+FEFF, U+FFF9 to U+FFFB, and U+E0001 to U+E007F). It MUST leave out dots and white space at both ends. It shortens the name to 200 bytes, but keeps the ending. If nothing is left, `name` is empty.
3. **The Ending:** The client adds the usual ending of `type` if the name has none. It does the same if the system would run a file with this ending as a program, but `type` says that it is something else. So a PDF with the name `invoice.pdf.exe` becomes `invoice.pdf.exe.pdf`. An unknown type (`application/octet-stream`) says nothing. The client always shows the name with its ending. For an empty name, it has a word of its own.
4. **Programs, HTML and SVG:** The client MUST NOT open a program, a script, an HTML file or an SVG file. The user can only save them. The preview of a system can load pictures and styles for HTML and SVG from any server, so the sender would hear who opens the file, and when.
5. **The Mark:** Some systems have a mark for files from the internet, such as the quarantine of macOS and the Mark of the Web of Windows. The client MUST set it before the user gets the file.
6. **Another Website:** If `url` does not lead to one of the app's own sites, the client shows its host.

#### What the User Gets

1. **While the File Loads,** the client changes nothing on the page, and not the link either. If the file is not there after one second, it shows the name, how much of it is there, and a button to cancel. The page stays usable.
2. **When the File Is There,** the client shows it in the preview of the system, or in the app that the system has for this type. With `is_attachment`, the server wants the user to save it. Then, and also if nothing can show it, the client opens the dialog in which the user chooses a place. That can be while the file still loads. A preview from which the user can save the file, such as Quick Look on an iPhone, is enough for both.
3. **If the User Has Gone On** to another page, nothing opens by itself. The client says that the file is there, and opens it after a tap.
4. **If It Does Not Work,** the client says so in its own words, in the language of the user. With the `state` `2`, the user can try again (`retryFile`).
5. **Without a Place for Files,** as on an Apple TV and an Apple Watch, the client refuses the file. It tells the user the name, and that this device cannot open it.
6. **If the Tab Has Shown No Page Yet,** the client also shows the `error` screen (§9.3) behind the file. A window that a script has opened closes with the file instead.
7. **What the App Can Change:** An app can refuse files or deal with them itself, for example to show a PDF in a view of its own. A client offers a function for that. It gets what `CRANE_EVENT_FILE` says, and the file when it is complete.
8. **Cleaning Up:** The client deletes a file when the user no longer needs it, and at the start of the app all that are left.

---

## 10. Media, Remote Fonts, Animations, Accessibility, Focus, Scroll & Geometry

### 10.1 Remote Web Fonts (`FyreFontRegistry`)

GUI conformance classes MUST implement `FyreFontRegistry` to support both VML `<FontFace>` elements and VSS `@font-face` rules delivered via `CRANE_EVENT_FONT_FACE` (§4.2):

1. **CSS Fonts Level 4 Matching:** Match requested `(family, weight 100–900, slant normal|italic|oblique)` to the closest registered face per CSS Fonts Level 4 weight-distance and slant fallback rules (case-insensitive family match). A text that is bold or italic only because of an element around it MUST also get that file of its family if the file comes after the text has been drawn. Of several fonts with one name, only the rule or the `<FontFace>` says how bold and how slanted each of them is, and never its file, and the files can be of different families. From a variable font, a rule gets exactly its weight on the axis `wght`. A rule with a range of weights lets the text choose.
2. **`font-display` Support:** Honor `auto`, `block`, `swap`, `fallback`, and `optional` (`FontDisplay` `0..4`). The time of `block` counts for each font by itself: a text MUST show nothing while the one font that it needs is in its block period, even if another font of its family is there ([CSS Fonts 4, Section 3.2](https://drafts.csswg.org/css-fonts-4/#font-display-desc)). Such a text MUST take the space of the font that it would show otherwise, and assistive technology MUST be able to read it. Only its letters are hidden. What stands next to it, such as a picture in the same stack, stays visible.
3. **Raw Binary `font_bytes`, Size Cap, URL Allowlist & Format Validation (`FYRE-FONT-001` & `FYRE-FONT-002`):**
   - Inline font payloads arrive in `font_bytes: opt_bytes` as **raw SFNT binary bytes** — NEVER base64 or UTF-8 string. The client loads `src_url` with `loadResource` (§8.2), for the `<FontFace>` or for the root of the page if the font comes from a stylesheet. It leaves `accept` empty, because the engine writes every font as SFNT. Any temporary disk files written for OS font registration MUST derive extensions solely from validated SFNT magic bytes (`.ttf`/`.otf`/`.ttc`), NEVER raw URL path extensions.
   - Enforce a hard **16 MiB (`16,777,216` bytes)** per-font download/payload cap (`FYRE-FONT-001` if exceeded, corrupt, missing, or non-SFNT).
   - **Checked by the Engine:** A font consists of tables that point to each other, and a broken one is a well-known way into a program. So the engine MUST check each font of a page before the client gets it, from `loadResource` (§8.2) or in `font_bytes`. As the [OpenType Sanitizer](https://github.com/khaledhosny/ots) does for Chrome and Firefox, it takes the file apart, checks `cmap`, `head`, `hhea`, `hmtx`, `vhea`, `vmtx`, `maxp`, `name`, `OS/2`, `post`, `kern`, `loca`, `glyf` and `CFF`, and writes the file anew, as SFNT also for WOFF and WOFF2. It also refuses a glyph whose program never ends, and one that consists of others in more than 64 levels or with more than 65,535 points. It hands on the tables for layout, variations and color as they are: `BASE`, `GDEF`, `GPOS`, `GSUB`, `STAT`, `avar`, `cvar`, `fvar`, `gvar`, `HVAR`, `MVAR`, `VVAR`, `CFF2`, `COLR`, `CPAL`, `CBDT`, `CBLC` and `sbix`. The programs for small screens stay in the font as well, as in both browsers: `cvt`, `fpgm`, `prep`, `gasp` and the instructions in `glyf`. Nobody can say beforehand what they do, so the engine only checks how large they are. It leaves out all other tables. Of several fonts in one file (`.ttc`), the first one counts, as in Chrome and WebKit. If the status is not 2xx, the client gets no bytes, because no browser uses such a font. The client hears nothing of a font until all of it is there and has passed the check, and it cannot ask for only a part of it. A font that does not pass counts as one that is not there, and the console says why. The client hears `reason = 3` and reports `FYRE-FONT-001`. A font that the page brings itself then comes without `font_bytes`.
   - A client whose font engine reads one of the tables for layout, variations or color without checking it MUST take that table out first. If it runs the programs for small screens without a limit for their steps, their numbers and their storage, it MUST take these out, too.
   - A client MUST NOT give its font engine a font from the web that has not come from the engine. The fonts of the app itself need no check. Until its engine makes this check, a client whose font engine does not check where a table points, such as `stb_truetype`, MUST NOT load fonts from the web, unless the developer turns that on.
   - Where the native platform font engine (`CoreText`, Android `Typeface`, `QFontDatabase`) requires raw SFNT containers (`.ttf`, `.otf`, `.ttc`) and receives un-decoded WOFF (`wOFF`) or WOFF2 (`wOF2`) bytes directly, the client MUST reject the container cleanly with **`FYRE-FONT-002`** (instructing Crane / server to decode WOFF/WOFF2 to SFNT first).
4. **Lifecycle Events & Off-UI Resource Hygiene:** Upon registering or failing a `<FontFace>` face with non-zero `node_id`, the client MUST dispatch `InputEvent.CustomEvent` (`"load"` or `"error"`) on `node_id` in the tab `tab_id`, also when it has no address or no name, or when its address is refused, and whether or not the element has an `onload` or `onerror` attribute. A listener that a script has added is not visible to the client. An element on a covered page hears them only when the user comes back (§5.4). Fonts MUST be loaded and decoded off the UI/render thread, and GPU/font atlas rebuilds (such as `ImFontAtlas`) MUST execute strictly outside locked render passes (§4.3). Each new page asks for its fonts again, as for its images (§10.2). An element hears of its font once, also if the server then has another file or none.
5. **Fonts of Another Site:** A page can only use the fonts that it names itself, and those of the app. Pages of the same origin can share the files, and pages of another origin cannot. Where the system finds a registered font by its names in the whole process, the client MUST register it under names that no page can know. Otherwise other pages could use it, or get it in place of another font with the same names.
6. **TUI Skip Rule (§1.3):** Terminal clients MAY skip OS font registration (as the host terminal emulator owns typography), while preserving font weight/style attributes (`bold`, `italic`, `dim`, `underline`) in cell styling.

### 10.2 Asynchronous Media (`FyreImageLoader` & `<AsyncImage>`)

1. **GUI Clients (`FyreImageLoader`):**
   - Bounded LRU cache of decoded images in memory (cleared on `handleMemoryPressure`). A client MUST NOT keep images, fonts or 3D models for the next start of the app: the engine has the HTTP cache ([VML §5.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#52-boundary-between-crane-pwa-caching-and-native-lifecycle-templates)), and only the engine knows how long a file is good for.
   - **A New Page Asks Again:** Each new page, also after a reload, MUST ask the engine (§8.2) once for each address of an image, a font or a 3D model that it uses, also if a page of the same origin has left the file in memory. Until the answer comes, it MUST show that file at once. Only a file that the server has sent with `Cache-Control: no-store` MUST NOT appear before the answer. If the new file is the same, nothing changes, and the client SHOULD NOT decode it again. Otherwise the new one MUST take its place everywhere on the page. If there is no answer, the old one stays. After an answer without a file that the client can show, such as `404`, the old one goes, too. A page that the engine has kept asks for nothing when the user comes back. A client MAY let go of a 3D model as soon as no page shows it.
   - Loading and bitmap decoding MUST execute off the UI/render thread (§4.3). Every GPU texture uploaded for `<AsyncImage>` MUST have deterministic eviction/destruction performed strictly outside locked render passes.
   - **Mandatory Pre-Decode Dimension & Pixel Cap (`<= 4,096 × 4,096`):** Before allocating ANY full decoded bitmap buffer, `FyreImageLoader` MUST inspect image container headers (`CGImageSourceCopyPropertiesAtIndex`, `BitmapFactory.Options.inJustDecodeBounds = true`, `QImageReader::size()`, or header probe) and enforce a hard cap of **`<= 4,096 × 4,096` pixels** (`<= 16,777,216` pixels) on desktop/mobile (`<= 1,024 × 1,024` on watchOS/Wear OS/embedded low-memory targets). The cap counts pixels, so a panorama MAY have a longer side, as far as the graphics chip can draw it. An image with more pixels MUST be decoded smaller, and its layout goes by the size of its file. A client MUST NOT decode a file at all whose header names more than 67,108,864 pixels (`8,192 × 8,192`), or more than the cap if the decoder needs the whole image in memory to make a smaller one.
   - **Only the Pixels That a View Needs:** A client SHOULD decode an image only as large as its view needs it on the screen, and it MUST look as sharp there as in the image view of the platform. It SHOULD do so in steps, such as half the pixels, so that a window that somebody resizes does not decode at each point, and views that need the same step share one image. If the view gets larger, by its layout, a zoom or another screen, the client MUST decode the image again off the UI thread, MUST show the smaller one until then, and MUST NOT ask the engine again. If the view gets smaller, the image MAY stay. The page does not notice any of this: without `resizable()`, an image has the size that its file says, and a stretched one has the shape of its file. An image gets all pixels up to the cap without `resizable()`, with tiles or fixed edges, without interpolation, and with a modifier of the app. A client that keeps the file on the disk MUST make sure that it is gone when the app ends, and MUST keep a file with `Cache-Control: no-store` only in memory.
   - Every image comes through the engine, which checks its address (§8.2), also one with `data:`.
   - `<AsyncImage url="...">` MUST support named template slots: `phase.empty` (loading), `phase.success` (loaded image), and `phase.failure` (error/fallback).
   - A `data:image/*` address that is too large or holds no image that can be decoded MUST render the `phase.failure` slot and emit `FYRE-ATTR-001`.
2. **Video (`<VideoPlayer>`):**
   - The player of the system MUST NOT load by itself, because it would load from every address, past the rules of the page. The client asks the engine for each part that the player wants (§8.2), and keeps nothing.
   - A video in one file needs a server that sends byte ranges.
   - **A stream (HLS)** is a list of parts, mostly in several qualities. The client gets each playlist and each key like any other file of the page, and leaves out every tag that it does not know, because it could hold an address. It asks the engine whether the page may load each part (§8.2, item 8), and checks where the name of its host leads (§5.3), before the player hears of it. The player then loads the parts itself: only so it knows how fast the line is, and which quality fits. It MUST NOT send the cookies of the app, or keep those of the server in the app. Where it does that, as on a Mac, the client loads the parts and hands them over.
   - **Redirects:** Every redirect is checked, as in a browser, with one exception: if the player loads a part of a stream itself, nobody can check where the server sends it on to. So this request can also reach another website that the page may not use, or the network of the user. It has no cookies of the app, and the page never sees the answer. A browser checks these, too. This is different on purpose, because the player can only choose the quality of what it loads itself.
   - A stream that needs the DRM of the system (FairPlay) does not play. The client sees in the playlist which parts need it, and says so with `FYRE-ATTR-001` as soon as it has read it, because the player of a simulator never asks for their key. If the stream begins with such a part, it fails at once. If it begins with others, the player of the system decides: that of a Mac asks for all keys at once, and plays nothing without them, also not the beginning. The client leaves out `EXT-X-SESSION-KEY`: this tag only says earlier which keys the parts need.
   - Where the client cannot load parts for the player, as on Apple Watch, it loads the whole file first, once the element is on the screen, and takes at most 50 MB and no stream.
   - Offline, loading and error screens (§9.3) load no video.
3. **TUI Clients:**
   - Render `<Image>` / `<AsyncImage>` using **Unicode half-block (`▀` / `▄`) truecolor ANSI cells** when `color-depth=truecolor` and pixel data is available, degrading cleanly to 256-color/ASCII art or `[alt]` text (and `phase.failure` slot) on monochrome or text-only terminals.

### 10.3 Declarative Animations & Reduced Motion

1. **System `reducedMotion` Synchronization:**
   - Clients MUST observe OS reduced-motion settings, mirror them into `ClientProfile` (`reduced-motion=true|false`), and expose them to all animation views and scroll transitions.
2. **Reduced-Motion Suppression Contract:**
   - When `reducedMotion == true`, continuous/spring/keyframe/phase animations (`<PhaseAnimator>`, `<KeyframeAnimator>`, `<AnimatedBox>`, animated `scrollTo`/`scrollIntoView`, transition bounces) MUST either jump directly to their settled target state or cross-fade gently without parallax/scaling/bouncing motion.
3. **Animated Updates:** `fyre.withAnimation(animation, callback)` runs `callback` in the page and sends everything that it changes in the document as one commit with that `animation` (§4.2). Elements that are added, removed or moved also animate if an element around them has the modifier `animation(...)` without a `value`: it covers every change in its list of children. `animation` is a string in the dialect's own syntax, such as `".bouncy"`. When `reducedMotion == true`, neither of the two moves anything, and the client applies the commit at once.

### 10.4 WAI-ARIA Accessibility, Focus Sync, Scroll & Live Geometry

#### 1. Mandatory Standard WAI-ARIA Mapping (14 Attributes: `role` + 13 `aria-*`)
Every client MUST parse and bridge all **14 standard WAI-ARIA attributes** (`role` plus 13 standard `aria-*` attributes) from `FyreNode.attributes` onto the platform's native accessibility tree (`Accessibility` modifiers in SwiftUI, `Modifier.semantics` in Jetpack Compose, `QAccessible` / Qt Quick `Accessible` in Qt, GTK `Accessible`, AccessKit/ATK, and structured screen-reader / focus metadata in TUI). Only standard WAI-ARIA roles and attributes are permitted; non-standard attributes or roles MUST NOT be invented:

| # | Attribute | Required Standard WAI-ARIA Mapping |
|---|---|---|
| 1 | `role` | Standard WAI-ARIA semantic role (`button`, `link`, `heading`, `banner`, `navigation`, `main`, `complementary`, `contentinfo`, `img`, `alert`, `status`, `search`, `tab`, `tablist`, `tabpanel`, `dialog`, `alertdialog`, `list`, `listitem`, `menuitem`, `region`, `checkbox`, `radio`, `switch`, `slider`, `progressbar`, `textbox`, `none`/`presentation`) |
| 2 | `aria-label` | Accessible label overriding or supplementing visual text |
| 3 | `aria-description` | Accessible extended description / help text *(standard WAI-ARIA; companion `aria-describedby` MAY also be bridged)* |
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
| 14 | `aria-live` | `"off"` \| `"polite"` \| `"assertive"` live-region announcements (`role="alert"` implies `assertive`; `role="status"` implies `polite`) |

**Roles:**
- `button`, `link`, `tab`, `menuitem`, `checkbox`, `switch`, `radio`, `img`, `slider` and `progressbar` are one element. Without `aria-label`, their label is the text inside.
- `banner`, `complementary`, `contentinfo`, `main`, `navigation`, `region`, `search`, `tabpanel`, `tablist`, `list`, `listitem`, `dialog` and `alertdialog` keep their children apart. `aria-label` names the group.
- `none` and `presentation` hide an image. On an element that holds others they do nothing.
- `alert` and `status` only announce changes. `textbox` has no effect where the toolkit has no such role; a page uses a text field instead.
- `slider` tells its value. Assistive technology cannot change it, because there is no event for that.
- Where `role` is an attribute of the dialect, as on `<Button>` and `<Tab>` in SwiftUI, it is not the ARIA role.

**States and values:**
- `aria-checked` counts on `checkbox`, `switch` and `radio`, and is `false` if it is missing. It is the state of the native control. `mixed` is its third state; a toolkit without one says a translated word.
- `aria-disabled="true"` disables the element and everything inside it, exactly as `disabled` does.
- `aria-expanded` is the native state. A toolkit without one adds a translated word to the value, but never replaces the value of a control.
- `aria-valuenow` with a minimum and a maximum is a percentage in the number format of the user, unless `aria-valuetext` is there.
- Every word that a client adds is in the language of the user, which is that of the app, also on a page with another `lang`.

#### 2. Programmatic & Native Focus Synchronization
- Incoming `RenderOp.SetFocus(nodeID?)` (`tag = 7`) MUST move native keyboard/accessibility focus to `nodeID` (or blur if `null`). It counts each time, also for the element that the page has focused last, because the user can have moved on since. After a link to a place on the page (§9.1), it can be an element that cannot have the keyboard, such as a heading. Then the control that has the keyboard loses it, and the cursor of a screen reader goes to the element, or to the first thing in it that it can read.
- Native user focus transitions (Tab, Shift-Tab, D-pad, tap on text input) MUST emit `InputEvent.Focus(nodeID?)` (`tag = 4`). On some platforms, a button or a link can have the focus only while the user has turned that on, such as with "Keyboard navigation" on a Mac, and on others never, such as with SwiftUI on an iPhone. While it cannot, the client moves nothing there and sends nothing. The client MUST follow the setting while a page is open.
- Clients MUST guard synchronous focus hand-off between two inputs so an outgoing blur never overwrites an incoming focus target or causes infinite ping-pong loops.
- **`autofocus`:** As in browsers, the engine leads to the first element with this attribute that can have the focus, in a commit of its own as soon as a new page has heard `load`: `ScrollIntoView(element, anchor = nearest)` and `SetFocus(element)`. A page that is built again after "back" or a reload is new, too, and there, this counts more than the place where the user was. One that has waited is not (§9.1). If a script adds an element with `autofocus` later, that one gets the focus. All this only happens once on each page. It does not happen if something has the focus already, or if the address names a place on the page (§9.1).
- On a TV (`input` is `focus`), the system gives a new page a focus by itself, and the client MUST NOT send it until the user or the page has moved the focus, or the user has used the element, so that nothing has the focus at first, as in a browser, and `autofocus` still counts. The same goes for a list that keeps the focus because its view stays when a page comes in place (§9.1). It also goes for the element that the system chooses after the page has removed the one with the focus. While the system moves no focus, for example because a dialog is still closing, the client keeps what the page wants, carries it out as soon as it can, and does not send what the system has chosen in between. If the user uses the element first, the client sends `focus` right before what the user does there, such as `edit_control` or `activate`. So the page hears `focus` before `input` or `click`, and `blur` later.
- An open menu is a part of its control, as the list of a `<select>` in a browser. On a TV, the focus is in the menu while it is open, and the client MUST NOT send that. If the control does not get the focus back when the menu has closed, the client sends then where the focus is.
- `SetFocus` also moves the cursor of a screen reader to the element. The other way round, the client sends nothing when the user moves that cursor, except the `change` event of a modifier that asks for it, such as `accessibilityFocused` in SwiftUI. In a browser that is no focus either, and a text field would lose the keyboard.

#### 3. Scroll Metrics, 10k-Row Virtualization & Live `GeometrySnapshot` (`crane_geometry_*`)
- Clients MUST keep `crane_geometry_update_scroll` and `crane_geometry_update_viewport` up to date, call `crane_geometry_remove_node` for elements that are gone, and measure elements with `crane_geometry_update_node` when the engine asks (§3.6). All of them use finite logical coordinates (pixels/points on GUI; cell coordinates on TUI).
- Incoming `RenderOp.ScrollTo(nodeID, x, y, animated)` (`9`) and `RenderOp.ScrollIntoView(nodeID, anchor, animated)` (`10`) MUST scroll the target container smoothly (respecting `reducedMotion`) and publish updated `ScrollMetrics` back to `GeometrySnapshot`.
  - The target can be new in the same commit. The client then carries out the command once the view of the target exists.
  - `ScrollTo` for the root element moves exactly one container: the outermost one, or the largest one on the screen if several are side by side.
  - `ScrollIntoView` moves every scroll view around the element, from the outside to the inside, as in a browser.
- **Going Back to a Position:** The client says with `is_from_user` whether the user scrolls a view right now, and names the first row of a list when it comes to rest. When a page is there again, the commit with `reset_document` ends with a `scroll_to` or a `scroll_into_view` for up to 100 scroll views. They say where the user was. A client that still has a view leaves out the command for it. If the content is too short or the row is missing, the engine repeats the command later, until the view is there, the user or the page scrolls, or the user leaves. A reload does the same. The page is built again with new node IDs, so `is_restored` is false, but the user is still on the same page. After a step to another entry of the same page, such as one that `pushState` has made, the engine does the same in a commit of its own, as soon as the page has heard `popstate`. So it does for a page that has waited, if it comes back for another entry than the one at which it was. The client carries out these commands even if it still has the views. With `history.scrollRestoration = "manual"`, a script says that it scrolls by itself. That goes for the entry in front, and for those that a script makes from there. Then the engine only brings back the positions of a page that has waited (§9.1), and not after a reload, after a step within the page, or for a page that it builds again.
- **10,000-Row List/Table Virtualization:** On desktop, mobile, and TUI conformance classes, scrollable collections (`<List>`, `<Table>`, `<LazyVStack>`, `<LazyColumn>`, TUI lists/tables) MUST virtualize row instantiation/rendering so a **10,000-row** collection mounts or paints only visible viewport rows plus a bounded overscan window, maintaining responsive 60/120 fps scrolling and bounded memory.

### 10.5 Native OS & Display Craft Contract

A Fyre client MUST feel genuinely native on its target OS and display hardware rather than like a generic canvas demo. Every GUI Desktop / Mobile conformance class client (and TUI where noted) MUST satisfy all three craft pillars:

#### 1. Desktop Window Chrome, Menus & Clean Quit Lifecycle
Desktop windowed clients (macOS, Linux, Windows — including GPUI, Slint, Iced, GTK 4, Qt 6, WinUI 3, Flutter, Dear ImGui, and SwiftUI macOS) MUST implement:
- **Live Window Titlebar:** Configure proper native window chrome (`TitlebarOptions.title` / OS window title) and update it dynamically whenever navigation commits a route `<title>` (falling back to the application display name).
- **Minimum Window Size (`window_min_size`):** Enforce a sensible minimum window size so sidebars, toolbars, forms, and dialogs never collapse or clip into unusable geometry.
- **Native macOS Menu Bar & Standard Shortcuts:** On macOS, desktop applications MUST install a standard native menu bar containing **`App`**, **`File`**, **`Edit`**, **`View`**, and **`History`** menus wired to standard shortcuts: **`⌘Q`** (Quit), **`⌘W`** (Close Window), **`⌘C`** (Copy), **`⌘X`** (Cut), **`⌘V`** (Paste), **`⌘A`** (Select All), **`⌘R`** (Reload), and **`⌘I`** (Toggle Source Inspector) — with equivalent platform-standard accelerators (`Ctrl+Q`/`Ctrl+W`/`Ctrl+C`/`Ctrl+X`/`Ctrl+V`/`Ctrl+A`/`Ctrl+R`/`Ctrl+I`) on Linux and Windows.
- **Clean Quit-on-Last-Window-Close:** Closing the last desktop window (or triggering Quit) first asks where a page wants it (§9.5). Then it MUST invoke `flushStorage()` and `shutdown()` cleanly, release native handles/threads, and terminate the process with **zero zombie processes** or hung background tasks.

#### 2. HiDPI / Retina Typography & Monospace Source Inspector
- **Crisp Scaled Vector/TTF Fonts:** GUI clients MUST render crisp vector/TTF/OTF system or bundled fonts rasterized at the display's true `DisplayFramebufferScale` / device pixel ratio (`scale_factor`).
- **Explicit Prohibition of Blurry 1x Bitmap Fonts:** Rendering 1x bilinear-upscaled bitmap fonts or unscaled 13px bitmap defaults (such as an unscaled default Dear ImGui raster font atlas) on HiDPI / Retina displays is strictly **FORBIDDEN**.
- **True Monospace Font Family:** Source Inspectors (`VML`, `<dialect>.vss`, `tokens.vss`), code blocks, and diagnostic log views MUST load and render using a genuine monospace font family rather than falling back to proportional body text.

#### 3. Live Resize, Dual-Theme Contrast & Native Wheel Scrolling
- **Live OS Resize Synchronization (Non-Clobbering):** Every desktop/mobile/TUI client MUST attach a live OS window/terminal resize observer wired to BOTH `setViewport(tabID, metrics)` and `setClientProfile(tabID, profile)` (updating `width`, `height`, `scale`, `orientation`, size classes, or `cols`/`rows`). Handling a resize MUST preserve any explicit user-selected Light/Dark theme or preset override and MUST **NEVER** clobber user theme state back to defaults.
- **Live OS Light/Dark Sync & Mandatory Dual-Theme WCAG AA Contrast:**
  - Clients MUST observe live OS Light/Dark appearance changes and call `setClientProfile` when following system appearance.
  - All UI surfaces, cards, inputs, labels, badges, and Source Inspector views MUST maintain **WCAG AA text contrast (`>= 4.5:1` normal text, `>= 3:1` large text and interactive control borders)** in **BOTH Light and Dark themes**.
  - Hardcoding light-only or dark-only hex colors (e.g., `#ffffff` cards or `#111827` text) on themed cards, containers, or body text is strictly **FORBIDDEN**; colors MUST resolve through semantic palette tokens or VSS `--*` custom properties responding to `@media (prefers-color-scheme: light | dark)`.
- **Working Native Mouse-Wheel & Trackpad Scrolling:** Every scrollable container (`<ScrollView>`, `<List>`, `<Table>`, long form views, and Source Inspector panes) MUST respond smoothly to native mouse-wheel and trackpad scroll gestures (plus SGR mouse wheel on TUI) and publish updated scroll offsets to `GeometrySnapshot`.

---

## 11. Diagnostics Taxonomy, DevTools, MCP & Release Hardening

### 11.1 Normative `FYRE-*` Diagnostic Catalog

Every conformant Fyre client MUST emit structured diagnostics (`FyreDiagnosticEvent`: `{ id, timestamp, severity, category, code, nodeSummary?, message, hint? }`) using the **canonical `FYRE-*` codes** below:

| Code | Severity | Category | Trigger Condition | Required Recovery Behavior |
|---|---|---|---|---|
| **`FYRE-TAG-001`** | `warning` | `tag` | Unregistered element tag name encountered in VML tree | Render child elements transparently inside neutral group; do NOT apply parent modifiers to unrelated children |
| **`FYRE-TAG-002`** | `warning` | `tag` | Unregistered tag name matches a registered tag ASCII case-insensitively (e.g., `<vstack>` vs `<VStack>`) | Same transparent child fallback + include canonical `"Did you mean <VStack>?"` hint |
| **`FYRE-TAG-003`** | `warning` | `tag` | Referenced `:slotName` template child missing on host element | Omit missing slot cleanly (`EmptyView()` / no-op) |
| **`FYRE-TAG-004`** | `error` | `tag` | Attempt to register one of the **9 exact lowercase reserved envelope tags** (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template`) as a dialect Custom Element | Reject registration cleanly (`CRANE_MOCK_ERR_INVALID_ARGUMENT`) while leaving existing registry intact; PascalCase `<Link>`/`<Title>` remain valid |
| **`FYRE-MOD-001`** | `warning` | `modifier` | Unknown / unrecognized modifier name in `style="..."` or VSS | Skip ONLY the unknown modifier statement; apply all valid remaining modifiers |
| **`FYRE-MOD-002`** | `warning` | `modifier` | Known modifier called with invalid argument count, type, or value (including invalid `attr(...)` arg) | Skip ONLY the invalid modifier call (after trying fallback overloads); keep valid modifiers |
| **`FYRE-MOD-003`** | `warning` | `modifier` | Context-specific modifier (`Text`/`Image`/`Shape`) placed after a generic `View` modifier within a single statement, or applied to an incompatible element type | Skip ONLY the out-of-context modifier statement without crashing |
| **`FYRE-MOD-004`** | `warning` | `modifier` | Modifier syntax error, disallowed construct (two-way `$`-prefixed binding syntax, `struct`/`func`/trailing `{}`), or DoS budget exceeded (`>32 KiB`, `>128` mods, `>64` depth, `>1024` AST nodes, `>32` issues) | Abort/cap offending parse cleanly; bypass LRU cache for oversized inputs |
| **`FYRE-ATTR-001`** | `warning` | `attribute` | Invalid/non-finite numeric attribute (`NaN`, `±Inf`), invalid boolean, negative extent, inverted range (`min > max`), or an address that §5.3 does not allow | Substitute safe default / clamp range / drop unsafe URL cleanly |
| **`FYRE-VIEW-001`** | `error` | `view` | Custom or built-in view builder threw an exception or panicked | Catch at node boundary and substitute isolated empty/placeholder view; keep siblings intact |
| **`FYRE-VIEW-002`** | `warning` | `view` | Toolkit structural constraint exceeded (e.g., too many elements inside each other (§4.4), `<TableRow>` with 0 columns, invalid inline `<Text>` child, excessive `<Text>` nesting) | Leave out, truncate, flatten or fall back gracefully without crashing |
| **`FYRE-VIEW-003`** | `error` | `view` | A dialog that a script waits for is not on the screen, although the client has opened it (§9.2) | Show it once more, above what the user really sees. Never answer it |
| **`FYRE-EVT-001`** | `warning` | `event` | `CustomEvent` `detail_json` payload failed UTF-8 JSON validation (e.g., non-finite float or malformed JSON) | Drop malformed event cleanly; never emit corrupt JSON across wire |
| **`FYRE-EVT-002`** | `info` / `warning` | `event` | Interactive input event suppressed because node is disabled, stale/unmounted, or on a covered page (§9.1) or a lifecycle template | Drop event cleanly without forwarding to engine host |
| **`FYRE-BRIDGE-001`** | `error` | `bridge` | `RenderCommit` sequence `== 0`, missing commit, an operation that names something the client does not have (§4.2), malformed `FYRE_WIRE_V2` frame (bad magic, invalid UTF-8, trailing bytes, `>500,000` aggregate nodes, invalid tag), duplicate `NodeID`/DAG cycle, or out-of-bounds `style_table` index | Reject corrupt commit/op and automatically call `host.requestResync(tabID)` |
| **`FYRE-ENV-001`** | `warning` | `environment` | View or `ViewReference` rendered outside an active `FyreTabSession` / `FyreRenderContext` environment | No-op detached interaction safely without trapping |
| **`FYRE-NAV-001`** | `warning` | `navigation` | Navigation destination or modal sheet failed to mount within watchdog timeout | Log actionable layout/presenter collision hint; keep session responsive |
| **`FYRE-NAV-002`** | `warning` | `navigation` | Popped navigation destination remained mounted after `pop` / `popToRoot` | Reconcile navigation path and log presenter-hierarchy hint |
| **`FYRE-NAV-003`** | `warning` / `error` | `navigation` | Navigation load failure, rejected unsafe deep link, or corrupt/oversized `FyreRestorableSessionState` (`> 64 KiB`) | Display non-blocking Retry/Dismiss error banner (if `<body>` exists) or lifecycle `error` template; drop unsafe deep link / stale restore state |
| **`FYRE-NAV-004`** | `warning` | `navigation` | A page asked for another website, a new window or a file (§9.6) without a tap, or the first address of the app led to a site that is not one of its own (§9.1) | Open nothing, and refuse the file; if the tab has shown no document yet, show the lifecycle `error` screen |
| **`FYRE-FORM-001`** | `error` | `form` | A control has a wrong value, but the client cannot show it, for example in a closed sheet (§4.5). So the user does not see why the form was not sent | Name the control with its `name`, and say what is wrong. Open nothing |
| **`FYRE-CALL-001`** | `warning` | `capability` | A call was refused because its page is not one of the app's own sites, or because it needs a tap (§7.4, §8.2). Also a modifier that opens a dialog for files in an app without `fyre.filePicker` (§8.2) | Answer the call with `NotAllowedError`. The modifier does nothing |
| **`FYRE-REG-001`** | `error` | `general` | A view, a modifier or a native function was registered after `FyreEngine.start()` (§3.5) | Change nothing. Name it, and say that it has to be registered before `start()` |
| **`FYRE-LIFECYCLE-001`** | `warning` | `general` | Tier-2 per-origin `<head>` disk cache corrupted, oversized (`> 128 KiB`), schema mismatch, or I/O read/write failure | Discard corrupt cache entry and fall back seamlessly to Tier 3 (`bundled`) / Tier 4 (`builtIn`) |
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
3. **Private Data in Logs:** In every build, a client MUST NOT write text from a page, script, server or user to the platform log in readable form. Of an address it MAY log only the scheme and host. Diagnostics MUST shorten long attribute values.
4. **Observer Hub:** Expose `addObserver(...)` / `removeObserver(token)` so host apps, DevTools, and conformance tests can assert exact diagnostic counts (including zero-diagnostic sweeps).

### 11.3 DevTools, MCP Server & Debug-Only Inspection Overlays

#### Wire Contract (`crane-mock` & Real Crane Alignment)

```c
/* crane_mock.h */
#define CRANE_QUERY_DEVTOOLS_INFO 15u

crane_mock_status crane_mock_host_start_devtools(
    crane_mock_host_t *host,
    crane_bytes_t options_wire,      /* FYRE_WIRE_V2 DevToolsOptions */
    crane_owned_bytes_t *out_info_wire /* FYRE_WIRE_V2 DevToolsInfo */
);
void crane_mock_host_stop_devtools(crane_mock_host_t *host);
```

- **JNI Binding:** `nativeHostStartDevtools` / `nativeHostStopDevtools`.
- **`FYRE_WIRE_V2` Layouts:**
  - `DevToolsOptions`: `bool enabled` · `str host` (`"127.0.0.1"`, `"::1"` or `"localhost"`, and empty stands for the first one) · `u16 port` (default `9222`, `0` = ephemeral) · `bool enable_mcp` · `u16 mcp_port` (`0` = ephemeral).
  - `DevToolsInfo`: `bool active` · `str inspector_url` · `str frontend_url` · `str mcp_url` · `str bearer_token` (for `mcp_url`, and empty without MCP) · `u16 port`.
- **Mandatory DevTools / MCP Security Hardening Rules:**
  1. **Stripped from Release Builds:** DevTools HTTP servers, MCP JSON-RPC servers, `FyreDiagnosticsOverlay`, and `FyreNodeHighlightOverlay` MUST be compiled strictly under debug guards (`#if DEBUG`, `BuildConfig.DEBUG`, `!defined(NDEBUG)`, `cfg(debug_assertions)`, or explicit debug build tag) and **completely stripped from Release binaries**. `NDEBUG` alone means the opposite: C and C++ projects define it in release builds. In a debug build, the servers MUST be off until the developer starts them.
  2. **Loopback Binding ONLY:** In debug builds, DevTools and MCP listeners MUST bind strictly to loopback (`127.0.0.1` or `[::1]`); binding to `0.0.0.0`, `::`, or non-loopback interfaces MUST be rejected. For such a `host`, the engine returns `CRANE_MOCK_ERR_INVALID_ARGUMENT`, and the client reports `FYRE-DEVTOOLS-001`.
  3. **DevTools: No Token, as in Chrome.** The DevTools of Chrome (`chrome://inspect`) cannot send a token, so the server for them MUST NOT ask for one. It checks two headers instead:
     - A request MUST be refused if its `Host` is a name other than `localhost` or one below it, such as `app.localhost`. The answer is `500`, as in Chrome. An IP address is fine, and neither the port nor the case of the letters counts. A website can let its own name lead to this computer (DNS rebinding). For the browser, that is a request to the same website, so it has no `Origin`. Only `Host` gives it away.
     - A WebSocket with an `Origin` MUST be refused (`403`), whatever the `Origin` is. A browser sends it for every website, and `chrome://inspect` never does. An address with `devtools://` in the address bar of Chrome sends it, too. Chrome refuses that with its own server as well, so the developer has to use `chrome://inspect`.
  4. **MCP: A Token for Every Request.** The server for MCP MUST check `Host` in the same way, and refuse every request with an `Origin` (both `403`). After that, it MUST ask for `Authorization: Bearer <token>` (`401` if it is missing or wrong), also for `fyre.invokeCapability` and `fyre.invokeFunction`. Each start makes a new token: 32 random bytes from the operating system, in hex. The server compares it in constant time, and never takes it from the address. It is `bearer_token` in `DevToolsInfo`, and the client MUST show it to the developer together with `mcp_url`, but not in a log that other programs can read.
  5. **Nothing for Websites:** No answer of these servers has `Access-Control-Allow-Origin`. So a website cannot read it, also where the server has answered.

  `security/debug_server.json` in `fyre-tck` has requests to both servers with the answers, and the hosts at which they may listen.
- **MCP Integration (Aligned with `crane_browser_start_mcp` in `include/crane.h`):**
  When `enable_mcp = true`, the authenticated loopback Streamable HTTP / JSON-RPC MCP endpoint exposes Fyre inspection tools:
  - `fyre.getManifest` — Inspect active `DialectManifest`
  - `fyre.getTree` — Inspect active tab VML node tree
  - `fyre.getGeometry` — Inspect live `GeometrySnapshot` frames & scroll metrics
  - `fyre.getDiagnostics` — Inspect recent `FYRE-*` diagnostic events
  - `fyre.highlightNode` — Toggle visual highlight box on a `NodeID`
  - `fyre.invokeCapability` — Invoke a registered capability for testing/automation, as if a page of the app had called it after a tap
  - `fyre.invokeFunction` — Invoke a registered `NativeFunction` in the same way
- **Debug-Only Visual Overlays:**
  Clients SHOULD ship **`FyreDiagnosticsOverlay`** (compact pill + expandable log drawer) and **`FyreNodeHighlightOverlay`** (bounding box + tag/size badge driven by `GeometrySnapshot` / `fyre.highlightNode`) compiled strictly under debug flags.

### 11.4 Mandatory Release Hardening Gates

Before releasing or merging a Fyre client, **ALL FOUR** hardening gates MUST pass:

1. **Zero Compiler Warnings:** Build in strict mode (`SWIFT_TREAT_WARNINGS_AS_ERRORS` / strict Swift 6 concurrency; Kotlin `allWarningsAsErrors = true`; C++ `-Wall -Wextra -Werror`; Rust `RUSTFLAGS="-D warnings"`; Go `go vet ./...`).
2. **Zero Linter / Static Analysis Warnings:** Platform linters (`swiftlint` / Android Lint / `clang-tidy` / `cargo clippy --all-targets -- -D warnings` / `golangci-lint` or `staticcheck`) clean.
3. **Zero DEBUG / DevTools Symbol Leaks in Release Binaries (+ Debug Hardening Verification):**
   - DevTools server listeners, MCP HTTP endpoints, `FyreDiagnosticsOverlay`, and `FyreNodeHighlightOverlay` MUST be completely stripped from Release builds.
   - Verify via `nm` / `strings` (Apple/C++/Rust/Go) or R8/ProGuard verification rules (Android) that debug-only DevTools overlays and localhost listener code are absent in Release binaries, and verify that the servers of a debug build only listen where `security/debug_server.json` of `fyre-tck` allows it, and answer its requests as it says (§11.3).
4. **Zero Privacy Framework / Permission Leaks:** Pass the Build-Time Privacy Isolation Audit Gate (§8.4) via `otool -L`, `aapt2 dump permissions`, or CMake/ldd verification.

---

## 12. Conformance Test Suite, Showcase Standard & Evolution Governance

### 12.1 Mandatory Conformance Test Categories

Every conformant Fyre client MUST ship an automated test suite covering all **11 mandatory categories** (validated against the shared **`fyre-tck`** golden wire vectors & conformance fixtures).

> [!IMPORTANT]
> **Prohibition of Hollow Conformance Tests:** Tests that only assert `node_count > 0`, `pixels > 1000` (or non-blank pixel counts), hidden/internal controller fields, or a single `reconcile()` pass are strictly **FORBIDDEN** as conformance evidence. Every client MUST prove real multi-frame interactive widget mutation, preserved native widget identity, non-zero rendered geometry bounds, and dual-theme visual fidelity (Category 11).

1. **`FYRE_WIRE_V2` & Bridge Parity (`fyre-tck` Golden Vectors):** Round-trip tests for magic bytes `02 52 59 46` (`0x46595202`), all 14 `RenderOp`s (including `SetControlState.acknowledged_edit_revision`), all 10 `ControlState`s (including UTF-16 code-unit `selection_start`/`selection_end`), all **7 `InputEvent`s (`0..6`; asserting `tag = 7` is rejected!)** with `edit_revision`, `Key` bitmask (`1|2|4|8|16`), and `IME` `phase = 3 (cancel)`, all 21 Host Events (including `CRANE_EVENT_FONT_FACE` `node_id` + raw `opt_bytes`), a commit with an `animation` and with lifecycle templates in `reset_document`, every record of §4.2, physical `CSSEnv` (`top`/`right`/`bottom`/`left`/`keyboard_height`), `UInt64.max` node IDs, IEEE-754 floats, strict UTF-8 rejection on `str` fields, pre-allocation remaining-byte bounds checks, commit-wide `<= 500,000` node budget, exact-consumption trailing-byte rejection, `GeometrySnapshot` hit-testing, and RFC 9110 `Accept` parse/format (confirming `color-scheme` always resolves to concrete `light` or `dark` and canonical 19 `target` tokens).
2. **`DialectManifest` Boot Registration, Case Sensitivity & 1:1 Manifest Truth:** Round-trip `registerDialectManifest` + `CRANE_QUERY_DIALECT_MANIFEST (14)` + `crane_wire_to_json (6)`; verify pre-start custom views, modifiers, and native functions are frozen at `engine.start()` while runtime capability availability/permissions remain dynamically observable; verify rejection of all **9 exact lowercase reserved envelope tags** (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template`) via case-sensitive `std.mem.eql` with `CRANE_MOCK_ERR_INVALID_ARGUMENT` + `FYRE-TAG-004`; acceptance of PascalCase `<Link>`, `<Title>`, `<Template>`; exact case lookup vs. O(1) case-insensitive suggestion (`FYRE-TAG-002`); manifest-driven control state and `form_role`; and **1:1 truth parity** confirming every advertised element, modifier, and capability genuinely renders/executes on the native toolkit (zero stubs, zero parser↔renderer key drift, zero ghost modifiers — §3.4 & §6.4).
3. **Calls From a Page (Canonical JSON Schemas):** End-to-end tests exercising `crane_mock_host_emit_call` and `crane_mock_host_respond_call` through the host C ABI / JNI, verifying that a site that is not one of the app's own and a missing tap are refused, exact canonical dot-separated capability IDs (`fyre.clipboard`, `fyre.filePicker`, `fyre.files`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications`), exact §8.2 JSON schemas, rejection of forbidden `fyre.filePicker` `"list"` methods, rejection of `file://` URLs in `fyre.share`, zero hardcoded fake geolocation/motion readings, live OS/terminal I/O wiring, non-blocking execution off the UI thread, and unregistered capability/function error handling.
4. **2,000-Depth Iterative Stack Safety, DAG Rejection & Repair:** Verify that a missing commit, a commit that cannot be decoded and one that names an unknown node each leave the tree as it was and lead to exactly one `requestResync`, and that the copy is accepted with any newer number (§4.4). Construct, wire-encode, wire-decode, apply (`ResetDocument`), copy, and teardown a **2,000-deep** chain without stack overflow; verify intra-subtree duplicate IDs and shared-reference binary DAGs are rejected cleanly (`FYRE-BRIDGE-001`) in O(N).
5. **Adversarial VML, URL, Image & Modifier Fuzz Matrix:** Fuzz every registered modifier and `SafeAttributes` parser with `> 32 KiB` inputs, `> 128` chained modifiers, `> 64` nested parens, `> 1,024` AST nodes, `NaN`/`±Infinity`, inverted ranges, unbalanced quotes, forbidden two-way `$`-prefixed binding syntax, disallowed host-language tokens (`struct`, `func`, trailing `{}`), addresses that §5.3 does not allow, such as `file:///etc/hosts`, `javascript:alert(1)`, `intent:`, `data:text/html`, and hosts that hide behind `\`, a tab or a line break (also for a click on a `<Link>`), and `> 4,096 × 4,096` pre-decode image decompression bombs — asserting **zero crashes**, zero unbounded allocation, and expected `FYRE-MOD-*` / `FYRE-ATTR-001` diagnostics.
6. **VSS Conformance:** External `text/<dialect>+vss` + `@import` `text/vss` + inline `<style>`, `@layer` precedence, `@media` live reactivity via `setClientProfile` (including `dynamic-type`, `theme`, `compositor`, `cols`, `rows`, and canonical `target` tokens), truthful `@supports` with real `crane_supports_probe_fn` signature probing (returning `false` for unimplemented/ghost modifiers), `&` nesting, `--*` inheritance & `var()` fallback, strictly one-way `attr()` (all 9 types), `reset;`, VSS §11 context partitioning (`FYRE-MOD-003`), and interned `style_table` diffs.
7. **4-Tier `<head>` Lifecycle & Canonical-Origin Isolation:** Verify Tier 1 → Tier 2 → Tier 3 → Tier 4 priority, **strict canonical-origin (`scheme://host[:port]`) partitioning for BOTH Tier 1 AND Tier 2** (verifying navigating `https://a.example` → `https://b.example` never bleeds prior-origin templates), **real VML/VSS rendering of Tiers 1–3 lifecycle templates** (never discarded for hardcoded fallback cards), SHA-256 async off-UI-thread disk persistence (`schemaVersion = 1`, `<= 128 KiB`, `<= 32` origins LRU), non-destructive merge when a page omits lifecycle templates, corrupt cache recovery (`FYRE-LIFECYCLE-001`), `overlay` vs `replace` preserving `FyreNodeStore`, `<Button action="retry|reload|back">`, `<Text context="...">`, and PWA offline-connected non-interference.
8. **Navigation, Modals, Dialogs & Deep Links:** Stack push/replace/pop/popToRoot, `goHistory` clamping (`±1024`), pages that another back stack still shows (`returnToEntry` and `forgetEntry`), a link for a push and one in place, a router that opens the next page after a stopped `click`, a native page that stands for several entries, such as one with a link to `#prices`, and the way back within it and out of it, distinct `sheet` vs `fullScreenCover`, a sheet that opens from a sheet, a covered page that keeps its scroll position, its cursor and its views, and sends nothing (`FYRE-EVT-002`), a failed "back" that brings the page before it again, every row of the table in §9.5, with a yes, a no and a page that does not answer, a swipe, a sheet and a window that stay until the engine has answered, FIFO `pendingDialogs` matched by `requestID`, own sites versus other websites for every row of the table in §9.1, a page with an error status, which is shown, and every other row of the table in §9.6, a file without a tap, with a dangerous name, or that is cancelled, breaks off or does not fit on the disk, deep-link path-traversal/scheme rejection, and 64 KiB `FyreRestorableSessionState` round-trip: all native pages, what was typed, a sheet, stacks in tabs, damaged bytes, and more than fits.
9. **Zero-Diagnostic Showcase Sweep & 10k-Row Virtualization:** Programmatically boot the full showcase controller, navigate through every showcase route and live stylesheet theme, render real frames across every route, assert **0 unexpected `FYRE-*` warnings or errors** and non-empty rendered native trees with valid `GeometrySnapshot` frames, and verify 10,000-row virtualized `<List>`/`<Table>` rendering on desktop/mobile/TUI instantiates only visible rows + overscan.
10. **Concurrency, FFI Safety, DevTools Hardening, Race & Resource Hygiene:** Run under the host ecosystem's race/memory verification tools (`go test -race ./...`, Swift 6 strict concurrency + leak assertions, AddressSanitizer / LeakSanitizer on C++/Rust/Zig, JVM/Android coroutine leak checks), verifying zero-unwind FFI/cgo/JNI callback trampolines (`catch_unwind` / `recover()`), read/write handle lifetime locks against concurrent `destroy()` UAF, GC-cycle callback teardown on `Close()`, off-UI-thread I/O (zero `runBlocking` on Main), deterministic GPU texture / `CssProvider` / `ImFontAtlas` / `URLSession` cleanup, and DevTools/MCP loopback-only bind + 256-bit Bearer token + cross-origin `403` enforcement.
11. **Real Multi-Frame Interactive UI Verification (MANDATORY — Anti-Hollow-Test Gate):** Drive the real native UI tree / frame loop across multiple interactive frames (NEVER asserting only `node_count > 0`, `pixels > 1000`, hidden controller fields, or a single `reconcile()` pass):
    - **Real UI Activation & Rendered Widget Mutation:** Simulate real UI activation/clicks on native controls (such as buttons, toggles, and counters) and assert the **rendered native widget text/state** mutated — NOT hidden controller or store internals alone.
    - **Multi-Character Typing, `edit_revision` Cursor/IME & Native Widget Identity Preservation:** Simulate multi-character typing into text controls — including **Backspace**, **Enter**, mid-string UTF-16 cursor positioning, active IME composition (`start`/`update`/`end`/`cancel`), and host `RenderOp.SetControlState` echoes (`acknowledged_edit_revision` matching vs stale vs `0` authoritative override) — and assert:
      1. Exact rendered native widget text,
      2. Preserved UTF-16 cursor/selection position and intact IME composition on acknowledged/stale echoes (zero `EditControl` emitted on pure cursor movement), AND immediate authoritative rollback when `acknowledged_edit_revision == 0`,
      3. **Exact preserved native widget identity** (same native widget/object instance/handle) across incremental commits — proving **zero full-tree teardown** on keystrokes, focus changes, hover events, or Source Inspector tab switches, and zero `navigate()` / `ResetDocument` triggered by form edits, and
      4. Exact single-key consumption (zero `N×` ancestor bubbling duplication).
    - **Scroll, Tabs, Unidirectional Modal Reopen, Lifecycle & Live Resize Geometry:**
      - Exercise native mouse-wheel / trackpad scrolling on scrollable containers (including virtualized lists) and assert scroll offset progression and updated `GeometrySnapshot` scroll metrics.
      - Exercise tab switching (including Source Inspector tabs without rebuilding the document tree).
      - Exercise strictly unidirectional modal/sheet/dialog **open (`RenderCommit`) → `Escape`/dismiss (upward `dismiss` DOM event, zero client DOM writeback) → engine commit → reopen** cycles, proving durable unidirectional property sync never bricks controls or popups after first dismissal (§4.4).
      - Exercise lifecycle overlay rendering (`launch`, `connecting`, `disconnected`, `error`) and interactive recovery (`retry`/`reload`/`back`).
      - Exercise **live OS window resize** wired to `setViewport()` + `setClientProfile()` (preserving user-selected Light/Dark theme) and assert `GeometrySnapshot` updates with **non-zero finite width/height bounds** (`width > 0 && height > 0`) for mounted interactive controls.
    - **Forms:** Fill in a `<WebForm>` with every kind of control, send it with the submit button and with the Return key, and compare what the server gets with the fixtures of `fyre-tck`. Assert the message at a wrong control, `FYRE-FORM-001` for one in a closed sheet, `reset`, `method="dialog"`, and the question before a `post` is sent again (§4.5).
    - **Dual-Theme Visual Inspection:** Capture and visually inspect real rendered screenshots/frames in **BOTH Light and Dark themes**, verifying zero layout clipping, WCAG AA text contrast (`>= 4.5:1`), crisp HiDPI/Retina vector typography (zero 1x blurry bitmap fonts), and true monospace Source Inspector rendering (§10.5).

### 12.2 Showcase Application Standard, Tooling, Starter App & Branding

Every conformant Fyre client ships a **first-class interactive showcase application** driven end-to-end by `crane-mock` (NEVER hardcoded native mock views bypassing VML/VSS), paired with developer scripts and a minimal starter app.

Instead of a kitchen-sink catalog of isolated widget demos, the showcase MUST be designed and built as a **realistic, cohesive application** that demonstrates how a real product is authored in VML and VSS on the target platform. `fyre-swiftui` leads with the reference showcase application (**Slate**); other clients currently on the legacy 16-route layout follow later (§1.4, §12.3).

#### Showcase Application Design Requirements

Every conformant showcase application MUST satisfy all six design principles:

1. **Realistic Workflows Only (No Isolated Widget Galleries):** Every demonstrated feature MUST stand inside a genuine user situation where a real application needs it. Synthetic counters, isolated control catalogs, and intentional fault-injection playgrounds (unknown tags, malformed modifiers, throwing views) belong in the automated conformance suite (§12.1) rather than in the showcase application; every showcase route MUST render with **zero unexpected `FYRE-*` warnings or errors**.
2. **Everything on Screen Is VML and VSS:** Application navigation chrome (`<TabView>`, `<NavigationSplitView>`, `<NavigationStack>`, or dialect equivalents), content surfaces, forms, modals, alerts, and offline/error lifecycle screens MUST all be authored in `text/<dialect>+vml`, `text/<dialect>+vss`, and shared `text/vss` token sheets so an author can inspect any screen in the 3-tab Source Inspector and read how it is built.
3. **Live Stylesheet Switching on the Exact Same VML Document:** The showcase MUST provide a live theme switcher that swaps ONLY the active `text/<dialect>+vss` stylesheet (sharing semantic classes and `text/vss` tokens) against the **exact same VML page**, demonstrating both ends of Fyre styling side by side:
   - **Stock system styling:** Native views drawn with the platform's own appearance so the app looks and feels completely at home on its OS.
   - **Dramatic custom VSS styling:** The same stock native views transformed through external `text/<dialect>+vss` + `@import` `text/vss` token sheets, remote `@font-face` / `<FontFace>` typography, `@layer` cascade rules, `--*` custom properties with `var()`, one-way `attr()`, `@media` adaptation, truthful `@supports` feature queries with fallbacks, interactive states (`:hover`, focus), and `reset;` utilities.
4. **Platform-Tailored via RFC 9110 `Accept`:** Route handlers MUST inspect the live RFC 9110 `Accept: text/<dialect>+vml; ...` client profile (§2.2) and serve idiomatic layouts, navigation structures, and input interactions for every OS and form factor the client supports (skipping absent hardware/OS primitives cleanly under §1.3).
5. **End-to-End Runtime Coverage in Real Contexts:** Across its routes, the showcase application MUST exercise:
   - Atomic incremental `RenderOp` diff updates without full-document replacement,
   - Forms via `<WebForm>` using the dialect's native form-control parameter names (for example, in SwiftUI: `<TextField text>`, `<SecureField text>`, `<TextEditor text>`, `<Toggle isOn>`, `<Slider value>`, `<Stepper value>`, `<Picker selection>`, `<DatePicker selection>`, `<MultiDatePicker selection>`, `<ColorPicker selection>`, submitted and reset via `<Button type="submit">` and `<Button type="reset">`), strictly unidirectional `EditControl` (`edit_revision` / `acknowledged_edit_revision`; NEVER `navigate()` / `ResetDocument`, NEVER two-way client-side binding), inline validation errors, and server-delivered file downloads (§4.5, §9.6),
   - Navigation stacks (`push`, `pop`, `popToRoot`), distinct sheets/inspectors and confirmation dialogs using strictly unidirectional presentation (`attr(...)` downward + upward `dismiss` event), and unsaved-changes leave protection (§9.1, §9.2, §9.5),
   - Virtualized 10,000-row `<List>`/`<Table>` collections with live search/filtering, working mouse-wheel/trackpad scrolling, and measured commit-to-frame diff latency (on desktop, mobile, and TUI conformance classes),
   - Async media (`<AsyncImage>` with `phase.empty`/`phase.success`/`phase.failure` slots and pre-decode `4096×4096` bounds; or terminal fallback on TUI), vector shapes/transforms, declarative animations honoring `reducedMotion`, and live OS/terminal capability I/O (such as `fyre.clipboard`),
   - Genuine `<head>` VML lifecycle templates (`launch`, `connecting`, `disconnected`, `error` across `overlay` and `replace`), canonical-origin Tier 1/2 cache isolation, offline-cached vs. uncached routes, and `<Button action="retry|reload|back">` recovery (§9.3, §9.4),
   - Full standard WAI-ARIA metadata (14 attributes, §10.4) and WCAG AA contrast (`>= 4.5:1` body, `>= 3:1` large text and control borders) in both Light and Dark modes across every stylesheet theme.
6. **Privacy-Isolated Showcase Binary:** The showcase app MUST NOT link opt-in Layer-3 privacy frameworks (§8.4, §11.4), ensuring release audits verify clean framework isolation on real device builds.

#### Reference Showcase Application: Slate (`fyre-swiftui`)

**Slate** — an independent film production and screening studio application for Northlight Pictures — is the reference implementation of this standard in `fyre-swiftui`. Served from a single RFC 9110 `Accept`-negotiated VML/VSS host across all **6 Apple OSes** (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`), it tailors its root VML shell per platform (`<NavigationSplitView>` on macOS, `<TabView>` on iOS, iPadOS, tvOS, and visionOS, and a compact `<NavigationStack>` on watchOS).

Every Slate screen switches live among **three `text/swiftui+vss` stylesheets** importing a shared `/styles/tokens.vss` (`text/vss`) sheet without changing the underlying VML markup:
- **`System`** (`/styles/system.vss`): Stock SwiftUI chrome and system typography so Slate feels completely native on each Apple OS.
- **`Editorial`** (`/styles/editorial.vss`): Warm print monograph presentation driven by remote `@font-face` (`SlateEditorial`, weights 400 and 700), archival rag-paper and charcoal-linen surface tokens, and restrained layout hierarchy.
- **`Cinema`** (`/styles/cinema.vss`): Darkroom projection-booth styling driven by remote `@font-face` (`SlateCinema`, weights 600 and 700), `@supports (glassEffect())` with `@supports not (glassEffect())` fallbacks, one-way `attr()` surface sizing, interactive `:hover` scaling, and `@layer utilities` `reset;`.

| Route Path | Workspace | Realistic Features & Client Capabilities Demonstrated |
|---|---|---|
| `/` | **Adaptive Studio Shell** | RFC 9110 `Accept` negotiation assembling the platform-idiomatic root shell (`<NavigationSplitView>` on macOS, `<TabView>` on iOS/iPadOS/tvOS/visionOS, `<NavigationStack>` on watchOS) and live `System` / `Editorial` / `Cinema` theme switching in VML + VSS |
| `/screening` & `/films/<slug>` | **Screening Room & Film Detail** | Featured film hero, `<AsyncImage>` posters (`phase.empty`/`phase.success`/`phase.failure` slots, pre-decode bounds), daily clip video playback (`<VideoPlayer>`), remote `@font-face` typography, watchlist toggles via atomic `RenderOp` diffs, push/pop `<NavigationStack>` detail pages with `navigationTransition(.zoom)`, screening booking confirmation dialogs, and `:hover` poster scaling |
| `/production` | **Production Desk** | Multi-column shooting schedule `<Table>` with row selection, macOS `<HSplitView>`/`<VSplitView>` workspace, collapsible shot `.inspector`, reorderable storyboard `<List>` (`onMove`/`onDelete`/`draggable`), and script-side `<PasteButton>` wired to live `fyre.clipboard` |
| `/archive` | **Shot Archive** | 10,000-row virtualized `<List>` of production takes with live `searchable` filtering, category scopes (`All`, `Selects`, `VFX`, `Sound`), smooth mouse-wheel/trackpad scrolling, and live dailies sync reporting real incremental diff commit-to-frame latency |
| `/composer` & `/composer/notes` | **Scene Composer & Script Notes** | `<WebForm action="/composer" method="post">` with `<TextField text>`, `<SecureField text>`, `<TextEditor text>`, `<Toggle isOn>`, `<Slider value>`, `<Stepper value>`, `<Picker selection>`, `<DatePicker selection>`, `<MultiDatePicker selection>`, `<ColorPicker selection>`, `<PhotosPicker>`, `<Button type="submit">`, and `<Button type="reset">`; strictly unidirectional `EditControl` (`edit_revision` / `acknowledged_edit_revision`), inline validation errors, server-delivered Call Sheet PDF download (`/files/call-sheet-day12.pdf`, §9.6), and multi-line script notes with `findNavigator`, `renameAction`, and unsaved-changes leave confirmation (§9.5) |
| `/on-set` *(plus `/on-set/call-sheet` & `/on-set/dailies-sync`)* | **On Set & Offline Lifecycle** | Live slate/take cue clapper (shapes, tabular timecode, `reducedMotion`-aware animations), live negotiated RFC 9110 `Accept` profile inspector, compact watchOS Digital Crown focus-pull & haptic companion, and location-shoot offline / `503` simulation exercising genuine `<head>` VML lifecycle templates (`launch`, `connecting`, `disconnected`, `error` across `overlay` and `replace`), canonical-origin Tier 1/2 cache isolation, cached offline call sheet vs. uncached route, and `<Button action="retry\|reload\|back">` recovery |
| `/stage` *(visionOS: `/vision/volume`, `/vision/immersive`)* | **Stage Blocking & Spatial Scenes** | Interactive camera, lighting, and blocking stage (`<RealityView>` entities, spatial glass `ornament`, lighting mood presets, angle controls) extending into volumetric 3D (`spatial=volume`) and `ImmersiveSpace` (`spatial=immersive`) on Apple Vision Pro |

Clients for other toolkits and conformance classes MAY adopt Slate (adapting routes and controls idiomatically under §1.3 — for example, terminal-native layouts on TUI or 2D stage blocking without spatial volumes on desktop/mobile) or ship an equivalent domain-coherent realistic application satisfying all six requirements above.

#### Required Shell Chrome, Native Craft, Tooling, Starter App & Branding
1. **3-Tab Syntax-Highlighted Source Inspector + Real Clipboard Copy:** Toggleable pane/drawer displaying the active route's live **VML**, active **`<dialect>.vss`** stylesheet (updating live when switching themes), and **`tokens.vss`** in a **true monospace font family** with syntax highlighting, working mouse-wheel/trackpad scrolling, tab switching that **never tears down the document widget tree**, and a one-click Copy button wired to **live `fyre.clipboard` OS/terminal I/O** (§8.1).
2. **Native Desktop Chrome, HiDPI Fonts & Dual-Theme Craft (§10.5):**
   - Desktop showcase apps MUST set a live window titlebar (`TitlebarOptions.title` / OS window title updated on route navigation), enforce `window_min_size`, install the native macOS menu bar (`App`/`File`/`Edit`/`View`/`History` with `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`), and quit cleanly on last window close (`flushStorage()` + `shutdown()`, zero zombie processes).
   - GUI showcase apps MUST use crisp HiDPI/Retina vector/TTF typography scaled for `DisplayFramebufferScale` / device pixel ratio (zero 1x blurry bitmap fonts), maintain WCAG AA contrast in **BOTH Light and Dark themes** (zero hardcoded light/dark hex colors on themed cards or text), sync live OS window resize without clobbering user-selected Light/Dark theme, and support mouse-wheel/trackpad scrolling on every scrollable container.
3. **Direct Route Deep-Link CLI (`--route /path`):** Showcase binaries MUST accept `--route /path` (and `--route=/path`) for instant launch and automated visual inspection of any screen (including dual-theme Light/Dark captures).
4. **Standard Scripts (`scripts/`):**
   - `scripts/sync-crane-mock.sh` — Installs the release of `crane-mock` that a lock file in the client names (version, commit and checksums), AND **verifies every artifact against those checksums** before installing. `--check` compares the installed files with the lock file, `--update <version>` moves to another release, and `--local [dir]` installs a build of your own.
   - `scripts/run-showcase.sh` — One-command build, test, and device/route launcher.
   - `scripts/benchmark.sh` — Reproducible headless Release benchmark reporting modifier cold-parse (µs), LRU hit (µs), commit apply (µs), and 2,000-depth wire round-trip timings.
5. **Minimal Starter App (`Example/FyreStarter`, `examples/fyre_starter.rs`, or `examples/fyre-starter`):** A clean, self-contained ~50–150 line starter app demonstrating `FyreEngine` boot, custom view/modifier registration, and mounting a live `FyreView` without pulling in showcase bloat or opt-in privacy modules.
6. **Brand Identity (`fyre-project/fyre-brand`):**
   - `README.md` MUST display the adaptive dark/light `<picture>` Fyre lockup header.
   - Native app icons, window icons, and TV banners MUST derive from the canonical **Faceted Glass Planes** mark in `fyre-project/fyre-brand`.

### 12.3 How This Spec Changes

1. **Nothing has been released yet.** So everything in this spec can change, and nothing has to stay compatible. The version at the top goes up with large changes, so that people know which text they have read.
2. **The engine:** `crane-mock` stands in for the real Crane, to find out what that one has to offer to a client. It changes together with `fyre-swiftui` and has no versions. A client names the commit that it uses.
3. **A new feature** begins as a Discussion or an issue. `crane-mock` and `fyre-swiftui` get it first, with tests. Then the rule goes into this spec, together with a fixture in `fyre-tck`. The other clients follow later.
4. **A platform without the feature:** the client says so in its documentation, and in §8.3 for a capability. It never pretends to support it.

---

**End of Specification**
