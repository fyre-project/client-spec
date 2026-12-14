# Discovery Interview Question Bank (`create-fyre-client` · `SPEC.md` v1.1.0)

Ask these in **short, focused batches** (1–3 questions per turn, never all at once). Recommend smart defaults where the framework makes the answer obvious.

---

## Round 1 — Core Identity, Dialect & Conformance Class (`SPEC.md` §1–§2)

1. **UI Framework & Host Language:**
   - Which exact UI framework, version, and host language are we targeting? (e.g., *WinUI 3 / Windows App SDK 1.7 + C# .NET 9*, *GTK 4 + Libadwaita + Rust*, *Slint 1.x + Rust*, *Flutter 3.x + Dart*, *LVGL 9 + C/Zig*).
2. **Normalized Dialect Name:**
   - Confirm ONE lowercase `<dialect>` token (`^[a-z][a-z0-9-]*$`) used uniformly across repo name (`fyre-<dialect>`), VML (`text/<dialect>+vml`, `<!doctype <dialect>+vml>`), VSS (`text/<dialect>+vss`), and `DialectManifest.dialect`.
   - *Rule:* Never split naming between ecosystem vs view layer (e.g., Android uses `jetpack` everywhere, never mixing `jetpack` and `compose`).
3. **Minimum OS / SDK Support & Conformance Class:**
   - Which Conformance Class(es) apply (`GUI Mobile/Desktop`, `Spatial/XR`, `TV/Wearable`, `TUI/Terminal`) and what minimum OS/toolchain versions should we target?

---

## Round 2 — Target Devices, Form Factors & Input Modalities (`SPEC.md` §1.3 & §2.2)

4. **Device Families & Form Factors:**
   - Which physical device classes does this client run on?
     - Mobile/Wearable: phone, tablet, foldable, watch
     - Desktop/Windowed: desktop, laptop/touch, tiling WM (Hyprland/Sway/Omarchy), compact/narrow pane
     - Living Room / Spatial / Embedded: 10-foot TV, XR/VR headset, embedded kiosk/touchscreen
     - Terminal: truecolor desktop terminal, SSH 256-color, monochrome/dumb terminal
   - What device-specific views should `/device-native` (or `/desktop-native` / `/terminal-native`) showcase for each form factor?
   - Are any primitives genuinely absent under the **Unsupported-Feature Skip Rule** (`SPEC.md` §1.3) — e.g., remote fonts on TUI, haptics on desktop, or multi-window on TV/watch?
5. **Input Modalities & Desktop/Display Craft (`SPEC.md` §10.5):**
   - Which input methods are first-class? (mouse click + hover + native mouse-wheel/trackpad scrolling, touch + swipe gestures, keyboard `Tab`/arrow/shortcut focus, D-pad/remote focus ring, rotary crown, gamepad, stylus, or spatial gaze/pinch).
   - For desktop windowed targets, confirm native window chrome (`TitlebarOptions.title`, `window_min_size`, macOS menu bar `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`, clean quit-on-last-window-close), HiDPI vector/TTF + monospace font loading, and Light/Dark semantic theme tokens (WCAG AA contrast).
6. **Device-Specific RFC 9110 `Accept` Parameters:**
   - Beyond universal parameters (`target`, `os`, `locale`, `dir`, `color-scheme`, `contrast`, `reduced-motion`, `input`, `scale`, `width`, `height`), what live device properties should be negotiated in `Accept: text/<dialect>+vml; ...` and synced at runtime?
   - Examples: `spatial`, `orientation`, `h-size`/`v-size`, `compositor`/`theme`/`tiling`, `cols`/`rows`/`color-depth`/`unicode`/`mouse`, `mica`/`acrylic` material support, `pen`/`hdr`.

---

## Round 3 — Native Styling, Capabilities, Privacy Isolation & Tooling (`SPEC.md` §6–§12)

7. **Native Modifier Syntax, Reconciliation & Bindings (`SPEC.md` §4.4 & §6):**
   - What modifier syntax feels most idiomatic to developers of this UI framework? (method-chain `.padding(16).cornerRadius(12)` vs semicolon statements `padding(16); cornerRadius(12);`, named vs positional arguments).
   - Does the toolkit require VSS 1.0 §11 post-processing (separating text/image/shape/container modifiers from generic layout modifiers)?
   - Confirm how the toolkit maintains in-place `FyreNodeID`-keyed reconciliation (zero full-tree teardown on incremental commits/hover/focus), `FyreTextDraftState` cursor/IME preservation, and durable two-way bindings (e.g., QML `Binding` / `onIncomingChanged`).
8. **Capabilities, Privacy Isolation & Media (`SPEC.md` §8 & §10):**
   - Confirm built-in privacy-safe capabilities (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`) vs. **separate Layer-3 opt-in privacy modules** (`fyre-location`, `fyre-motion`, `fyre-notifications`) so core binaries pass the Build-Time Privacy Isolation Audit Gate (`SPEC.md` §8.4).
   - Does the target support remote web fonts (`@font-face`/`<FontFace>` via `.ttf`/`.otf`), async images (`<AsyncImage>` with `phase.*` slots), and spring/keyframe animations?
9. **Local Path, Starter App & Publishing:**
   - Confirm local repo path (default: `~/projects/fyre-<dialect>`), starter app path (`Example/FyreStarter` or `examples/fyre_starter.*`), scripts (`scripts/{sync-crane-mock,run-showcase,benchmark}.sh`), and whether to publish publicly to `fyre-project/fyre-<dialect>`.

---

## Blueprint Sign-Off

Before writing code, summarize the answers into a concise 1-screen **Client Blueprint** (dialect, Conformance Class, language, target devices & explicit skips, `Accept` params, modifier syntax & VSS §11 rules, incremental reconciliation & durable binding strategy, desktop/HiDPI craft plan, `crane-mock` `v0.2.0` binary target & FFI safety strategy, Layer-3 opt-in capability modules, 16 showcase routes, starter app, 11-category multi-frame conformance plan, and release gates) and confirm with the user.
