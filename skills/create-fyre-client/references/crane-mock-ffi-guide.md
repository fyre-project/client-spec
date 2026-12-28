# Linking `fyre-project/crane-mock` & `FYRE_WIRE_V2` Codec Guide

All Fyre clients share one compiled Zig 0.16.0 mock Crane engine: **`https://github.com/fyre-project/crane-mock`** (aligned with **[`SPEC.md`](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)** §3–§4 & §8 and **[`crane-casa/crane`](https://github.com/crane-casa/crane)**).

> **Shared Layer-1 Bridges & TCK:** Rust clients SHOULD depend on **`fyre-bridge-rs`** and C/C++ clients SHOULD depend on **`fyre-bridge-cpp`** rather than re-implementing `FYRE_WIRE_V2` codecs and FFI trampolines from scratch. All bridges validate against **`fyre-tck`** golden binary vectors.

## 1. Pre-Built Assets (`dist/`, `SHA256SUMS` & GitHub Releases)

| Host Language / Platform | Asset from `crane-mock/dist/` | How to Link |
| --- | --- | --- |
| **Swift (Apple 5 platforms)** | `dist/apple/CraneMock.xcframework` | SwiftPM `.binaryTarget(name: "CCraneMock", path: "Vendor/CraneMock.xcframework")` |
| **Kotlin / Android + JVM** | `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/<host>/libcrane_mock.*` | `System.loadLibrary("crane_mock")` on Android; classpath/library-path load on JVM tests (pure-Zig JNI, zero NDK!) |
| **C / C++ (Qt, Dear ImGui, LVGL, WinUI C++)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | Prefer shared `fyre-bridge-cpp` or CMake `target_link_libraries(... libcrane_mock.a)` + `#include "crane_mock.h"` |
| **Rust (GTK, Iced, GPUI, Ratatui, Slint)** | `dist/native/<host>/libcrane_mock.a` | Prefer shared `fyre-bridge-rs` or `build.rs` `cargo:rustc-link-lib=static=crane_mock` + `extern "C"` |
| **Go (Bubble Tea, Fyne)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | `cgo` `#cgo CFLAGS: -I...` / `#cgo LDFLAGS: ...libcrane_mock.a` |
| **C# (.NET / WinUI 3) / Dart (Flutter)** | Build `.dll`/`.dylib`/`.so` via `zig build dylib -Dtarget=x86_64-windows-gnu -Doptimize=ReleaseSafe -Dstrip=true` | `[DllImport("crane_mock")]` (C#) or `dart:ffi` `DynamicLibrary.open(...)` |

Always ship a `scripts/sync-crane-mock.sh` script copying the platform asset from **`../../crane-mock/dist/`** (falling back to `../crane-mock/dist/` or downloading the matching release archive from `https://github.com/fyre-project/crane-mock/releases`) AND **verifying every copied/downloaded artifact against `SHA256SUMS`** (`shasum -a 256 -c` / `sha256sum -c`) before installing!

---

## 2. C ABI & JNI Surface (`include/crane_mock.h`)

Key invariants:
- **Thread-safe, non-reentrant locking:** Every `crane_mock_host_*` and `crane_geometry_*` call is thread-safe. Embedder callbacks (`on_event`, `dynamic_route_fn`, `probe_fn`, `input_hook`, `dialog_hook`, `call_hook`, `profile_hook`, `destroy_ctx`) are ALWAYS invoked **after** internal locks are released, in strict FIFO order.
- **Memory ownership:**
  - `crane_bytes_t` passed into callbacks is **borrowed** for the callback duration only — decode or copy immediately.
  - `crane_owned_bytes_t` returned by `crane_*` MUST be freed with `crane_bytes_free(bytes)`.
  - Embedder callbacks returning owned UTF-8 bytes (`dynamic_route_fn`) MUST allocate with `crane_alloc_bytes(len)`.
- **Exported symbol groups (C ABI & pure-Zig JNI):**
  - **Stateless VML / VSS / Accept / Wire:** `crane_bytes_free`, `crane_alloc_bytes`, `crane_vml_parse`, `crane_vml_parse_ex`, `crane_vml_serialize`, `crane_vss_strip_comments`, `crane_vss_resolve_url`, `crane_vss_resolve_url_ex`, `crane_vss_parse`, `crane_vss_parse_inline_style`, `crane_vss_resolve`, `crane_accept_parse`, `crane_accept_parse_detailed`, `crane_accept_format`, `crane_wire_to_json` (`kind = 1..6`, including `CRANE_WIRE_KIND_DIALECT_MANIFEST = 6`).
  - **Geometry (`crane_geometry_*`):** `create`, `destroy`, `reset`, `update_node`, `update_scroll`, `remove_node`, `update_viewport`, `get_viewport`, `hit_test`, `get_layout_box`, `is_rendered`, `get_scroll`, `get_rendered_text`, `tracked_count`.
  - **Mock Host (`mode = 0` LocalVML, `mode = 1` Programmatic):**
    - Core lifecycle & routes: `create`, `destroy`, `set_delegate`, `start`, `shutdown`, `register_route`, `register_dynamic_route`, `register_failing_route`, `register_stylesheet`, `register_failing_stylesheet`, `unregister_stylesheet`.
    - **Boot-Frozen Custom Element Manifest:** `crane_mock_host_register_dialect_manifest` (JNI: `nativeHostRegisterDialectManifest`).
    - **Calls From a Page (`SPEC.md` §7.4):** `respond_call`, `emit_call`, `set_call_hook`, `register_capability_id`, `unregister_capability_id` (JNI: `nativeHostRespondCall`, `nativeHostEmitCall`, `nativeHostSetCallHook`).
    - **DevTools / MCP Lifecycle:** `crane_mock_host_start_devtools`, `crane_mock_host_stop_devtools` (JNI: `nativeHostStartDevtools`, `nativeHostStopDevtools`).
    - Tabs, input, dialogs, emissions & environment: `set_input_hook`, `set_dialog_hook`, `set_profile_hook`, `set_sites`, `create_tab`, `close_tab`, `navigate`, `stop`, `reload`, `retry`, `go_history`, `request_resync`, `dispatch_input`, `respond_dialog`, `respond_file`, `retry_file`, `load_resource`, `cancel_resource`, `load_vml`, `load_vml_ex`, `allocate_node_ids`, `emit_ops`, `emit_commit`, `emit_navigation`, `emit_navigation_failure`, `emit_dialog`, `emit_console`, `emit_font_face`, `emit_open_url`, `emit_measure`, `simulate_connection_state`, `set_client_profile`, `set_dialect_capabilities`, `set_simulated_offline`, `is_simulated_offline`, `set_network_reachability`, `set_visibility`, `set_viewport`, `set_css_env`, `notify_layout_updated`, `notify_memory_pressure`, `flush_storage`, `query` (`1..15`, including `CRANE_QUERY_DIALECT_MANIFEST = 14` and `CRANE_QUERY_DEVTOOLS_INFO = 15`).

---

## 3. `FYRE_WIRE_V2` Binary Wire Specification (`crane-mock`)

All integers and IEEE-754 floats are **little-endian**. Zero external serialization dependencies. Magic `u32` **`0x46595202`** has exact on-wire little-endian byte sequence **`02 52 59 46`**.

### Mandatory Decoder Budget, Strict UTF-8 & Exact-Consumption Rules
- **Pre-Allocation Bounds Check:** Validate EVERY declared count (`child_count`, `op_count`, `element_count`, `str_list`/`kv_list` counts, `str`/`bytes` lengths) against **remaining input bytes BEFORE allocating**, alongside `MAX_LIST_ITEMS = 500,000` and `MAX_STRING_BYTES = 32 MiB`.
- **Commit-Wide Aggregate Node Cap:** Enforce `<= 500,000` total `SubtreeNode`s across **all** subtrees combined in a single `RenderCommit`.
- **Strict UTF-8 Validation:** Validate UTF-8 strictly on every `str` field across every language (reject invalid UTF-8 with `CRANE_MOCK_ERR_PARSE_FAILED` / `FYRE-BRIDGE-001`). Use `bytes` / `opt_bytes` for raw binary payloads (e.g., SFNT `font_bytes`).
- **Fixed-Layout & Exact Consumption:** Every record is fixed-layout; decoders MUST verify `offset == input.len` (rejecting trailing garbage bytes). A record can change at any time, because an engine and its client ship together.

### Primitives
- `u8`, `bool` (`0`/`1`), `u16`, `u32`, `i32`, `u64`, `i64`, `f64` (IEEE-754 bits)
- `str`: `u32 len` + `len` strictly-validated UTF-8 bytes
- `bytes`: `u32 len` + `len` raw binary bytes
- `opt_<T>`: `u8 present` (`0` = absent, `1` = `<T>`) — e.g., `opt_bytes` = `u8 present` + optional (`u32 len` + raw bytes)
- `str_list`: `u32 count` + `count * str`
- `kv_list`: `u32 count` + `count * (str key, str value)`

### `ControlState` & `ControlStateSchema` (`tag: u8`)
| Tag | Variant | `ControlState` Fields |
| --- | --- | --- |
| `0` | `none` | — |
| `1` | `text` | `str value`, `opt_i32 selection_start`, `opt_i32 selection_end` *(UTF-16 code units!)* |
| `2` | `checked` | `bool value` |
| `3` | `selection` | `str_list values` |
| `4` | `numeric` | `f64 value`, `opt_f64 min`, `opt_f64 max`, `opt_f64 step` |
| `5` | `date` | `str iso8601` |
| `6` | `multi_date` | `str_list iso8601_values` |
| `7` | `color` | `str css_value` |
| `8` | `files` | `str_list ids` |
| `9` | `json` | `str text` |

### `DialectManifest` & `ElementDefinitionSpec` (`SPEC.md` §3.4–§3.5)
- **`DialectManifest`:**
  `u32 magic` (`0x46595202`, bytes `02 52 59 46`) · `str dialect` · `str content_type` · `str vss_media_type` · `u32 element_count` · `ElementDefinitionSpec[element_count]` · `str_list modifiers` · `str_list attribute_references` · `str_list prepared_modifiers` · `str_list file_modifiers` · `str_list native_functions` · `str_list capability_ids` · `kv_list validation_messages`
- **`ElementDefinitionSpec`:**
  `str tag_name` · `str_list observed_attributes` · `u8 form_role` (`0=none,1=form,2=control,3=button`) · `u8 control_state_schema` (`0..9`) · `str_list value_attributes` · `str_list presence_attributes` · `opt_str default_value` · `bool value_is_secret` · `str_list min_attributes` · `str_list max_attributes` · `str_list step_attributes` · `opt_str default_min` · `opt_str default_max` · `u32 state_count` · `StateAttribute[state_count] state_attributes` (`u8 state`, `str name`, `opt_str value`) · `str selection_start_attribute` · `str selection_end_attribute` · `str default_aria_role` · `str_list template_slots` · `bool context_specific_modifiers` · `str_list js_properties` · `str_list js_methods` · `str_list dispatched_events`
- **Status codes on `register_dialect_manifest`:** `CRANE_MOCK_ERR_PARSE_FAILED (4)` for corrupt wire/bad magic/invalid UTF-8/invalid schema tag/trailing bytes; `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` for empty/control-char `dialect`, invalid `tag_name`, or any of the **9 exact lowercase reserved envelope tags** (`vml`, `head`, `body`, `title`, `meta`, `link`, `script`, `style`, `template` — exact case-sensitive `std.mem.eql` ONLY -> `FYRE-TAG-004`; PascalCase `<Link>`, `<Title>`, and `<Template>` MUST pass!).
- **Immutability vs. Runtime Capabilities (§3.5):** `elements`, `modifiers`, and `native_functions` are frozen at `engine.start()`; runtime capability availability (`registerCapabilityID`/`unregisterCapabilityID`) and OS permissions remain dynamically observable. Only genuinely implemented capabilities using canonical `fyre.*` IDs and §8.2 JSON schemas may be advertised.

### `DevToolsOptions` & `DevToolsInfo` (`SPEC.md` §11.3)
- **`DevToolsOptions`:** `bool enabled` · `str host` (loopback `"127.0.0.1"` / `"::1"` ONLY) · `u16 port` · `bool enable_mcp` · `u16 mcp_port`
- **`DevToolsInfo`:** `bool active` · `str inspector_url` · `str frontend_url` · `str mcp_url` · `u16 port`
- *(Debug builds MUST require a 256-bit random Bearer token and reject cross-origin `Origin` headers with `403`; Release builds MUST strip DevTools/MCP completely.)*

### `SubtreeNode` (Iterative Pre-Order — Zero Recursion!)
`u64 id` · `u8 kind` (`0=document,1=element,2=text,3=comment,4=documentType,5=documentFragment,6=template`) · `str tag_name` · `str text_value` · `kv_list attributes` · `ControlState control_state` · `u32 interaction_states` · `opt_str_list resolved_style_statements` · `u8 prepared_modifiers` · `u32 child_count`, followed by `child_count` child subtrees in pre-order.

Always encode and decode `SubtreeNode` using an explicit heap stack so **2,000-deep trees** never overflow the call stack!

### `RenderCommit` & `RenderOp` (`tag: u8`, `0..13`)
- **`RenderCommit`:** `u32 magic` (`0x46595202`, bytes `02 52 59 46`) · `u64 tab_id` · `u64 sequence` · `u64 timestamp_ns` · `opt_str animation` · `str_list style_table` · `u32 op_count` · `RenderOp[op_count]`
- **`RenderOp` (`0..13`):** `0=reset_document(str url, opt_str title, bool is_from_cache, bool clears_saved_templates, u32 count, LifecycleTemplate[count], SubtreeNode)` · `1=insert_subtree(u64 parent, opt_u64 prev_sib, SubtreeNode)` · `2=remove_node(u64)` · `3=set_attribute(u64, str, str)` · `4=remove_attribute(u64, str)` · `5=set_text(u64, str)` · `6=set_control_state(u64 node_id, ControlState control_state, u64 acknowledged_edit_revision)` · `7=set_focus(opt_u64)` · `8=set_interaction_states(u64, u32)` · `9=scroll_to(u64, f64 x, f64 y, bool anim)` · `10=scroll_into_view(u64, u8 anchor, bool anim)` · `11=set_resolved_styles(u64, opt_str_list)` · `12=set_interned_styles(u64, u32 count, u32[count])` · `13=set_prepared_modifiers(u64, u8)`.

### `InputEvent` (`tag: u8`, `0..6` ONLY — Strictly Unidirectional!)
- `0 = activate`: `{ node_id: u64 }`
- `1 = edit_control`: `{ node_id: u64, control_state: ControlState, edit_revision: u64, is_final: bool }`
- `2 = key`: `{ node_id: opt_u64, key: str, code: str, is_down: u8, modifiers: u32 }` (`modifiers` bitmask: `1=Shift, 2=Control, 4=Alt/Option, 8=Meta/Command, 16=Repeat`)
- `3 = ime`: `{ node_id: u64, phase: u8 (0=start, 1=update, 2=end, 3=cancel), text: str }`
- `4 = focus`: `{ node_id: opt_u64 }`
- `5 = hover`: `{ node_id: u64, is_hovering: u8 }`
- `6 = custom_event`: `{ node_id: u64, name: str, detail_json: opt_str, is_from_user: bool }`
- *(`tag >= 7` MUST be rejected as `InvalidTag` / `CRANE_MOCK_ERR_PARSE_FAILED`; two-way client-side data binding is FORBIDDEN.)*

### Physical `CSSEnv` (`crane_mock_host_set_css_env`)
`f64 safe_area_top` · `f64 safe_area_right` · `f64 safe_area_bottom` · `f64 safe_area_left` · `f64 keyboard_height` *(CSS Environment Variables Level 1 physical insets, RTL-safe)*.

### Event Payloads (`crane_mock_event_kind` `1..23`)
- `1 (RENDER_COMMIT)` → `RenderCommit`
- `2 (NAVIGATION)` → `u64 tab_id`, `u8 kind (0..3)`, `str url`, `opt_str title`, `i32 entry_index`, `str entry_key`, `u8 presentation_hint (0..5)`, `bool is_restored`
- `3 (DIALOG_REQUEST)` → `u64 id`, `u64 tab_id`, `u8 kind (0=alert,1=confirm,2=prompt,3=beforeunload,4=send a form again)`, `str origin`, `str message`, `str default_text`
- `4 (CONSOLE)` → `u64 tab_id` (`0` if no page has caused it), `u8 level (0=debug..4=error)`, `str message`
- `5 (NAVIGATION_FAILURE)` → `u64 tab_id`, `str url`, `str message`, `opt_i32 status_code`, `bool is_offline`
- `6 (CONNECTION_STATE)` → `u8 tag (0=launch,1=connecting,2=connected,3=disconnected(opt_str),4=error(NavigationFailure))`
- `7 (FONT_FACE)` → `u64 tab_id`, `u64 node_id`, `str family`, `u16 weight`, `u8 style (0..2)`, `u8 display (0..4)`, `opt_str src_url`, `opt_bytes font_bytes` *(raw SFNT binary bytes — NEVER base64 or UTF-8 string; `node_id` identifies originating `<FontFace>` element for `load`/`error` events, `0` for CSS `@font-face`)*
- `8 (OPEN_URL)` → `u64 tab_id`, `str url`, `u8 target (0=browser,1=new window)`, `bool has_user_activation`, `opt_str window_name`, `str window_features`
- `9 (CALL)` → `u64 id`, `u64 tab_id`, `u64 node_id`, `str origin`, `str url`, `bool has_user_activation`, `str target`, `str method`, `str argument_json` — answered with `respond_call`: `u8 tag` (`0` = `str json`, `1` = `str name`, `str message`, `2` = `bytes data`)
- `10 (MEASURE)` → `u64 tab_id`, `u8 mode (0=stop,1=once,2=until stopped)`
- `11 (REQUEST_CANCELLED)` → `u64 tab_id`, `u8 kind (0=dialog,1=call)`, `u64 id`
- `12 (HOVER)` → `u64 tab_id`, `bool is_wanted`
- `13 (INVALID_CONTROLS)` → `u64 tab_id`, `u32 count`, `count` × (`u64 node_id`, `str message`)
- `14 (DISMISS)` → `u64 tab_id`, `u64 node_id`, `opt_str return_value`
- `15 (BEFOREUNLOAD)` → `u64 tab_id`, `i32 entry_index` (`-1` if no page can ask before the user leaves it)
- `16 (TAB_DESTROYED)` → `u64 tab_id`
- `17 (FILE)` → `u64 id`, `u64 tab_id`, `str url`, `str name`, `str type`, `opt_u64 size`, `bool is_attachment`, `bool has_user_activation`, answered with `respond_file`: `opt_str path`
- `18 (FILE_PROGRESS)` → `u64 id`, `u64 tab_id`, `u64 received`, `u8 state (0=loading,1=complete,2=broken off,3=cannot be written)`
- `19 (NAVIGATION_STARTED)` → `u64 tab_id`, `str url`, `opt_str entry_key` (null for a new page), `u8 presentation_hint (0..5)`, `opt_u64 source_node_id`
- `20 (NAVIGATION_ABORTED)` → `u64 tab_id`, `u8 reason (0=superseded,1=stopped,2=nothing to show,3=file,4=failure,5=another website)`
- `21 (RESOURCE)` → `u64 id`, `u64 tab_id`, `u8 part` (`0` = `str url`, `u16 status`, `str type`, `opt_u64 size`, `u64 offset`, `opt_str version`, `bool can_be_kept`, `1` = `bytes`, `2` = the end, `3` = `u8 reason (0=no answer,1=not allowed,2=too large,3=damaged)`), for a file that the client has asked for with `load_resource`: `u64 id`, `u64 node_id`, `u8 kind (0=image,1=font,2=3D model,3=video,4=what a playlist names)`, `str url`, `str accept`, `opt_u64 max_bytes`, `opt_str known_version`, `bool has_range`, and with a range `u64 offset`, `opt_u64 length`
- `22 (ACTIVATED)` → `u64 tab_id`, `u64 node_id`: comes once after each `activate`, when its click is over, whatever comes of it
- `23 (REFRESHED)` → `u64 tab_id`, `u64 node_id`, `bool has_waited`: comes once after each `custom_event` `refresh`, when the page is done with it

### Safety Tip for DAG Inputs in Host Languages
If a host language allows constructing shared-reference DAG `SubtreeNode`s in memory (e.g., 32-level binary DAG tests), run an iterative `seenIDs` check before encoding to `FYRE_WIRE_V2` so duplicate-ID DAGs are rejected in O(N) without exponential expansion (`FYRE-BRIDGE-001`).

---

## 4. Cross-Boundary FFI, Threading & Resource Safety Mandates (`SPEC.md` §4.3 & §8.1)

Every Layer-1 bridge and Layer-2 hook MUST enforce these non-negotiable safety invariants:

1. **Zero Unwind Across FFI / cgo / JNI:**
   - **Rust:** Wrap EVERY `unsafe extern "C"` callback trampoline (`on_event`, `probe_fn`, `dynamic_route_fn`, `input_hook`, `dialog_hook`, `call_hook`, `profile_hook`, `destroy_ctx`) in `std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| ...))`. Never allow a Rust panic to unwind across C ABI frames (process abort + corrupted raw terminals).
   - **Go:** Wrap EVERY `//export` cgo callback trampoline with `defer func() { if r := recover(); r != nil { ... } }()`.
   - **C++ / JNI:** Wrap C++ `extern "C"` trampolines in `try { ... } catch (...)`; clear pending JVM exceptions (`ExceptionCheck` / `ExceptionClear`) in JNI callbacks before returning to Zig.
2. **Zero Blocking I/O or `runBlocking` on UI / Render / Main Threads:**
   - Calls from a page (`SPEC.md` §7.4), `load_resource` and the decoding of images and fonts, and Tier-2 `<head>` lifecycle disk cache I/O MUST execute off the UI/render/Main thread.
   - NEVER call Kotlin `runBlocking` or wait synchronously on a Main/UI dispatcher inside a capability handler (prevents permanent `FILE_PICKER` / `MOTION` deadlocks and 60/120 fps frame hitches).
3. **Handle Lifetime Read/Write Guards (UAF Prevention):**
   - Guard every native FFI/JNI/cgo handle (`crane_mock_host_t*`, `crane_geometry_t*`) with a read/write lifecycle lock (`ReentrantReadWriteLock`, `std::shared_mutex`, `sync.RWMutex`, `RwLock`): API calls hold a shared/read lock and check liveness; `destroy()` / `Close()` acquires an exclusive write lock, zeroes the handle, and only then invokes `crane_mock_host_destroy` / `crane_geometry_destroy`.
4. **GC-Cycle Breakage on `Close()` / `shutdown()`:**
   - Before releasing or destroying a host handle, explicitly clear all installed callbacks (`set_delegate(NULL)`, `set_dialect_capabilities(..., NULL)`) so `destroy_ctx` fires and breaks callback-to-host GC cycles deterministically.
5. **Deterministic GPU, Font & CSS Resource Hygiene:**
   - Pair every GPU texture, GTK `CssProvider` and `ImFontAtlas` rebuild with deterministic eviction/cleanup strictly **outside** locked render passes. A client has no HTTP client of its own: images, fonts, 3D models and videos come from `load_resource`.
   - Enforce `SafeAttributes::sanitizeUrl()` on every `<Link>` click before navigation or external `UriLauncher` dispatch.
