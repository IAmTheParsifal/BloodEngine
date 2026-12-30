# Renderer Module (`engine/renderer/`) — Implemented Slice

This document describes the pure-logic renderer slice implemented under `engine/renderer/`.
Design background and the full target contract live in `docs/proposals/renderer_contract.md`
and `docs/contracts/m0_spike_contract.md` §6.

## Package layout

| Directory | Package | Status | Depends on |
|---|---|---|---|
| `engine/renderer/api/` | `render_api` | Implemented (pure Blood, VM-testable) | `core`, `math` |
| `engine/renderer/common/` | `render_common` | Deferred (BE-051+) | `core`, `math`, `render_api` |
| `engine/renderer/2d/` | `render_2d` | Camera math implemented (BE-060); sprites/batching deferred (BE-061+) | `core`, `math` |
| `engine/renderer/3d/` | `render_3d` | Perspective camera math implemented (BE-070); mesh path deferred (BE-071+) | `core`, `math` |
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

- `begin_pass(mut f, mut d, RenderPassDesc)` / `end_pass(mut f, mut d)` — one pass open at a time; viewport must be non-zero and inside the frame (`INVALID_ARGUMENT`, field `viewport`); pass counts increment at `begin_pass`. `RenderPassDesc.clear_color` / `depth_test` / `clear_depth` are the only clear mechanism in this slice: there is no separate mid-pass `clear_color` command (clearing happens at pass open; recorded in `PassRecord.clear_color`).
- `bind_pipeline(mut f, mut d, pipeline)` — requires an open pass and a live pipeline handle.
- `bind_vertex_buffer(mut f, mut d, slot, buffer, offset)` — slot 0 only; live buffer handle.
- `bind_index_buffer(mut f, mut d, buffer, offset, index_type: IndexType)` — live index buffer handle plus element width (`IndexType.U16` or `IndexType.U32`); recorded in indexed draws.
- `bind_texture(mut f, mut d, stage: ShaderStage, slot: u32, texture, sampler)` — requires an open pass, `slot < MAX_TEXTURE_SLOTS` (8) per stage and live texture + sampler handles; recorded in the pass binding list, and the most recent binding is snapshotted into each subsequent draw.
- `push_uniform_data(mut f, mut d, stage: ShaderStage, slot: u32, data: [u8])` — requires an open pass, `slot < MAX_UNIFORM_SLOTS` (4) per stage, non-empty data and `data.len() <= MAX_PUSH_UNIFORM_BYTES` (128 bytes); bytes are appended to the frame's uniform payload and recorded in the pass uniform list.
- `draw(mut f, mut d, vertex_count, instance_count)` — requires open pass, bound pipeline, bound vertex buffer; zero counts fail `INVALID_ARGUMENT`.
- `draw_indexed(mut f, mut d, index_count, instance_count)` — additionally requires a bound index buffer; records `index_type`.
- `submit(move f, mut d)` — consumes the frame; fails `INVALID_STATE` if no frame is active or a pass is still open. A failed submit aborts the frame so the device can begin a fresh one; counters for draws, vertices, indices, uniform pushes/bytes and texture binds only advance on a successful submit.
- `Surface.present(s, mut d)` — requires a submitted frame (`INVALID_STATE` otherwise); increments `frames_presented`.

Bindings (pipeline, vertex/index buffer, index type, texture/sampler snapshot) are reset when a pass opens or closes; uniform pushes and texture binding records accumulate per frame and are partitioned per pass by `PassRecord.first_uniform`/`uniform_count` and `PassRecord.first_texture`/`texture_count`.

### Resources (BE-056/BE-052/BE-053)

Creation/destruction/upload on the device (all fail `INVALID_STATE` while a frame is active and
`INVALID_HANDLE` with field `handle` for stale, destroyed or out-of-range handles; a failed
call never allocates a slot or mutates counters/metadata):

