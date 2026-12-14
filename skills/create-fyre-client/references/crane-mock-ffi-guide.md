# Linking `fyre-project/crane-mock` (`v0.2.0`) & `FYRE_WIRE_V1` Codec Guide

All Fyre clients share one compiled Zig 0.16.0 mock Crane engine: **`https://github.com/fyre-project/crane-mock`** (`v0.2.0`, aligned with **[`SPEC.md` v1.1.0](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)** §3–§4 & §8).

## 1. Pre-Built Assets (`dist/` & GitHub Releases)

| Host Language / Platform | Asset from `crane-mock/dist/` | How to Link |
| --- | --- | --- |
| **Swift (Apple 5 platforms)** | `dist/apple/CraneMock.xcframework` | SwiftPM `.binaryTarget(name: "CCraneMock", path: "Vendor/CraneMock.xcframework")` |
| **Kotlin / Android + JVM** | `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/<host>/libcrane_mock.*` | `System.loadLibrary("crane_mock")` on Android; classpath/library-path load on JVM tests (pure-Zig JNI, 76 exports, zero NDK!) |
| **C / C++ (Qt, GTK, WinUI C++)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | CMake `target_link_libraries(... libcrane_mock.a)` + `#include "crane_mock.h"` |
| **Rust (Ratatui, Slint, Iced, GTK-rs)** | `dist/native/<host>/libcrane_mock.a` | `build.rs` `cargo:rustc-link-lib=static=crane_mock` + `extern "C"` |
| **Go (Bubble Tea, Fyne)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | `cgo` `#cgo CFLAGS: -I...` / `#cgo LDFLAGS: ...libcrane_mock.a` |
| **C# (.NET / WinUI 3) / Dart (Flutter)** | Build `.dll`/`.dylib`/`.so` via `zig build dylib -Dtarget=x86_64-windows-gnu -Doptimize=ReleaseSafe -Dstrip=true` | `[DllImport("crane_mock")]` (C#) or `dart:ffi` `DynamicLibrary.open(...)` |

Always ship a `scripts/sync-crane-mock.sh` script copying the platform asset from sibling `../crane-mock/dist/` (falling back to downloading the matching release archive from `https://github.com/fyre-project/crane-mock/releases`).

---

## 2. C ABI & JNI Surface (`include/crane_mock.h` — `v0.2.0`)

Key invariants:
- **Thread-safe, non-reentrant locking:** Every `crane_mock_host_*` and `crane_geometry_*` call is thread-safe. Embedder callbacks (`on_event`, `dynamic_route_fn`, `probe_fn`, `capability_invoke_fn`, `native_function_fn`, `input_hook`, `dialog_hook`, `profile_hook`, `destroy_ctx`) are ALWAYS invoked **after** internal locks are released, in strict FIFO order.
- **Memory ownership:**
  - `crane_bytes_t` passed into callbacks is **borrowed** for the callback duration only — decode or copy immediately.
  - `crane_owned_bytes_t` returned by `crane_*` MUST be freed with `crane_bytes_free(bytes)`.
  - Embedder callbacks returning owned UTF-8 bytes (`dynamic_route_fn`, `capability_invoke_fn`, `native_function_fn`) MUST allocate with `crane_alloc_bytes(len)`.
