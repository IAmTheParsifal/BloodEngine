# Renderer Module (`engine/renderer/`) — Implemented Slice

This document describes the pure-logic renderer slice implemented under `engine/renderer/`.
Design background and the full target contract live in `docs/proposals/renderer_contract.md`
and `docs/contracts/m0_spike_contract.md` §6.

## Package layout

| Directory | Package | Status | Depends on |
|---|---|---|---|
| `engine/renderer/api/` | `render_api` | Implemented (pure Blood, VM-testable) | `core`, `math` |
| `engine/renderer/common/` | `render_common` | Deferred (BE-051+) | `core`, `math`, `render_api` |
| `engine/renderer/2d/` | `render_2d` | Camera math (BE-060) + sprite draw path (BE-061); batching/atlas/text deferred | `core`, `math`, `render_api` |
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

- 2D: batching/atlas/text, camera rotation/zoom-to-fit/smoothing, pixel snapping, sub-viewport
  rectangles (camera helpers currently take a pixel viewport size). The 2D sprite/quad draw path
  is implemented in `engine/renderer/2d/sprite.blood` (see below).
- 3D: mesh draw path, depth resources, frustum culling (BE-077), 3D orthographic/off-axis or
  stereo projection variants, quaternion Euler helpers, camera controls.
- Backend clip-space conversion (Y flip, depth remap) and viewport origin handling remain in
  `render_sdlgpu` (BE-055/BE-006); no backend-specific logic exists in the camera packages.
- `render_2d` now depends on `render_api` (sprite path) and feeds `Camera2D.view_projection`
  into frame uniform data; `render_3d` does not depend on `render_api` yet (mesh path BE-071).

## 2D sprite path (`render_2d` sprite, BE-061)

`engine/renderer/2d/sprite.blood` (package `render_2d`, deps `core`, `math`, `render_api`)
draws sprites through `render_api` `Device`/`Surface`/`Frame` and is verified headlessly against
NullRenderer recorded frames. No SDL/GPU/native types are involved.

### Sprite instance (`Sprite2D`)

`Sprite2D { texture: Handle<TextureTag>, position: Vec2 = (0, 0), scale: Vec2 = (1, 1), rotation: f32 = 0.0, tint: Color = (1, 1, 1, 1), layer: i32 = 0, order: i32 = 0 }` (`Copy`, `Show`).

- World space: XY plane, +X right, +Y up (ADR 0004). The quad is a 1x1 world-unit square
  centered at `position`, scaled by `scale` (world size = |scale|; negative scale mirrors),
  rotated counter-clockwise by `rotation` radians around +Z:
  `model = T(position.x, position.y, 0) * Rz(rotation) * S(scale.x, scale.y, 1)`.
- Depth: sprites stay on the world z = 0 plane. Under the default `Camera2D { near: -1, far: 1 }`
  the view-projection maps world z = 0 to depth 0.5 (inside the [0, 1] engine depth range);
  with other camera near/far values the world z = 0 plane keeps
  `depth = (0 - near) / (far - near)`. The sprite pipeline has depth test/write off; layering is
  expressed purely by sorted draw order.
- Tint: straight alpha RGBA; each component must be finite and in [0, 1]
  (`Color.rgba(r, g, b, a)`); default is opaque white. The pipeline uses straight-alpha blending
  (`SrcAlpha` / `OneMinusSrcAlpha`).
- Texture: a live `render_api` texture handle sampled with the renderer's sampler at Fragment
  slot 0.
- Sorting: deterministic ascending `(layer, order, original input index)` (stable insertion
  sort; the input index breaks layer/order ties so equal keys keep input order).

### Renderer (`SpriteRenderer2D`)

Owns the pipeline resources created through the device:

- `SpriteRenderer2D.create(mut d, SpriteRendererDesc { sampler: SamplerDesc, debug_name = "" })`
  creates 2 shaders (placeholder blobs: vertex `[1, 2, 3, 4]`, fragment `[5, 6, 7, 8]`, entry
  point `"main"`), 1 sampler, 1 vertex buffer, 1 index buffer and 1 pipeline. Placeholder shader
  bytes are CPU-side markers only; NullRenderer validates descriptor shape only until the real
  shader workflow (BE-007) exists.
