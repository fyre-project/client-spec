# Discovery Interview Question Bank (`create-fyre-client`)

Ask these in **short, focused batches** (1–3 questions per turn, never all at once). Recommend smart defaults where the framework makes the answer obvious.

---

## Round 1 — Core Identity & Target Toolkit

1. **UI Framework & Host Language:**
   - Which exact UI framework, version, and host language are we targeting? (e.g., *WinUI 3 / Windows App SDK 1.7 + C# .NET 9*, *GTK 4 + Libadwaita + Rust*, *Slint 1.x + Rust*, *Flutter 3.x + Dart*, *LVGL 9 + C/Zig*).
2. **Normalized Dialect Name:**
   - Confirm ONE lowercase `<dialect>` token used uniformly across repo name (`fyre-<dialect>`), VML (`text/<dialect>+vml`, `<!doctype <dialect>+vml>`), VSS (`text/<dialect>+vss`), and capability ID (`"<dialect>"`).
   - *Rule:* Never split naming between ecosystem vs view layer (e.g., Android uses `jetpack` everywhere, never mixing `jetpack` and `compose`).
3. **Minimum OS / SDK Support:**
   - What minimum OS and toolchain versions should we target?

---

## Round 2 — Target Devices, Form Factors & Input Modalities

4. **Device Families & Form Factors:**
   - Which physical device classes does this client run on?
     - Mobile/Wearable: phone, tablet, foldable, watch
     - Desktop/Windowed: desktop, laptop/touch, tiling WM (Hyprland/Sway/Omarchy), compact/narrow pane
     - Living Room / Spatial / Embedded: 10-foot TV, XR/VR headset, embedded kiosk/touchscreen
     - Terminal: truecolor desktop terminal, SSH 256-color, monochrome/dumb terminal
   - What device-specific views should `/device-native` showcase for each form factor? (e.g., 3D spatial volume for XR, D-pad 10-foot focus grid for TV, live tiling-compositor theme switcher for Linux desktop, Braille canvas for TUI).
5. **Input Modalities:**
   - Which input methods are first-class? (mouse click + hover + scroll wheel, touch + swipe gestures, keyboard `Tab`/arrow/shortcut focus, D-pad/remote focus ring, rotary crown, gamepad, spatial gaze/pinch).
6. **Device-Specific `Accept` Parameters:**
   - Beyond universal RFC 9110 parameters (`target`, `os`, `locale`, `dir`, `color-scheme`, `contrast`, `reduced-motion`, `input`, `scale`, `width`, `height`), what live device properties should be negotiated in `Accept: text/<dialect>+vml; ...` and synced at runtime?
   - Examples: `spatial`, `orientation`, `h-size`/`v-size`, `compositor`/`theme`/`tiling`, `cols`/`rows`/`color-depth`/`mouse`, `mica`/`acrylic` material support, `pen`/`hdr`.

---

## Round 3 — Native Styling, Media & Showcase Scope

7. **Native Modifier Syntax (`style="..."` & `.vss`):**
   - What modifier syntax feels most idiomatic to developers of this UI framework?
     - Method-chain syntax (`padding(16).background(.accent).cornerRadius(12)`)
     - Semicolon statements (`padding(16); background(#4f46e5); radius(12);`)
     - Named parameters vs positional parameters (`padding(horizontal: 16, vertical: 8)` vs `padding(16, 8)`)
   - Does the toolkit require VSS 1.0 §11 post-processing (separating text/image/shape/container modifiers from generic layout modifiers)?
8. **Fonts, Media, Motion & Capabilities:**
   - Does the target support remote web fonts (`@font-face` / `<FontFace>` via `.ttf`/`.otf`), async images (`<AsyncImage>`), and spring/keyframe animations — or should visual/motion demos adapt (e.g., Braille/vector canvas for TUI)?
   - Are there privacy-sensitive capabilities (location, camera, biometrics, notifications) that MUST live in separate opt-in modules so core binaries never link them unnecessarily?
9. **Local Path, Packaging & Publishing:**
   - Confirm local repo path (default: `~/projects/fyre-<dialect>`), build/test runner convention (`./scripts/run-showcase.sh`), and whether to publish publicly to `fyre-project/fyre-<dialect>`.

---

## Blueprint Sign-Off

Before writing code, summarize the answers into a concise 1-screen **Client Blueprint** (dialect, language, devices, `Accept` params, modifier syntax, `crane-mock` binary target, showcase routes, and test gates) and confirm with the user.