- **Exported symbol groups (`85` C ABI exports · `76` JNI exports):**
  - **Stateless VML / VSS / Accept / Wire:** `crane_bytes_free`, `crane_alloc_bytes`, `crane_mock_version`, `crane_vml_parse`, `crane_vml_parse_ex`, `crane_vml_serialize`, `crane_vss_strip_comments`, `crane_vss_resolve_url`, `crane_vss_resolve_url_ex`, `crane_vss_parse`, `crane_vss_parse_inline_style`, `crane_vss_resolve`, `crane_accept_parse`, `crane_accept_parse_detailed`, `crane_accept_format`, `crane_wire_to_json` (`kind = 1..6`, including `CRANE_WIRE_KIND_DIALECT_MANIFEST = 6`).
  - **Geometry (`crane_geometry_*`):** `create`, `destroy`, `reset`, `update_node`, `update_scroll`, `remove_node`, `update_viewport`, `get_viewport`, `hit_test`, `get_layout_box`, `is_rendered`, `get_scroll`, `get_rendered_text`, `tracked_count`.
  - **Mock Host (`mode = 0` LocalVML, `mode = 1` Programmatic):**
    - Core lifecycle & routes: `create`, `destroy`, `set_delegate`, `start`, `shutdown`, `register_route`, `register_dynamic_route`, `register_failing_route`, `register_stylesheet`, `register_failing_stylesheet`, `unregister_stylesheet`.
    - **Boot-time & dynamic Custom Element Manifest (`v0.2.0`):** `crane_mock_host_register_dialect_manifest` (JNI: `nativeHostRegisterDialectManifest`).
    - **Capability & Native Function Hooks (`v0.2.0`):** `set_capability_hook`, `invoke_capability`, `set_native_function_hook`, `invoke_native_function`, `register_capability_id`, `unregister_capability_id` (JNI: `nativeHostSetCapabilityHook`, `nativeHostInvokeCapability`, `nativeHostSetNativeFunctionHook`, `nativeHostInvokeNativeFunction`).
    - **DevTools / MCP Lifecycle (`v0.2.0`):** `crane_mock_host_start_devtools`, `crane_mock_host_stop_devtools` (JNI: `nativeHostStartDevtools`, `nativeHostStopDevtools`).
    - Tabs, input, dialogs, emissions & environment: `set_input_hook`, `set_dialog_hook`, `set_profile_hook`, `create_tab`, `close_tab`, `navigate`, `reload`, `go_history`, `request_resync`, `dispatch_input`, `respond_dialog`, `load_vml`, `load_vml_ex`, `allocate_node_ids`, `emit_ops`, `emit_commit`, `emit_navigation`, `emit_navigation_failure`, `emit_dialog`, `emit_console`, `emit_font_face`, `simulate_connection_state`, `set_client_profile`, `set_dialect_capabilities`, `set_simulated_offline`, `is_simulated_offline`, `set_network_reachability`, `set_visibility`, `set_viewport`, `set_css_env`, `set_preferences`, `notify_layout_updated`, `notify_memory_pressure`, `flush_storage`, `query` (`1..15`, including `CRANE_QUERY_DIALECT_MANIFEST = 14` and `CRANE_QUERY_DEVTOOLS_INFO = 15`).

---

## 3. `FYRE_WIRE_V1` Binary Wire Specification

All integers and IEEE-754 floats are **little-endian**. Zero external serialization dependencies. Decoder caps: `MAX_TREE_NODES = 500,000`, `MAX_LIST_ITEMS = 500,000`, `MAX_STRING_BYTES = 32 MiB`.

### Primitives
- `u8`, `bool` (`0`/`1`), `u16`, `u32`, `i32`, `u64`, `i64`, `f64` (IEEE-754 bits)
- `str`: `u32 len` + `len` UTF-8 bytes
- `opt_<T>`: `u8 present` (`0` = absent, `1` = `<T>`)
- `str_list`: `u32 count` + `count * str`
- `kv_list`: `u32 count` + `count * (str key, str value)`

### `ControlState` & `ControlStateSchema` (`tag: u8`)
| Tag | Variant | `ControlState` Fields |
| --- | --- | --- |
| `0` | `none` | — |
| `1` | `text` | `str value`, `opt_i32 selection_start`, `opt_i32 selection_end` |
| `2` | `checked` | `bool value` |
| `3` | `selection` | `str_list values` |
| `4` | `numeric` | `f64 value`, `opt_f64 min`, `opt_f64 max`, `opt_f64 step` |
| `5` | `date` | `str iso8601` |
| `6` | `multi_date` | `str_list iso8601_values` |
| `7` | `color` | `str css_value` |

### `DialectManifest` & `ElementDefinitionSpec` (`v0.2.0` — `SPEC.md` §3.4)
- **`DialectManifest`:**
  `u32 magic` (`0x46595201`) · `str dialect` · `str content_type` · `str vss_media_type` · `u32 element_count` · `ElementDefinitionSpec[element_count]` · `str_list modifiers` · `str_list native_functions` · `str_list capability_ids`