- `create_buffer(BufferDesc { size, usage: BufferUsage { vertex, index }, debug_name })` — zero `size` or empty usage fail `INVALID_ARGUMENT`; stores slot metadata (`size`, `usage`) and upload counters; `destroy_buffer`.
- `buffer_info(mut d, handle) -> Option<BufferInfo>` — live-slot payload metadata and counters: `BufferInfo { size, usage, writes, bytes_written }`; `None` for invalid/stale/out-of-range handles. Slot reuse resets the metadata.
- `write_buffer(mut d, buffer, offset: u64, data: [u8])` — uploads bytes inside the recorded size: `offset <= size`, non-empty data, `data.len() <= size - offset`. Rejects out-of-range offset with `INVALID_ARGUMENT` field `offset`, empty/over-long data with field `data`; no partial writes. Increments `buffer_writes`/`buffer_write_bytes` and the slot's `writes`/`bytes_written`.
- `create_texture(TextureDesc { width, height, format, sampled, debug_name })` — zero `width`/`height` and depth formats (`D24UnormS8`, `D32Float`) fail `INVALID_ARGUMENT`; stores slot metadata (`width`, `height`, `format`) and upload counters; `destroy_texture`.
- `texture_info(mut d, handle) -> Option<TextureInfo>` — `TextureInfo { width, height, format, writes, bytes_written }`; `None` for invalid handles. Slot reuse resets the metadata.
- `write_texture(mut d, texture, data: [u8], bytes_per_row: u32)` — full-texture upload: row-major, row 0 is the top image row, `bytes_per_row >= width * 4` for the supported 4-byte-per-pixel formats, and `data.len()` must equal `bytes_per_row * height`. Rejects zero/small stride with `INVALID_ARGUMENT` field `bytes_per_row` and wrong payload length with field `data`. Increments `texture_writes`/`texture_write_bytes` and the slot's `writes`/`bytes_written`.
- `create_sampler(SamplerDesc { min_filter, mag_filter, wrap_u, wrap_v })` (`Linear`/`ClampToEdge` defaults); `destroy_sampler`.
- `create_shader(ShaderDesc { stage, entry_point, code, debug_name })` — descriptor shape only: non-empty `entry_point` and `code` (`INVALID_ARGUMENT`); `destroy_shader`.
- `create_pipeline(PipelineDesc { vertex_shader, fragment_shader, vertex_layout, topology, cull, depth_test, depth_write, depth_compare, blend, debug_name })` — validates both shader handles (`INVALID_HANDLE`), non-zero `vertex_layout.stride`, and attributes within the stride (`INVALID_ARGUMENT`); `destroy_pipeline`.

Uploads write outside an active frame only (accepted single-active-frame rule): `write_buffer`
and `write_texture` fail `INVALID_STATE` while a frame is active. The null backend validates
payload ranges and records counters; it stores no image/vertex bytes (the backend uploads are
deferred to BE-055).

Handle errors: every destroy/use of an out-of-range slot, dead slot, stale generation or
double-destroyed handle fails `INVALID_HANDLE` (field `handle`), increments
`validation_errors`, and never mutates state.

### Diagnostics and recorded frames (BE-018)

`Device.stats(d) -> RenderStats` (deterministic, cheap):

`frames_begun`, `frames_submitted`, `frames_presented`, `frames_skipped`, `passes`, `draws`,
`vertices`, `indices`, `buffer_writes`, `buffer_write_bytes`, `texture_writes`,
`texture_write_bytes`, `uniform_pushes`, `uniform_push_bytes`, `texture_binds`, per-kind
`ResourceCounts { live, created, destroyed }` for buffers, textures, samplers, shaders and
pipelines, `validation_errors`, `leaked_resources` (set by `Device.destroy`).

`draws`, `vertices` and `indices` (`vertices` = `vertex_count * instance_count` for
non-indexed draws, `indices` = `index_count * instance_count` for indexed draws),
`uniform_pushes`, `uniform_push_bytes` and `texture_binds` are counted at `submit` from the
recorded frame, so an aborted frame contributes none of them. `buffer_writes`,
`buffer_write_bytes`, `texture_writes` and `texture_write_bytes` are counted immediately on a
successful upload. `validation_errors` counts every rejected handle, descriptor, range or
state-machine attempt.

Recorded-frame accessors on `Device` (frames are appended at `submit`):