- Pipeline setup: triangle list, cull `None`, depth test off, depth write off, depth compare
  `LessOrEqual`, blend `Alpha` (straight alpha), target = swapchain format.
- Vertex layout: interleaved stride 16 bytes; attribute 0 `Float2` at offset 0 (position),
  attribute 1 `Float2` at offset 8 (uv). Vertex buffer = 64 bytes for 4 vertices (unit quad
  centered at origin, counter-clockwise viewed from +Z): v0 (-0.5, -0.5) uv (0, 1);
  v1 (0.5, -0.5) uv (1, 1); v2 (0.5, 0.5) uv (1, 0); v3 (-0.5, 0.5) uv (0, 0). UV origin is
  the texture top-left, so the world top edge (larger Y) uses v = 0 (no upside-down mapping).
- Index buffer = 12 bytes, U16 indices `[0, 1, 2, 0, 2, 3]`, bound with `IndexType.U16`.
- `SpriteRenderer2D.destroy(mut r, mut d)` releases pipeline, shaders, sampler, vertex buffer and
  index buffer (in that order) and sets `is_destroyed() == true`. Double destroy or destroy
  while a frame is active fails `INVALID_STATE`; device handle errors propagate and leave
  `destroyed == false`.
- Accessors: `is_destroyed`, `debug_name`, `pipeline`, `sampler`, `vertex_shader`,
  `fragment_shader`, `vertex_buffer`, `index_buffer` (handles stay readable after destroy for
  identity checks but are stale).

### Frame encoding (`SpriteRenderer2D.draw_frame`)

`draw_frame(r, s: Surface, mut d: Device, params: SpriteFrameParams { camera, clear_color = None }, sprites: [Sprite2D]) -> SpriteFrameOutcome fails { core.Error }`

The viewport is the full surface pixel size (`Viewport { 0, 0, width, height }`). `params.clear_color`
becomes `RenderPassDesc.clear_color` (`None` leaves it unset = load/keep contents).

Flow: `begin_frame` → `begin_pass` (clear color, full viewport) → `bind_pipeline` →
`bind_vertex_buffer(0, vb, 0)` → `bind_index_buffer(ib, 0, IndexType.U16)` → push view-projection
(Vertex slot 0, 64 bytes) → for each sprite in sorted order: push model + tint (Vertex slot 1,
80 bytes), `bind_texture(Fragment, slot 0, sprite.texture, renderer.sampler)`,
`draw_indexed(6, 1)` → `end_pass` → `submit` → `present`.

Uniform layout (little-endian f32, column-major matrices):

- Push 0 (Vertex slot 0, 64 bytes): `Camera2D.view_projection(camera, width, height)` — 16 f32,
  column 0 x,y,z,w then column 1, etc. Engine clip depth [0, 1] is preserved (default camera:
  column 2 z = -0.5, column 3 z = 0.5, so world z = 0 maps to depth 0.5).
- Push 1..N (Vertex slot 1, 80 bytes each): model matrix (bytes 0..63) + tint RGBA
  (bytes 64, 68, 72, 76 = offsets `SPRITE_UNIFORM_TINT_OFFSET + 0/4/8/12`).

Per frame: 1 + N uniform pushes (64 + 80·N bytes; each push ≤ `MAX_PUSH_UNIFORM_BYTES = 128`,
slots 0/1 ≤ `MAX_UNIFORM_SLOTS = 4`, texture slot 0 ≤ `MAX_TEXTURE_SLOTS = 8`). An empty sprite
list still submits a valid pass with 0 draws, 0 texture bindings and one view-projection push.
Constants: `SPRITE_QUAD_VERTEX_COUNT = 4`, `SPRITE_QUAD_INDEX_COUNT = 6`,
`SPRITE_VERTEX_STRIDE = 16`, `SPRITE_TEXTURE_SLOT = 0`, `SPRITE_UNIFORM_VIEW_PROJ_SLOT = 0`,
`SPRITE_UNIFORM_SPRITE_SLOT = 1`, `SPRITE_UNIFORM_VIEW_PROJ_BYTES = 64`,
`SPRITE_UNIFORM_SPRITE_BYTES = 80`, `SPRITE_UNIFORM_MODEL_OFFSET = 0`,
`SPRITE_UNIFORM_TINT_OFFSET = 64`.