- **`ElementDefinitionSpec`:**
  `str tag_name` · `str_list observed_attributes` · `bool form_associated` · `u8 control_state_schema` (`0..7`) · `str default_aria_role` · `str_list template_slots` · `bool context_specific_modifiers` · `str_list js_properties` · `str_list js_methods` · `str_list dispatched_events`
- **Status codes on `register_dialect_manifest`:** `CRANE_MOCK_ERR_PARSE_FAILED (4)` for corrupt wire/bad magic/invalid schema tag; `CRANE_MOCK_ERR_INVALID_ARGUMENT (1)` for empty/control-char `dialect`, invalid `tag_name`, or any of the 8 exact lowercase reserved envelope tags (`vml`, `head`, `body`, `script`, `style`, `link`, `title`, `meta` — PascalCase `<Link>` and `<Title>` MUST pass!).
- **1:1 Manifest & `@supports` Truth (`SPEC.md` §3.4 & §6.4):** Every element in `DialectManifest.elements` and every modifier in `DialectManifest.modifiers` (or returning `true` from `crane_supports_probe_fn`) MUST genuinely render/apply on the native toolkit (zero unimplemented stubs, zero C++↔QML / parser↔renderer key drift, zero ghost modifiers). Every ID in `capability_ids` MUST use the exact canonical dot-separated form (`fyre.clipboard`, `fyre.filePicker`, `fyre.share`, `fyre.haptics`, `fyre.geolocation`, `fyre.motion`, `fyre.notifications` — forbidding `file_picker` / `file-picker` drift) and connect to live OS/terminal I/O in production apps.

### `DevToolsOptions` & `DevToolsInfo` (`v0.2.0` — `SPEC.md` §11.3)
- **`DevToolsOptions`:** `bool enabled` · `str host` · `u16 port` · `bool enable_mcp` · `u16 mcp_port`
- **`DevToolsInfo`:** `bool active` · `str inspector_url` · `str frontend_url` · `str mcp_url` · `u16 port`

### `SubtreeNode` (Iterative Pre-Order — Zero Recursion!)
`u64 id` · `u8 kind` (`0=document,1=element,2=text,3=comment,4=documentType,5=documentFragment,6=template`) · `str tag_name` · `str text_value` · `kv_list attributes` · `ControlState control_state` · `u32 interaction_states` · `opt_str_list resolved_style_statements` · `u32 child_count`, followed by `child_count` child subtrees in pre-order.

Always encode and decode `SubtreeNode` using an explicit heap stack so **2,000-deep trees** never overflow the call stack!

### `RenderCommit` & `RenderOp` (`tag: u8`)
- **`RenderCommit`:** `u32 magic` (`0x46595201`) · `u64 tab_id` · `u64 sequence` · `u64 timestamp_ns` · `str_list style_table` · `u32 op_count` · `RenderOp[op_count]`
- **`RenderOp` (`0..12`):** `0=reset_document(SubtreeNode)` · `1=insert_subtree(u64 parent, opt_u64 prev_sib, SubtreeNode)` · `2=remove_node(u64)` · `3=set_attribute(u64, str, str)` · `4=remove_attribute(u64, str)` · `5=set_text(u64, str)` · `6=set_control_state(u64, ControlState)` · `7=set_focus(opt_u64)` · `8=set_interaction_states(u64, u32)` · `9=scroll_to(u64, f64 x, f64 y, bool anim)` · `10=scroll_into_view(u64, u8 anchor, bool anim)` · `11=set_resolved_styles(u64, opt_str_list)` · `12=set_interned_styles(u64, u32 count, u32[count])`.

### `InputEvent` (`tag: u8`)
`0=activate(u64)` · `1=edit_control(u64, ControlState)` · `2=key(opt_u64, str key, str code, bool is_down, u32 mods)` · `3=ime(u64, u8 phase, str text)` · `4=focus(opt_u64)` · `5=hover(u64, bool)` · `6=custom_event(u64, str name, opt_str detail_json)` · `7=attribute_mutation(u64, str name, opt_str value, str event_name, opt_str detail_json)`.