- `frame_count(d) -> u64`
- `frame_width(d, frame) -> Option<u32>`, `frame_height(d, frame) -> Option<u32>`
- `frame_pass_count(d, frame) -> u32`, `frame_draw_count(d, frame) -> u32`, `frame_uniform_count(d, frame) -> u32`, `frame_texture_binding_count(d, frame) -> u32`
- `frame_pass(d, frame, pass) -> Option<PassRecord>` — `clear_color`, `depth_test`, `viewport`, `first_draw`, `draw_count`, `first_uniform`, `uniform_count`, `first_texture`, `texture_count`
- `frame_draw(d, frame, draw) -> Option<DrawRecord>` — `pipeline`, `vertex_buffer`, `vertex_offset`, `index_buffer`, `index_offset`, `index_type: Option<IndexType>`, `texture: Option<Handle<TextureTag>>`, `sampler: Option<Handle<SamplerTag>>`, `indexed`, `vertex_count`, `index_count`, `instance_count`
- `frame_uniform(d, frame, index) -> Option<UniformPushRecord>` — `stage`, `slot`, `offset`, `size` (byte range in the frame uniform payload)
- `frame_uniform_data(d, frame, index) -> Option<Vec<u8>>` — copy of the raw bytes pushed by that uniform push
- `frame_texture_binding(d, frame, index) -> Option<TextureBindingRecord>` — `stage`, `slot`, `texture`, `sampler`

`PassRecord.first_draw`/`draw_count`, `first_uniform`/`uniform_count` and
`first_texture`/`texture_count` index into the frame's flat draw, uniform-push and
texture-binding lists (`frame_draw`, `frame_uniform`, `frame_uniform_data`,
`frame_texture_binding`). `DrawRecord.texture`/`sampler` snapshot the most recently bound
texture/sampler in the pass at draw time (`None` when nothing was bound in that pass).
Out-of-range frame/pass/draw/uniform/binding indices return `None` (or `0` for counts).
`FrameRecord` exposes the same data through `uniform_count`, `uniform`, `uniform_data`,
`binding_count`, `binding`.

## Camera math (`render_2d` / `render_3d`)

Pure value types and functions in `engine/renderer/2d/camera.blood` (package `render_2d`,
BE-060) and `engine/renderer/3d/camera.blood` (package `render_3d`, BE-070). Both packages
depend only on `core` and `math`: no SDL/GPU/platform types, no raw pointers, all angles in
radians, `f32`, column-major `math.Mat4`, column vectors (`v' = M * v`), right-handed +Y up,
camera looks along -Z. Engine clip space: NDC x/y in [-1, 1] with +Y up, depth in [0, 1]
(near -> 0, far -> 1). Backend clip-space conversion (if any) stays in `render_sdlgpu`.

Error approach: every fallible function returns `fails { core.Error }` and rejects invalid
input with `core.ErrorCode.InvalidArgument`, an actionable message, and `context.field`
naming the parameter. Camera parameters are validated by every function (including
`view_matrix`); no function silently clamps or substitutes defaults.

### 2D orthographic camera (`render_2d.Camera2D`, BE-060)

`Camera2D { center: Vec2 = (0, 0), ortho_height: f32 = 10.0, near: f32 = -1.0, far: f32 = 1.0 }`
(`DEFAULT_ORTHO_HEIGHT = 10.0`). `center` is the world point shown at the viewport center;
`ortho_height` is the vertical world span; `near`/`far` are signed distances along the view
direction (-Z) of the near/far depth planes.

For a viewport `w x h` (pixels), `aspect = w / h`, `half_h = ortho_height / 2`,
`half_w = half_h * aspect`:

- View: `T(-center.x, -center.y, 0)`; view coordinates are `(x - center.x, y - center.y, z)`.
- NDC: `x_ndc = (x - center.x) / half_w`, `y_ndc = (y - center.y) / half_h` (+X right, +Y up;
  world origin at viewport center for the default camera).
- Depth: `depth = (-z_view - near) / (far - near)`. `near` maps to 0, `far` maps to 1 and
  depth grows as world z decreases. With the defaults (near = -1, far = 1) the world z = 0
  plane sits at depth 0.5, world z = +1 at 0 and world z = -1 at 1.
- Projection matrix columns: `(1/half_w, 0, 0, 0)`, `(0, 1/half_h, 0, 0)`,
  `(0, 0, -1/(far - near), 0)`, `(0, 0, -near/(far - near), 1)`; `view_projection = P * V`.
