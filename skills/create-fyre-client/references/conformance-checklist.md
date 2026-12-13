# Fyre Client Conformance & Release Checklist

Run every check below before declaring a new Fyre client complete.

## 1. Architecture & Dialect Hygiene
- [ ] Normalized on **one** lowercase `<dialect>` token (`fyre-<dialect>`, `text/<dialect>+vml`, `text/<dialect>+vss`, `<!doctype <dialect>+vml>`).
- [ ] `fyre-bridge` delegates VML parsing/serialization, VSS 1.0 parsing/cascade, RFC 9110 Accept parsing/formatting, `GeometrySnapshot`, `LocalVMLMockHost`, and `ProgrammaticMockHost` to **`fyre-project/crane-mock`** — zero duplicated VML/VSS parsers.
- [ ] Includes executable `scripts/sync-crane-mock.sh` and pre-synced compiled `crane-mock` binary for target platform(s).
- [ ] Privacy-sensitive native capabilities (location, camera, motion, notifications, biometrics) live in separate opt-in modules if implemented.

## 2. Core Runtime & Resiliency Tests
- [ ] `FYRE_WIRE_V1` round-trip tests covering `UInt64.max` IDs, `NaN`/bounds, all 13 `RenderOp`s, all 8 `ControlState`s, and a **2,000-deep iterative `SubtreeNode` tree** (zero stack overflow).
- [ ] Bridge FFI parity tests exercising `LocalVMLMockHost`, `ProgrammaticMockHost`, `GeometrySnapshot` hit-testing, RFC 9110 `Accept`, and VSS 1.0 (`@layer`, `@import`, `@media`, `@supports` with signature probe callback, `&` nesting, `var()`, `attr()`, `reset;`, interned `styleTable` diffs).
- [ ] Modifier parser unit tests + **adversarial fuzz matrix** across every registered modifier (oversized >32 KB bypass, bad arity, `NaN`/`Infinity`, unbalanced quotes/parens, zero crashes).
- [ ] Graceful degradation tests for unknown tags (`FYRE-TAG-001`), casing typos (`FYRE-TAG-002`), malformed modifiers (`FYRE-MOD-*`), and invalid numeric attributes (`FYRE-ATTR-001`).
- [ ] 4-tier `<head>` lifecycle template cascade tests (`launch`, `connecting`, `disconnected`, `error`, `overlay` vs `replace`, `action="retry|reload|back"`, `context="..."`).
- [ ] Navigation stack, modal sheet/dialog `requestID` matching, bidirectional control edits, focus/hover VSS reactivity, and multi-threaded / race-safety tests.

## 3. Showcase & Device Verification
- [ ] Every showcase route (all 14–16 screens) loads, renders, and switches cleanly with **zero unexpected diagnostics**.
- [ ] `/device-native` updates dynamically from real RFC 9110 `Accept` negotiation across every supported device family / preset.
- [ ] `/vss` renders external `<dialect>.vss` + `@import /styles/tokens.vss` + inline `<style>` with live incremental updates.
- [ ] Live 3-tab Source Inspector (`VML` · `<dialect>.vss` · `tokens.vss`) opens, switches tabs, and dismisses cleanly.
- [ ] `--route /path` launches directly into any route via `./scripts/run-showcase.sh`.
- [ ] **Live visual verification** performed (screenshot or running window/simulator/emulator/terminal inspected with eyes — not just unit tests!).

## 4. Build Quality, Branding & Repository Polish
- [ ] **0 compiler warnings** and **0 linter warnings** under strict settings.
- [ ] `README.md` features the adaptive dark/light Fyre lockup `<picture>` header from `fyre-project/fyre-brand`, quick start, runner commands, and links to `vml-spec`, `vss-spec`, `crane-mock`, and `client-spec`.
- [ ] Native platform app icons / window icons / banners generated from `fyre-project/fyre-brand` (Faceted Glass Planes mark).
- [ ] Clean `.gitignore` (zero build caches, IDE files, or stray artifacts staged) and clean git history.