### Event Payloads (`crane_mock_event_kind` `1..7`)
- `1 (RENDER_COMMIT)` → `RenderCommit`
- `2 (NAVIGATION)` → `u64 tab_id`, `u8 kind (0..3)`, `str url`, `opt_str title`, `i32 entry_index`, `str entry_key`, `u8 presentation_hint (0..5)`
- `3 (DIALOG_REQUEST)` → `u64 id`, `u64 tab_id`, `u8 kind (0=alert,1=confirm,2=prompt)`, `str message`, `str default_text`
- `4 (CONSOLE)` → `u8 level (0=debug..4=error)`, `str message`
- `5 (NAVIGATION_FAILURE)` → `u64 tab_id`, `str url`, `str message`, `opt_i32 status_code`, `bool is_offline`
- `6 (CONNECTION_STATE)` → `u8 tag (0=launch,1=connecting,2=connected,3=disconnected(opt_str),4=error(NavigationFailure))`
- `7 (FONT_FACE)` → `str family`, `opt_str source_url`, `u16 weight`, `u8 style`, `u8 display`, `opt_str data`, `opt_str file_extension`

### Safety Tip for DAG Inputs in Host Languages
If a host language allows constructing shared-reference DAG `SubtreeNode`s in memory (e.g., 32-level binary DAG tests), run an iterative `seenIDs` check before encoding to `FYRE_WIRE_V1` so duplicate-ID DAGs are rejected in O(N) without exponential expansion (`FYRE-BRIDGE-001`).

---

## 4. Cross-Boundary FFI, Threading & Resource Safety Mandates (`SPEC.md` §4.3 & §8.1)

Every Layer-1 bridge and Layer-2 hook MUST enforce these non-negotiable safety invariants:

1. **Zero Unwind Across FFI / cgo / JNI:**
   - **Rust:** Wrap EVERY `unsafe extern "C"` callback trampoline (`on_event`, `probe_fn`, `dynamic_route_fn`, `capability_invoke_fn`, `native_function_fn`, `input_hook`, `dialog_hook`, `profile_hook`, `destroy_ctx`) in `std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| ...))`. Never allow a Rust panic to unwind across C ABI frames (process abort + corrupted raw terminals).
   - **Go:** Wrap EVERY `//export` cgo callback trampoline with `defer func() { if r := recover(); r != nil { ... } }()`.
   - **C++ / JNI:** Wrap C++ `extern "C"` trampolines in `try { ... } catch (...)`; clear pending JVM exceptions (`ExceptionCheck` / `ExceptionClear`) in JNI callbacks before returning to Zig.
2. **Zero Blocking I/O or `runBlocking` on UI / Render / Main Threads:**
   - Capability invoke hooks (`crane_capability_invoke_fn`), HTTP/disk image & font fetches, and Tier-2 `<head>` lifecycle disk cache I/O MUST execute off the UI/render/Main thread.
   - NEVER call Kotlin `runBlocking` or wait synchronously on a Main/UI dispatcher inside a capability hook (prevents permanent `FILE_PICKER` / `MOTION` deadlocks and 60/120 fps frame hitches).
3. **Handle Lifetime Read/Write Guards (UAF Prevention):**
   - Guard every native FFI/JNI/cgo handle (`crane_mock_host_t*`, `crane_geometry_t*`) with a read/write lifecycle lock (`ReentrantReadWriteLock`, `std::shared_mutex`, `sync.RWMutex`, `RwLock`): API calls hold a shared/read lock and check liveness; `destroy()` / `Close()` acquires an exclusive write lock, zeroes the handle, and only then invokes `crane_mock_host_destroy` / `crane_geometry_destroy`.
4. **GC-Cycle Breakage on `Close()` / `shutdown()`:**
   - Before releasing or destroying a host handle, explicitly clear all installed callbacks (`set_delegate(NULL)`, `set_capability_hook(NULL)`, `set_native_function_hook(NULL)`, `set_dialect_capabilities(..., NULL)`) so `destroy_ctx` fires and breaks callback-to-host GC cycles deterministically.
5. **Deterministic GPU, Font, CSS & HTTP Resource Hygiene:**
   - Pair every GPU texture, GTK `CssProvider`, `ImFontAtlas` rebuild, and HTTP session with deterministic eviction/cleanup strictly **outside** locked render passes, and reuse shared HTTP clients (never leaking a new `URLSession` per request).
   - Enforce `SafeAttributes::sanitizeUrl()` on every `<Link>` click before navigation or external `UriLauncher` dispatch.