- Resize/aspect policy: resizing keeps `ortho_height` (vertical span) fixed; horizontal span
  is `ortho_height * aspect` (`visible_size` returns `(ortho_height * aspect, ortho_height)`).
  The world point `center` stays at the viewport center for any aspect.

Pixel-space boundary (top-left origin, +X right, +Y down, pixels; used only here, never in
world data): `pixels_per_unit = h / ortho_height` (uniform, so aspect never distorts):

- `world_to_screen(c, w, h, world)`: `sx = (world.x - center.x) * ppu + w/2`,
  `sy = h/2 - (world.y - center.y) * ppu`.
- `screen_to_world(c, w, h, screen)`: exact inverse (`world.x = center.x + (sx - w/2) / ppu`,
  `world.y = center.y + (h/2 - sy) / ppu`).
- Consistent with `view_projection` followed by `sx = (ndc.x * 0.5 + 0.5) * w`,
  `sy = (1 - (ndc.y * 0.5 + 0.5)) * h`. Screen positions outside the viewport extrapolate
  without clamping. Asymmetric check (800x600, default camera): world `(0,0) -> (400,300)`,
  `(1,0) -> (460,300)`, `(0,1) -> (400,240)`, `(-3,-2) -> (220,420)`.

API:
- `Camera2D.view_matrix(c) -> Mat4`
- `Camera2D.projection_matrix(c, viewport_width, viewport_height) -> Mat4`
- `Camera2D.view_projection(c, viewport_width, viewport_height) -> Mat4`
- `Camera2D.visible_size(c, viewport_width, viewport_height) -> Vec2`
- `Camera2D.world_to_ndc(c, viewport_width, viewport_height, world: Vec2) -> Vec3` (x/y NDC, z depth in [0, 1])
- `Camera2D.world_to_screen(c, viewport_width, viewport_height, world: Vec2) -> Vec2`
- `Camera2D.screen_to_world(c, viewport_width, viewport_height, screen: Vec2) -> Vec2`

Invalid inputs (all `INVALID_ARGUMENT`): `center` non-finite (field `center`);
`ortho_height` non-finite or <= 0 (`ortho_height`); `near` non-finite (`near`); `far`
non-finite or `far <= near` (`far`); viewport width/height zero (`viewport_width`,
`viewport_height`); non-finite world/screen coordinates (`world`, `screen`).

### 3D perspective camera (`render_3d.Camera3D`, BE-070)

`Camera3D { position: Vec3 = (0,0,0), rotation: Quat = identity, fov_y: f32 = 1.0471976,
near: f32 = 0.1, far: f32 = 1000.0 }` (`DEFAULT_FOV_Y = 1.0471976` rad = 60 deg).

- Rotation: quaternion `(x, y, z, w)` from camera space to world space; identity looks along
  -Z with +Y up. The quaternion is normalized when used; a zero-length or non-finite
  rotation is rejected.
- View: `R = Mat4.from_quat(normalize(rotation))`, `view = transpose(R) * T(-position)`. View
  space has the camera at the origin looking along -Z, +X right, +Y up; points in front of
  the camera have `z_view < 0`.
- Look-at: `Camera3D.from_look_at(eye, target, up) -> Camera3D` builds a camera at `eye`
  looking at `target` with `up` as approximate world up and default projection fields:
  `forward = normalize(target - eye)`, `right = normalize(cross(forward, up))`,
  `true_up = cross(right, forward)`; the camera basis columns `(right, true_up, -forward)`
  are converted to the rotation quaternion. Fails for non-finite inputs (`eye`, `target`,
  `up`), `target == eye` (`target`), or `up` collinear with the view direction (`up`).
- Projection (`aspect = w / h` for a pixel viewport, or explicit `aspect > 0`):
  `focal = 1 / tan(fov_y / 2)`. Columns: `(focal / aspect, 0, 0, 0)`, `(0, focal, 0, 0)`,
  `(0, 0, far / (near - far), -1)`, `(0, 0, near * far / (near - far), 0)`.
