# Renderer Module (`engine/renderer/`) — Implemented Slice

This document describes the pure-logic renderer slice implemented under `engine/renderer/`.
Design background and the full target contract live in `docs/proposals/renderer_contract.md`
and `docs/contracts/m0_spike_contract.md` §6.

## Package layout

| Directory | Package | Status | Depends on |
|---|---|---|---|
| `engine/renderer/api/` | `render_api` | Implemented (pure Blood, VM-testable) | `core`, `math` |
| `engine/renderer/common/` | `render_common` | Deferred (BE-051+) | `core`, `math`, `render_api` |
| `engine/renderer/2d/` | `render_2d` | Deferred (BE-052+) | `core`, `math`, `render_api`, `render_common` |
| `engine/renderer/3d/` | `render_3d` | Deferred (BE-053+) | `core`, `math`, `render_api`, `render_common` |
| `engine/renderer/sdl_gpu/` | `render_sdlgpu` | Blocked (BE-006/BE-055: SDL3 not available) | `platform`, `core`, `math`, `render_api`, `render_common` |

`render_api` contains no SDL/native/platform types and no raw pointers.

## `render_api` overview

Files:

- `package.blood` — package manifest.
- `types.blood` — typed handles and descriptors, diagnostics, recorded-frame types.
- `table.blood` — index+generation resource table shared by every resource kind.
- `null_renderer.blood` — `Backend` trait, `Device`, `Surface`, `Frame`, `NullRenderer`, resources, recorded-frame accessors.
- `render_api_tests.blood` — VM tests (`render.*`).

### Handles (BE-050)

Resource handles are `core.Handle<T>` with `render_api` tag types: `BufferTag`, `TextureTag`,
`SamplerTag`, `ShaderTag`, `PipelineTag`. A handle is valid only while its slot is in range,
alive, and has the same generation; destroying a slot bumps its generation, so stale handles
never resolve after slot reuse. Mixing handle kinds is a compile error.

### Backend abstraction

`pub trait Backend` exposes `backend_label`, `is_headless` and `backend_stats`.
`Device` implements it for the null backend; future backends implement the same trait.
`pub fn backend_label<B: Backend>(b: B) -> str` is a generic helper. No `dyn`/reflection.

### Creation and lifecycle

- `NullRenderer.create_device(DeviceDesc { debug_name }) -> Device` (infallible, no GPU/OS/display/audio use).
- `NullRenderer.create_surface(mut d, width, height, SurfaceDesc { present_mode }) -> Surface fails { core.Error }`
  — one surface per device (`INVALID_STATE` on a second attach); zero dimensions fail
  `INVALID_ARGUMENT`; `PresentMode` is `Vsync` (default) or `Immediate`.
- `Device.info(d)` (`backend = "null"`, `adapter_name = "null"`, `swapchain_format` empty until a surface is attached), `Device.is_device_lost(d)` (always `false`), `Device.wait_idle(mut d)` (no-op), `Device.stats(d)`.
- `Device.destroy(move d) -> RenderStats` — releases all tables and returns final stats; `leaked_resources` is the count of user resources still live at destroy time.
- `Surface.width/height/present_mode/is_minimized`, `Surface.notify_resized(mut s, mut d, w, h)` (zero in either dimension = minimized), `Surface.detach(s, mut d)`.

### Frame lifecycle

`Surface.begin_frame(s, mut d) -> Option<Frame> fails { core.Error }`:

- `Some(frame)` — begins a frame (`frames_begun` increments).
- `None` — window minimized/zero size: non-fatal skipped frame (`frames_skipped` increments); no encode or present.
- `INVALID_STATE` — no attached surface, a frame is already active, or a submitted frame is awaiting `present`.

`Frame` is a move-only token (not `Copy`). Frame operations validate against the device and take
`mut d: Device`:

- `begin_pass(mut f, mut d, RenderPassDesc)` / `end_pass(mut f, mut d)` — one pass open at a time; viewport must be non-zero and inside the frame (`INVALID_ARGUMENT`, field `viewport`); pass counts increment at `begin_pass`.
- `bind_pipeline(mut f, mut d, pipeline)` — requires an open pass and a live pipeline handle.
- `bind_vertex_buffer(mut f, mut d, slot, buffer, offset)` — slot 0 only; live buffer handle.
- `bind_index_buffer(mut f, mut d, buffer, offset)` — live buffer handle.
- `draw(mut f, mut d, vertex_count, instance_count)` — requires open pass, bound pipeline, bound vertex buffer; zero counts fail `INVALID_ARGUMENT`.
- `draw_indexed(mut f, mut d, index_count, instance_count)` — additionally requires a bound index buffer.
- `submit(move f, mut d)` — consumes the frame; fails `INVALID_STATE` if no frame is active or a pass is still open. A failed submit aborts the frame so the device can begin a fresh one.
- `Surface.present(s, mut d)` — requires a submitted frame (`INVALID_STATE` otherwise); increments `frames_presented`.

