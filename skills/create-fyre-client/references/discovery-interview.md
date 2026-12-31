# Discovery Interview Question Bank (`create-fyre-client` · `SPEC.md`)

Ask these in **short, focused batches** (1–3 questions per turn, never all at once). Recommend smart defaults where the framework makes the answer obvious.

---

## Round 1 — Core Identity, Dialect & Conformance Class (`SPEC.md` §1–§2)

1. **UI Framework & Host Language:**
   - Which exact UI framework, version, and host language are we targeting? (e.g., *WinUI 3 / Windows App SDK 1.7 + C# .NET 9*, *GTK 4 + Libadwaita + Rust*, *Slint 1.x + Rust*, *Flutter 3.x + Dart*, *LVGL 9 + C/Zig*).
2. **Normalized Dialect Name:**
   - Confirm ONE lowercase `<dialect>` token (`^[a-z][a-z0-9-]*$`) used uniformly across repo name (`fyre-<dialect>`), VML (`text/<dialect>+vml`, `<!doctype <dialect>+vml>`), VSS (`text/<dialect>+vss`), and `DialectManifest.dialect`.
   - *Rule:* Never split naming between ecosystem vs view layer (e.g., Android uses `jetpack` everywhere, never mixing `jetpack` and `compose`).
3. **Minimum OS / SDK Support & Conformance Class:**
   - Which Conformance Class(es) apply (`GUI Mobile/Desktop`, `Spatial/XR`, `TV/Wearable`, `Embedded/Kiosk`, `TUI/Terminal`) and which of the **19 canonical `target` tokens** (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`, `android`, `android-tv`, `wear-os`, `android-xr`, `linux`, `omarchy`, `windows`, `kiosk`, `automotive`, `watch`, `embedded`, `desktop-sim`, `terminal`) and minimum OS/toolchain versions should we target?

---

## Round 2 — Target Devices, Form Factors & Input Modalities (`SPEC.md` §1.3 & §2.2)

4. **Device Families & Form Factors:**
   - Which physical device classes does this client run on?
     - Mobile/Wearable: phone, tablet, foldable, watch
     - Desktop/Windowed: desktop, laptop/touch, tiling WM (Hyprland/Sway/Omarchy), compact/narrow pane
     - Living Room / Spatial / Embedded: 10-foot TV, XR/VR headset, embedded kiosk/touchscreen
     - Terminal: truecolor desktop terminal, SSH 256-color, monochrome/dumb terminal
   - Which realistic app should the showcase be (Slate, adapted to this toolkit, or another one), and which of its screens differ on each form factor?
   - Are any primitives genuinely absent under the **Unsupported-Feature Skip Rule** (`SPEC.md` §1.3) — e.g., remote fonts on TUI, haptics on desktop, or multi-window on TV/watch?
5. **Input Modalities & Desktop/Display Craft (`SPEC.md` §10.5):**
   - Which input methods are first-class? (mouse click + hover + native mouse-wheel/trackpad scrolling, touch + swipe gestures, keyboard `Tab`/arrow/shortcut focus, D-pad/remote focus ring, rotary crown, gamepad, stylus, or spatial gaze/pinch).
   - For desktop windowed targets, confirm native window chrome (`TitlebarOptions.title`, `window_min_size`, macOS menu bar `⌘Q`/`⌘W`/`⌘C`/`⌘X`/`⌘V`/`⌘A`/`⌘R`/`⌘I`, clean quit-on-last-window-close), HiDPI vector/TTF + monospace font loading, and Light/Dark semantic theme tokens (WCAG AA contrast).
6. **Device-Specific RFC 9110 `Accept` Parameters:**
   - Beyond universal parameters (`target`, `os`, `locale`, `dir`, `color-scheme`, `contrast`, `reduced-motion`, `input`, `scale`, `width`, `height`), what live device properties should be negotiated in `Accept: text/<dialect>+vml; ...` and synced at runtime?
   - Examples: `spatial`, `orientation`, `h-size`/`v-size`, `compositor`/`theme`/`tiling`, `cols`/`rows`/`color-depth`/`unicode`/`mouse`, `mica`/`acrylic` material support, `pen`/`hdr`.

---

## Round 3 — Native Styling, Capabilities, Privacy Isolation & Tooling (`SPEC.md` §6–§12)

7. **Native Modifier Syntax, Reconciliation & Unidirectional Sync (`SPEC.md` §4.4, §6 & §7.4):**
   - What modifier syntax feels most idiomatic to developers of this UI framework? (method-chain `.padding(16).cornerRadius(12)` vs semicolon statements `padding(16); cornerRadius(12);`, named vs positional arguments).
   - Does the toolkit require VSS §11 post-processing (separating text/image/shape/container modifiers from generic layout modifiers)?
   - Confirm how the toolkit enforces **strictly unidirectional data flow** (one-way downward `RenderCommit` & `attr(...)` reads, upward standard DOM events only — zero two-way client-side binding), in-place `FyreNodeID`-keyed reconciliation (zero full-tree teardown on incremental commits/hover/focus), `FyreTextDraftState` `edit_revision` / UTF-16 cursor / IME preservation, and durable unidirectional downward property sync (e.g., QML `Binding` / `onIncomingChanged`).
8. **Capabilities, Privacy Isolation & Media (`SPEC.md` §8 & §10):**
   - Confirm built-in privacy-safe capabilities (`fyre.clipboard`, `fyre.filePicker` `pick`-only, `fyre.share` `http`/`https`-only, `fyre.haptics`) vs. **separate Layer-3 opt-in privacy modules** (`fyre-location`, `fyre-motion`, `fyre-notifications`) adhering to the locked §8.2 JSON schemas so core binaries pass the Build-Time Privacy Isolation Audit Gate (`SPEC.md` §8.4).
   - Does the target support remote web fonts (`@font-face`/`<FontFace>` via raw binary SFNT `font_bytes`), async images (`<AsyncImage>` with `phase.*` slots and pre-decode `4096×4096` bounds), 10k-row list/table virtualization, and spring/keyframe animations?
9. **Local Path, Shared Bridge, Starter App & Publishing:**
   - Confirm local repo path (default: `~/projects/fyre/fyre-<dialect>`), shared Layer-1 bridge reuse (`fyre-bridge-rs` for Rust, `fyre-bridge-cpp` for C/C++), starter app path (`Example/FyreStarter` or `examples/fyre_starter.*`), scripts (`scripts/{sync-crane-mock,run-showcase,benchmark}.sh` syncing from `../../crane-mock/dist` + `SHA256SUMS`), and whether to publish publicly to `fyre-project/fyre-<dialect>`.

---

## Blueprint Sign-Off

Before writing code, summarize the answers into a concise 1-screen **Client Blueprint** (dialect, Conformance Class, language, canonical target tokens & explicit skips, `Accept` params, modifier syntax & VSS §11 rules, strictly unidirectional data flow, incremental reconciliation & durable downward sync strategy, desktop/HiDPI craft plan, `crane-mock` / shared bridge & FFI safety strategy, Layer-3 opt-in capability modules & locked §8.2 schemas, the showcase app and its screens, starter app, 11-category `fyre-tck` multi-frame conformance plan, and release/DevTools hardening gates) and confirm with the user.
