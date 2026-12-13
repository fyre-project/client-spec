<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-light.svg" />
    <img alt="fyre" src="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" height="64" />
  </picture>
</p>

# Fyre Client Specification & Generator Skill (`client-spec`)

Authoritative engineering specification (**[CLIENT_SPEC.md](./CLIENT_SPEC.md)**) and installable AI Agent Skill (**[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)**) for creating brand-new, spec-conformant **Fyre** native UI clients on any UI framework and device family.

## Install the Agent Skill

```bash
npx skills add fyre-project/client-spec
```

Or copy [`skills/create-fyre-client/`](./skills/create-fyre-client/) into `~/.agents/skills/create-fyre-client/` (compatible with Antigravity, Claude Code, Codex, Cursor, and OpenCode).

Once installed, ask your agent to create a new Fyre client (e.g., *"Create a Fyre client for WinUI 3"*, *"Build a GTK 4 Fyre client"*, *"Scaffold a Slint Fyre client"*). The skill interviews you about target devices, form factors, UI framework idioms, and input modalities, then builds a complete client on top of:

- **[VML 2.0 Specification](https://github.com/fyre-project/vml-spec)** (`text/<dialect>+vml`)
- **[VSS 1.0 Specification](https://github.com/fyre-project/vss-spec)** (`text/<dialect>+vss` & `text/vss`)
- **[Shared Zig Mock Crane Engine](https://github.com/fyre-project/crane-mock)** (`libcrane_mock` C ABI / JNI / XCFramework + `FYRE_WIRE_V1`)
- **[Fyre Brand Identity](https://github.com/fyre-project/fyre-brand)** (Faceted Glass Planes icons, banners, and adaptive headers)

## Reference Fyre Clients

| Client | Language | Dialect | Device Families | Bridge Binding |
| --- | --- | --- | --- | --- |
| [`fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) | Swift 6 | `swiftui` | iPhone, iPad, Mac, Apple TV, Apple Watch, Vision Pro | `CraneMock.xcframework` (Swift C-interop) |
| [`fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) | Kotlin | `jetpack` | Phone, Tablet, Foldable, Wear OS, Android TV, Android XR | Pure-Zig JNI (`libcrane_mock.so` / `.dylib`) |
| [`fyre-qt`](https://github.com/fyre-project/fyre-qt) | C++20 / QML | `qt` | Omarchy 4 (Hyprland), KDE, GNOME, macOS, Windows, Embedded | Static `libcrane_mock.a` (CMake) |
| [`fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) | Rust | `ratatui` | Desktop Terminal, Narrow Pane, SSH 256-color, Mono | Static `libcrane_mock.a` (`extern "C"` FFI) |
| [`fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) | Go | `bubbletea` | Desktop Terminal, Narrow Pane, SSH 256-color, Mono | Static `libcrane_mock.a` (`cgo`) |

## Contents

- **[`CLIENT_SPEC.md`](./CLIENT_SPEC.md)** — Normative architecture, runtime contracts, error taxonomy, showcase parity requirements, and release gates.
- **[`skills/create-fyre-client/SKILL.md`](./skills/create-fyre-client/SKILL.md)** — Interactive Agent Skill instructions.
- **[`skills/create-fyre-client/references/`](./skills/create-fyre-client/references/)** — Discovery interview bank, `crane-mock` FFI & `FYRE_WIRE_V1` guide, 5-client architecture catalog, showcase parity matrix, and conformance checklist.