Bindings (pipeline, vertex/index buffer) are reset when a pass opens or closes.

### Resources (BE-056)

Creation/destruction on the device (all fail `INVALID_STATE` while a frame is active; a failed
creation never allocates a slot):

- `create_buffer(BufferDesc { size, usage: BufferUsage { vertex, index }, debug_name })` — zero `size` or empty usage fail `INVALID_ARGUMENT`; `destroy_buffer`.
- `create_texture(TextureDesc { width, height, format, sampled, debug_name })` — zero `width`/`height` and depth formats (`D24UnormS8`, `D32Float`) fail `INVALID_ARGUMENT`; `destroy_texture`.
- `create_sampler(SamplerDesc { min_filter, mag_filter, wrap_u, wrap_v })` (`Linear`/`ClampToEdge` defaults); `destroy_sampler`.
- `create_shader(ShaderDesc { stage, entry_point, code, debug_name })` — descriptor shape only: non-empty `entry_point` and `code` (`INVALID_ARGUMENT`); `destroy_shader`.
- `create_pipeline(PipelineDesc { vertex_shader, fragment_shader, vertex_layout, topology, cull, depth_test, depth_write, depth_compare, blend, debug_name })` — validates both shader handles (`INVALID_HANDLE`), non-zero `vertex_layout.stride`, and attributes within the stride (`INVALID_ARGUMENT`); `destroy_pipeline`.

Handle errors: every destroy/use of an out-of-range slot, dead slot, stale generation or
double-destroyed handle fails `INVALID_HANDLE` (field `handle`), increments
`validation_errors`, and never mutates state.

### Diagnostics and recorded frames (BE-018)

`Device.stats(d) -> RenderStats` (deterministic, cheap):

`frames_begun`, `frames_submitted`, `frames_presented`, `frames_skipped`, `passes`, `draws`,
`vertices`, `indices`, per-kind `ResourceCounts { live, created, destroyed }` for buffers,
textures, samplers, shaders and pipelines, `validation_errors`, `leaked_resources` (set by
`Device.destroy`).

`draws`, `vertices` and `indices` are counted at `submit` from the recorded draws
(`vertices` = `vertex_count * instance_count` for non-indexed draws, `indices` =
`index_count * instance_count` for indexed draws). `validation_errors` counts every rejected
handle, descriptor or state-machine attempt.

Recorded-frame accessors on `Device` (frames are appended at `submit`):

- `frame_count(d) -> u64`
- `frame_width(d, frame) -> Option<u32>`, `frame_height(d, frame) -> Option<u32>`
- `frame_pass_count(d, frame) -> u32`, `frame_draw_count(d, frame) -> u32`
- `frame_pass(d, frame, pass) -> Option<PassRecord>` — `clear_color`, `depth_test`, `viewport`, `first_draw`, `draw_count`
- `frame_draw(d, frame, draw) -> Option<DrawRecord>` — `pipeline`, `vertex_buffer`, `vertex_offset`, `index_buffer`, `index_offset`, `indexed`, `vertex_count`, `index_count`, `instance_count`

`PassRecord.first_draw`/`draw_count` index into the frame's flat draw list (`frame_draw`).
Out-of-range frame/pass/draw indices return `None` (or `0` for counts).

## Known limitations / deferred pieces

- SDL_GPU backend, window surface attach and real GPU resources: blocked until SDL3/native
  toolchain exist (BE-006, BE-055, `render_sdlgpu`).
- `Device.write_buffer` / `Device.write_texture` uploads and per-buffer/texture payload sizes:
  deferred (BE-051+).
- `Frame.push_uniform_data`, `Frame.bind_texture`, `Frame.clear_color` as a separate command
  (pass clear color is recorded via `RenderPassDesc.clear_color`), depth-target handling and
  viewport/scissor state beyond recording: deferred (BE-051+).
- Index element type (`U16`/`U32`), texture binding slots, shader stage/handle correspondence
  and shader blob validation beyond non-empty checks: deferred (BE-051+).
- 2D/3D camera math, batching, render graph, multi-frame-in-flight, offscreen targets and
  lighting: deferred (BE-052/BE-053/BE-060+).
- A failed `submit` with an open pass aborts the frame (the frame token is consumed); the
  device is immediately reusable. A failed `begin_frame` does not consume anything.
- `Surface` and `RenderPassDesc` are `Copy`; pending frames are still protected by the device
  state machine, not by handle copies.