- Clip space: `x_clip = (focal / aspect) * x_view`, `y_clip = focal * y_view`,
  `z_clip = (far / (near - far)) * z_view + near * far / (near - far)`, `w_clip = -z_view`.
  For distance `d = -z_view`: `depth = (far / (far - near)) * (1 - near / d)`, so
  `d = near -> 0`, `d = far -> 1` (hyperbolic depth; not linear in distance).
  `x_ndc = x_view / (d * tan(fov_y / 2) * aspect)`, `y_ndc = y_view / (d * tan(fov_y / 2))`
  (+X right, +Y up). `view_projection = P * V`.
- Resize: aspect follows the pixel viewport (`projection_matrix` / `view_projection`);
  `projection_matrix_aspect` / `view_projection_aspect` take an explicit aspect. Changing
  aspect scales NDC x only; vertical projection depends on `fov_y` only.

API:
- `Camera3D.from_look_at(eye: Vec3, target: Vec3, up: Vec3) -> Camera3D`
- `Camera3D.view_matrix(c) -> Mat4`
- `Camera3D.projection_matrix_aspect(c, aspect) -> Mat4`
- `Camera3D.projection_matrix(c, viewport_width, viewport_height) -> Mat4`
- `Camera3D.view_projection_aspect(c, aspect) -> Mat4`
- `Camera3D.view_projection(c, viewport_width, viewport_height) -> Mat4`

Invalid inputs (all `INVALID_ARGUMENT`): `position` non-finite (`position`); `rotation`
non-finite or zero-length (`rotation`); `fov_y` non-finite or outside the open interval
`(0, pi)` (`fov_y`); `near` non-finite or <= 0 (`near`); `far` non-finite or `far <= near`
(`far`); explicit aspect non-finite or <= 0 (`aspect`); viewport width/height zero
(`viewport_width`, `viewport_height`).

### Deferred camera work

- 2D: sprite/quad draw path, sorting/batching, camera rotation/zoom-to-fit/smoothing, pixel
  snapping, sub-viewport rectangles (camera helpers currently take a pixel viewport size).
- 3D: mesh draw path, depth resources, frustum culling (BE-077), 3D orthographic/off-axis or
  stereo projection variants, quaternion Euler helpers, camera controls.
- Backend clip-space conversion (Y flip, depth remap) and viewport origin handling remain in
  `render_sdlgpu` (BE-055/BE-006); no backend-specific logic exists in the camera packages.
- `render_2d` / `render_3d` do not yet depend on `render_api` types; wiring camera data into
  frame/pass encoding and draw packets is deferred to the sprite/mesh draw tasks.

## Known limitations / deferred pieces

- SDL_GPU backend, window surface attach and real GPU resources: blocked until SDL3/native
  toolchain exist (BE-006, BE-055, `render_sdlgpu`). Real buffer/texture uploads over FFI,
  backend uniform-push/limit verification (`MAX_PUSH_UNIFORM_BYTES = 128`,
  `MAX_UNIFORM_SLOTS = 4`, `MAX_TEXTURE_SLOTS = 8` are slice limits, not verified SDL_GPU limits).
- The null backend does not store uploaded buffer/texture bytes or read back texture content:
  `write_buffer`/`write_texture` validate ranges/shape and record counters (`BufferInfo` /
  `TextureInfo`); raw image texel inspection is deferred to the real backend.
- No separate mid-pass `clear_color` command: `RenderPassDesc.clear_color` (recorded in
  `PassRecord.clear_color`) is the only clear in this slice.
- Uniform-buffer resources, texture region/partial uploads, mip levels, texture sampling state
  beyond bind records, per-draw uniform association (pushes are ordered per pass, not tied to a
  specific draw), depth-target handling and viewport/scissor state beyond recording: deferred
  (BE-051+/BE-055).
- Shader stage/handle correspondence and shader blob validation beyond non-empty checks:
  deferred (BE-051+).
- 2D sprite/mesh draw paths, batching, render graph, multi-frame-in-flight, offscreen targets
  and lighting: deferred (BE-061/BE-071/BE-060+).
- A failed `submit` with an open pass aborts the frame (the frame token is consumed); the
  device is immediately reusable. A failed `begin_frame` does not consume anything.
- `Surface` and `RenderPassDesc` are `Copy`; pending frames are still protected by the device
  state machine, not by handle copies.
