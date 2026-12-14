<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-light.svg" />
    <img alt="fyre" src="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" height="64" />
  </picture>
</p>

# Fyre Client Specification & Generator Skill (`client-spec`)

Definitive, RFC 2119 normative engineering specification (**[`SPEC.md`](./SPEC.md)** — **v1.1.0**) and installable AI Agent Skill (**[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)**) for creating brand-new, spec-conformant **Fyre** native UI clients on any UI framework and device family.

## Companion Ecosystem

- **[Fyre Client Specification v1.1.0 (`SPEC.md`)](./SPEC.md)** — Normative architecture, boot-time truthful Crane `DialectManifest` & Custom Element protocol, `FYRE_WIRE_V1` bridge & zero-unwind FFI/resource safety, in-place incremental reconciliation & `FyreTextDraftState` editing preservation, extensibility APIs, live privacy-isolated capabilities, genuinely rendered 4-tier lifecycle/PWA templates, native OS/HiDPI display craft (§10.5), 22-code `FYRE-*` diagnostics, DevTools/MCP, release hardening gates, 11-category multi-frame interactive conformance suite, and 16-route showcase standard.
- **[VML 2.0 Specification](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)** (`text/<dialect>+vml`)
- **[VSS 1.0 Specification](https://github.com/fyre-project/vss-spec/blob/main/SPEC.md)** (`text/<dialect>+vss` & `text/vss`)
- **[Shared Zig Mock Crane Engine (`crane-mock` `v0.2.0`)](https://github.com/fyre-project/crane-mock)** (`libcrane_mock` — 85 C ABI / 76 JNI exports + `FYRE_WIRE_V1`)
- **[Crane Web Engine](https://github.com/fyre-project/crane)** (`include/crane.h` & Platform Protocol §6.9)
- **[Fyre Brand Identity](https://github.com/fyre-project/fyre-brand)** (Faceted Glass Planes icons, banners, and adaptive headers)

## Install the Agent Skill

```bash
npx skills add fyre-project/client-spec
```

Or copy [`skills/create-fyre-client/`](./skills/create-fyre-client/) into `~/.agents/skills/create-fyre-client/` (or `~/.gemini/config/skills/create-fyre-client/` for Antigravity; compatible with Claude Code, Codex, Cursor, and OpenCode).

Once installed, ask your agent to create a new Fyre client (e.g., *"Create a Fyre client for WinUI 3"*, *"Build a GTK 4 Fyre client"*, *"Scaffold a Slint Fyre client"*). The skill interviews you about target devices, form factors, UI framework idioms, opt-in capabilities, and input modalities, then builds a complete client conforming to **[`SPEC.md`](./SPEC.md)** §1–§12.

## Reference Fyre Clients

| Client | Language | Dialect | Conformance Classes & Targets | Bridge Binding (`crane-mock` `v0.2.0`) | Opt-In Privacy Modules |
| --- | --- | --- | --- | --- | --- |
| [`fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) | Swift 6 | `swiftui` | GUI, Spatial, TV, Wearable (iPhone, iPad, Mac, Apple TV, Apple Watch, Vision Pro) | `CraneMock.xcframework` (Swift C-interop) | `FyreLocation`, `FyreMotion`, `FyreNotifications` |
| [`fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) | Kotlin | `jetpack` | GUI, Spatial, TV, Wearable (Phone, Tablet, Foldable, Wear OS, Android TV, Android XR) | Pure-Zig JNI (`libcrane_mock.so` / `.dylib`) | `:fyre-location`, `:fyre-motion`, `:fyre-notifications` |
| [`fyre-qt`](https://github.com/fyre-project/fyre-qt) | C++20 / QML | `qt` | GUI Desktop / Embedded (Omarchy 4 / Hyprland, KDE, GNOME, macOS, Windows) | Static `libcrane_mock.a` (CMake) | `fyre-location`, `fyre-motion`, `fyre-notifications` |
| [`fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) | Rust | `ratatui` | TUI / Terminal (Desktop truecolor, Narrow Pane, SSH 256-color, Mono) | Static `libcrane_mock.a` (`extern "C"` FFI) | N/A (terminal escape-sequence capabilities) |
| [`fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) | Go | `bubbletea` | TUI / Terminal (Desktop truecolor, Narrow Pane, SSH 256-color, Mono) | Static `libcrane_mock.a` (`cgo`) | N/A (terminal escape-sequence capabilities) |

## Contents

- **[`SPEC.md`](./SPEC.md)** — Definitive v1.1.0 RFC 2119 Fyre Native Client Specification (§1–§12).
- **[`CLIENT_SPEC.md`](./CLIENT_SPEC.md)** — Compatibility redirect stub pointing to [`SPEC.md`](./SPEC.md).
- **[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)** — Interactive Agent Skill instructions synchronized with `SPEC.md` v1.1.0 and `crane-mock` `v0.2.0`.
- **[`skills/create-fyre-client/references/`](./skills/create-fyre-client/references/)** — Discovery interview bank, `crane-mock` `v0.2.0` FFI/JNI & `FYRE_WIRE_V1` guide, reference client architecture catalog, 16-route showcase parity matrix, and 11-category conformance & release checklist.