Outcome and error rules:

- `SpriteFrameOutcome.Presented` on success; `SpriteFrameOutcome.Skipped` when the surface is
  minimized (width or height 0): `begin_frame` returned `None`, one skipped frame is counted,
  and camera/sprite/texture validation is skipped (skip precedes validation).
- Validation before `begin_frame` (device untouched, no frame begun, `validation_errors`
  unchanged):
  - destroyed renderer → `INVALID_STATE` (fieldless, actionable message);
  - camera errors propagate from `Camera2D.view_projection` (`INVALID_ARGUMENT`, camera fields
    such as `center`, `ortho_height`, `near`, `far`, `viewport_width`, `viewport_height`);
  - per sprite in sorted order: non-finite position (`INVALID_ARGUMENT` field `position`),
    scale non-finite or zero (`scale`), rotation non-finite (`rotation`), tint component
    non-finite or outside [0, 1] (`tint`), dead/stale/out-of-range texture handle
    (`INVALID_HANDLE` field `texture`);
  - `begin_frame`/`present` device errors (detached surface, frame already active, etc.)
    propagate unchanged.
- Errors after `begin_frame` (for example a renderer resource was destroyed externally): the
  frame is aborted (open-pass `submit` rejection aborts it; nothing is submitted, presented or
  recorded) and the original error is returned. The abort adds one `validation_errors` count on
  top of the failing operation, and the device stays reusable.
- Sprite-level validation errors do not increment `RenderStats.validation_errors` (only
  render_api-level rejections do).

### NullRenderer recorded-frame assertions

For one `draw_frame` with N sprites the NullRenderer records: one pass (`clear_color` from
params, `depth_test = false`, full-surface viewport, `first_draw = 0`, `draw_count = N`,
`first_uniform = 0`, `uniform_count = 1 + N`, `first_texture = 0`, `texture_count = N`); N indexed
draws in sorted order (pipeline, quad vertex/index buffers with offset 0, `index_type = Some(U16)`,
`index_count = 6`, `instance_count = 1`, `texture`/`sampler` snapshots); N texture bindings
(Fragment, slot 0, sorted texture + renderer sampler); uniform push 0 = view-projection bytes;
uniform pushes 1..N = per-sprite model + tint bytes. Counters: `frames_begun`/`frames_submitted`/
`frames_presented` +1, `passes` +1, `draws` +N, `indices` +6N, `uniform_pushes` +(1 + N),
`uniform_push_bytes` +(64 + 80N), `texture_binds` +N. Buffer metadata after create: vertex buffer
64 bytes and index buffer 12 bytes, one write each (`buffer_writes = 2`, `buffer_write_bytes = 76`).

Tests (`engine/renderer/2d/sprite_tests.blood`, `-k render.sprite`) decode the recorded uniform
bytes back to f32 and compare with `Camera2D.view_projection` and expected model matrices
(including a +90° rotated sprite, an explicit default-camera 800x600 scene, and position/tint
checks that prove draw order), verify draw/binding order across layer/order/input-index ties,
deterministic repeated frames, empty-list frames, minimized skips, every validation error path,
destroyed-renderer reuse, external-resource abort with device reuse, and zero leaks after
`SpriteRenderer2D.destroy` + `Device.destroy`.

Deferred for the 2D path: batching (BE-062; one draw per sprite here), texture atlases
(BE-064), animation data (BE-065), tilemaps (BE-066), text (BE-067), separate anchor/pivot or
size fields, camera rotation, real shader compilation and the SDL_GPU backend (BE-055).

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
- 2D batching/atlases/tilemaps/text (BE-062..BE-067), 3D mesh draw path (BE-071), render graph,
  multi-frame-in-flight, offscreen targets and lighting: deferred (BE-060+).
- NullRenderer does not store uploaded quad vertex/index bytes, so the sprite tests verify
  buffer sizes/write counters and uniform payload bytes, not vertex/index buffer contents; real
  shader execution and vertex layout validation are deferred to the SDL_GPU backend (BE-055).
- A failed `submit` with an open pass aborts the frame (the frame token is consumed); the
  device is immediately reusable. A failed `begin_frame` does not consume anything.
- `Surface` and `RenderPassDesc` are `Copy`; pending frames are still protected by the device
  state machine, not by handle copies.
