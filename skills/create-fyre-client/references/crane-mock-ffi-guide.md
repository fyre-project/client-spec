# Linking `fyre-project/crane-mock` & `FYRE_WIRE_V1` Codec Guide

All Fyre clients share one compiled Zig 0.16.0 mock Crane engine: **`https://github.com/fyre-project/crane-mock`**.

## 1. Pre-Built Assets (`dist/` & GitHub Releases)

| Host Language / Platform | Asset from `crane-mock/dist/` | How to Link |
| --- | --- | --- |
| **Swift (Apple 5 platforms)** | `dist/apple/CraneMock.xcframework` | SwiftPM `.binaryTarget(name: "CCraneMock", path: "Vendor/CraneMock.xcframework")` |
| **Kotlin / Android + JVM** | `dist/android/jniLibs/{arm64-v8a,x86_64}/libcrane_mock.so` + `dist/jvm/<host>/libcrane_mock.*` | `System.loadLibrary("crane_mock")` on Android; classpath/library-path load on JVM tests (pure-Zig JNI, zero NDK!) |
| **C / C++ (Qt, GTK, WinUI C++)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | CMake `target_link_libraries(... libcrane_mock.a)` + `#include "crane_mock.h"` |
| **Rust (Ratatui, Slint, Iced, GTK-rs)** | `dist/native/<host>/libcrane_mock.a` | `build.rs` `cargo:rustc-link-lib=static=crane_mock` + `extern "C"` |
| **Go (Bubble Tea, Fyne)** | `dist/native/<host>/libcrane_mock.a` + `dist/include/crane_mock.h` | `cgo` `#cgo CFLAGS: -I...` / `#cgo LDFLAGS: ...libcrane_mock.a` |
| **C# (.NET / WinUI 3) / Dart (Flutter)** | Build `.dll`/`.dylib`/`.so` via `zig build dylib -Dtarget=x86_64-windows-gnu -Doptimize=ReleaseSafe -Dstrip=true` | `[DllImport("crane_mock")]` (C#) or `dart:ffi` `DynamicLibrary.open(...)` |

Always include a `scripts/sync-crane-mock.sh` script in your client repo that copies the platform asset from sibling `../crane-mock/dist/` (falling back to downloading the matching release archive from `https://github.com/fyre-project/crane-mock/releases`).

---

## 2. C ABI Surface (`include/crane_mock.h`)

Key conventions:
- **Thread-safe, non-reentrant locking:** Every `crane_mock_host_*` and `crane_geometry_*` call is thread-safe. Embedder callbacks (`on_event`, `dynamic_route_fn`, `probe_fn`, `input_hook`, `dialog_hook`, `profile_hook`, `destroy_ctx`) are ALWAYS invoked **after** internal locks are released, in strict FIFO order.
- **Memory ownership:**
  - `crane_bytes_t` passed to callbacks is **borrowed** for the callback duration only — decode or copy immediately.
  - `crane_owned_bytes_t` returned by `crane_*` MUST be freed with `crane_bytes_free(bytes)`.
  - Dynamic route callbacks returning owned UTF-8 VML to Zig MUST allocate with `crane_alloc_bytes(len)`.
- **Core exported groups (78 C symbols):**
  - Stateless VML/VSS/Accept: `crane_vml_parse_ex`, `crane_vml_serialize`, `crane_vss_strip_comments`, `crane_vss_resolve_url_ex`, `crane_vss_parse`, `crane_vss_parse_inline_style`, `crane_vss_resolve`, `crane_accept_parse_detailed`, `crane_accept_format`, `crane_wire_to_json`.
  - Geometry: `crane_geometry_{create,destroy,reset,update_node,update_scroll,remove_node,update_viewport,get_viewport,hit_test,get_layout_box,is_rendered,get_scroll,get_rendered_text,tracked_count}`.
  - Mock Host (`mode = 0` LocalVML, `mode = 1` Programmatic): `crane_mock_host_{create,destroy,set_delegate,start,shutdown,register_route,register_dynamic_route,register_failing_route,register_stylesheet,register_failing_stylesheet,unregister_stylesheet,set_input_hook,set_dialog_hook,set_profile_hook,create_tab,close_tab,navigate,reload,go_history,request_resync,dispatch_input,respond_dialog,load_vml_ex,allocate_node_ids,emit_ops,emit_commit,emit_navigation,emit_navigation_failure,emit_dialog,emit_console,emit_font_face,simulate_connection_state,set_client_profile,set_dialect_capabilities,set_simulated_offline,is_simulated_offline,set_network_reachability,set_visibility,set_viewport,set_css_env,set_preferences,notify_layout_updated,notify_memory_pressure,flush_storage,register_capability_id,unregister_capability_id,query}`.

