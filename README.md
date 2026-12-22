<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-light.svg" />
    <img alt="fyre" src="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" height="64" />
  </picture>
</p>

# Fyre Client Specification & Generator Skill (`client-spec`)

Definitive, RFC 2119 normative engineering specification (**[`SPEC.md`](./SPEC.md)** — **v1.2.0**) and installable AI Agent Skill (**[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)**) for creating brand-new, spec-conformant **Fyre** native UI clients on any UI framework and device family.

## Companion Ecosystem

- **[Fyre Client Specification v1.2.0 (`SPEC.md`)](./SPEC.md)** — Normative strictly unidirectional architecture (zero two-way client-side binding), boot-time frozen `DialectManifest` & Custom Element protocol (9 exact lowercase reserved envelope tags), `FYRE_WIRE_V1` (`0x46595201` / bytes `01 52 59 46`) & `crane-mock` `v0.3.0` bridge, zero-unwind FFI/resource safety, in-place incremental reconciliation & `edit_revision` editing preservation, extensibility APIs, canonical JSON schemas for all 7 capabilities & privacy-isolated Layer-3 modules, canonical-origin 4-tier lifecycle/PWA templates, pre-decode `4096×4096` image bounds & 10k-row virtualization, native OS/HiDPI display craft (§10.5), 23-code `FYRE-*` diagnostics, hardened loopback/Bearer/Origin DevTools/MCP, release hardening gates, 11-category multi-frame interactive conformance suite (`fyre-tck`), and 16-route showcase standard.
- **[VML 2.1.0 Specification](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)** (`text/<dialect>+vml`)
- **[VSS 1.1.0 Specification](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md)** (`text/<dialect>+vss` & `text/vss`)
- **[Shared Zig Mock Crane Engine (`crane-mock` `v0.3.0`)](https://github.com/fyre-project/crane-mock)** (`libcrane_mock` — C ABI / JNI exports + `FYRE_WIRE_V1` + `SHA256SUMS`)
- **[Shared Bridges & TCK](https://github.com/fyre-project)** — `fyre-bridge-rs` (shared Rust FFI/wire crate), `fyre-bridge-cpp` (shared C++20 FFI/wire library), and `fyre-tck` (cross-client golden wire vectors & conformance fixtures)
- **[Crane Web Engine](https://github.com/crana-casa/crane)** (`include/crane.h` & Platform Protocol §6.9)
- **[Fyre Brand Identity](https://github.com/fyre-project/fyre-brand)** (Faceted Glass Planes icons, banners, and adaptive headers)

## Install the Agent Skill

```bash
npx skills add fyre-project/client-spec
```

Or copy [`skills/create-fyre-client/`](./skills/create-fyre-client/) into `~/.agents/skills/create-fyre-client/` (or `~/.gemini/config/skills/create-fyre-client/` for Antigravity; compatible with Claude Code, Codex, Cursor, and OpenCode).

Once installed, ask your agent to create a new Fyre client (e.g., *"Create a Fyre client for WinUI 3"*, *"Build a GTK 4 Fyre client"*, *"Scaffold a Slint Fyre client"*). The skill interviews you about target devices, form factors, UI framework idioms, opt-in capabilities, and input modalities, then builds a complete client conforming to **[`SPEC.md`](./SPEC.md)** §1–§12.

## The Clients

[`fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) is the lead client: new features work there first. [`clients.json`](./clients.json) says which version of the spec and of `crane-mock` each client follows.

| Client | Language | Dialect | Conformance Classes & Targets | Bridge Binding (`crane-mock` `v0.3.0`) | Opt-In Privacy Modules |
| --- | --- | --- | --- | --- | --- |
| [`fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) | Swift 6 | `swiftui` | GUI, Spatial, TV, Wearable (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`) | `CraneMock.xcframework` (Swift C-interop) | `FyreLocation`, `FyreMotion`, `FyreNotifications` |
| [`fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) | Kotlin | `jetpack` | GUI, Spatial, TV, Wearable (`android`, `android-tv`, `wear-os`, `android-xr`) | Pure-Zig JNI (`libcrane_mock.so` / `.dylib`) | `:fyre-location`, `:fyre-motion`, `:fyre-notifications` |
| [`fyre-qt`](https://github.com/fyre-project/fyre-qt) | C++20 / QML | `qt` | GUI Desktop / Embedded (`omarchy`, `linux`, `macos`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-cpp` / CMake) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-gtk`](https://github.com/fyre-project/fyre-gtk) | Rust / GTK 4 | `gtk` | GUI Desktop (`linux`, `omarchy`, `macos`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-iced`](https://github.com/fyre-project/fyre-iced) | Rust / Iced | `iced` | GUI GPU Desktop (`macos`, `linux`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-gpui`](https://github.com/fyre-project/fyre-gpui) | Rust / GPUI | `gpui` | GUI GPU Desktop (`macos`, `linux`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-dear-imgui`](https://github.com/fyre-project/fyre-dear-imgui) | C++20 / Dear ImGui | `dear-imgui` | GUI GPU Desktop / Tools (`macos`, `linux`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-cpp` / CMake) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-lvgl`](https://github.com/fyre-project/fyre-lvgl) | C / C++ / LVGL | `lvgl` | Embedded / Kiosk (`embedded`, `kiosk`, `automotive`, `watch`, `desktop-sim`) | Static `libcrane_mock.a` (`fyre-bridge-cpp` / CMake) | Target-scoped opt-in drivers |
| [`fyre-rune`](https://github.com/fyre-project/fyre-rune) | Rust / Rune | `rune` | GUI GPU Desktop (`macos`, `linux`, `windows`) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-skald`](https://github.com/fyre-project/fyre-skald) | Odin / Skald | `skald` | GUI GPU Desktop (`macos`, `linux`, `windows`) | Static `libcrane_mock.a` (Odin `foreign import`) | `location`, `motion`, `notifications` |
| [`fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) | Rust / Ratatui | `ratatui` | TUI / Terminal (`terminal`) | Static `libcrane_mock.a` (`fyre-bridge-rs`) | N/A (terminal escape-sequence capabilities) |
| [`fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) | Go / Bubble Tea | `bubbletea` | TUI / Terminal (`terminal`) | Static `libcrane_mock.a` (`cgo`) | N/A (terminal escape-sequence capabilities) |

## Contents

- **[`SPEC.md`](./SPEC.md)** — Definitive v1.2.0 RFC 2119 Fyre Native Client Specification (§1–§12).
- **[`CLIENT_SPEC.md`](./CLIENT_SPEC.md)** — Compatibility redirect stub pointing to [`SPEC.md`](./SPEC.md).
- **[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)** — Interactive Agent Skill instructions synchronized with `SPEC.md` v1.2.0 and `crane-mock` `v0.3.0`.
- **[`skills/create-fyre-client/references/`](./skills/create-fyre-client/references/)** — Discovery interview bank, `crane-mock` `v0.3.0` FFI/JNI & `FYRE_WIRE_V1` guide, reference client architecture catalog, 16-route showcase parity matrix, and 11-category conformance & release checklist.