---

## 3. `FYRE_WIRE_V1` Binary Wire Specification

All integers and IEEE-754 floats are **little-endian**. Zero external dependencies required.

### Primitives
- `u8`, `bool` (`0`/`1`), `u16`, `u32`, `i32`, `u64`, `i64`, `f64` (IEEE-754 bits)
- `str`: `u32 len` + `len` UTF-8 bytes
- `opt_<T>`: `u8 present` (`0` = absent, `1` = `<T>`)
- `str_list`: `u32 count` + `count * str`
- `kv_list`: `u32 count` + `count * (str key, str value)`

### `ControlState` (`tag: u8`)
| Tag | Variant | Fields |
| --- | --- | --- |
| `0` | `none` | — |
| `1` | `text` | `str value`, `opt_i32 selection_start`, `opt_i32 selection_end` |
| `2` | `checked` | `bool value` |
| `3` | `selection` | `str_list values` |
| `4` | `numeric` | `f64 value`, `opt_f64 min`, `opt_f64 max`, `opt_f64 step` |
| `5` | `date` | `str iso8601` |
| `6` | `multi_date` | `str_list iso8601_values` |
| `7` | `color` | `str css_value` |

### `SubtreeNode` (Iterative Pre-Order — Zero Recursion!)
Each node is written in pre-order:
`u64 id` · `u8 kind` (`0=document,1=element,2=text,3=comment,4=documentType,5=documentFragment,6=template`) · `str tag_name` · `str text_value` · `kv_list attributes` · `ControlState control_state` · `u32 interaction_states` · `opt_str_list resolved_style_statements` · `u32 child_count`, followed immediately by `child_count` child subtrees in pre-order.

Always encode and decode `SubtreeNode` using an explicit heap stack so 2,000-deep trees never trigger stack overflow!

### `RenderCommit`
`u32 magic` (`0x46595201`) · `u64 tab_id` · `u64 sequence` · `u64 timestamp_ns` · `str_list style_table` · `u32 op_count` · `RenderOp[op_count]`

### `RenderOp` (`tag: u8`)
`0=reset_document(SubtreeNode)` · `1=insert_subtree(u64 parent, opt_u64 prev_sib, SubtreeNode)` · `2=remove_node(u64)` · `3=set_attribute(u64, str, str)` · `4=remove_attribute(u64, str)` · `5=set_text(u64, str)` · `6=set_control_state(u64, ControlState)` · `7=set_focus(opt_u64)` · `8=set_interaction_states(u64, u32)` · `9=scroll_to(u64, f64 x, f64 y, bool anim)` · `10=scroll_into_view(u64, u8 anchor, bool anim)` · `11=set_resolved_styles(u64, opt_str_list)` · `12=set_interned_styles(u64, u32 count, u32[count])`.

### Event Payloads (`crane_mock_event_kind`)
- `1 (RENDER_COMMIT)` → `RenderCommit`
- `2 (NAVIGATION)` → `u64 tab_id`, `u8 kind`, `str url`, `opt_str title`, `i32 entry_index`, `str entry_key`, `u8 presentation_hint`
- `3 (DIALOG_REQUEST)` → `u64 id`, `u64 tab_id`, `u8 kind` (`0=alert,1=confirm,2=prompt`), `str message`, `str default_text`
- `4 (CONSOLE)` → `u8 level` (`0=debug..4=error`), `str message`
- `5 (NAVIGATION_FAILURE)` → `u64 tab_id`, `str url`, `str message`, `opt_i32 status_code`, `bool is_offline`
- `6 (CONNECTION_STATE)` → `u8 tag` (`0=launch,1=connecting,2=connected,3=disconnected(opt_str),4=error(NavigationFailure)`)
- `7 (FONT_FACE)` → `str family`, `opt_str source_url`, `u16 weight`, `u8 style`, `u8 display`, `opt_str data`, `opt_str file_extension`

### Safety Tip for DAG Inputs in Host Languages
If a host language allows constructing shared-reference DAG `SubtreeNode`s in memory (e.g., 32-level binary DAG tests), run an iterative `seenIDs` check before encoding to `FYRE_WIRE_V1` so duplicate-ID DAGs are rejected in O(1) without exponential expansion.
