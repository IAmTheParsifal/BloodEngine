# Renderer API, Resource Lifetime and Feasibility Contract (M0 Proposal)

- **Status:** Draft proposal for Agent 0 review — M0-GRAPHICS (Stage A pre-work for BE-006..BE-008, BE-018, BE-050).
- **Author:** Agent 3 (`blood-graphics`).
- **Date:** 2026-12-30.
- **Scope:** Proposal only. No renderer code, shaders or build files exist yet. BE-050 and renderer implementation wait for Agent 0 approval and the M0 gate.
- **Inputs:** `IMPLEMENTATION_PLAN.md` §2.2/§2.3/§3.1/§4.4/§8 Epic 00 & 04, `ADR/0001`–`0004`, `docs/contracts/m0_spike_contract.md`, read-only environment checks in §1.
- **Labels used below:**
  - **[verified 0.0.27]** — observed with the pinned Blood `0.0.27` compiler (`blood check` / `blood test --engine vm`) or read in its installed guide.
  - **[unverified SDL_GPU]** — depends on SDL3/SDL_GPU headers, shader tooling or a native build that is unavailable on this machine. Must be confirmed when SDL3 and the native toolchain are installed; treat as a design assumption, not a fact.
  - **[draft]** — signature-level proposal for Agent 0; names and exact fields may change during BE-050 review.

---

## 1. Environment findings (read-only, observed 2026-12-30)

### 1.1 SDL3 / SDL_GPU availability

**Result: no SDL3 development SDK is installed; SDL_GPU cannot be compiled, linked or exercised on this machine.** This matches `AGENTS.md` and `ADR/0001`.

Evidence:

- **PATH:** no `SDL3*.dll`, `SDL3*.lib` or SDL3 tool on `PATH`.
- **Environment variables:** no `SDL*`, `VULKAN*`, `VK_*`, `GPU*`, `SHADER*`, `DXC*`, `GLSL*`, `SPIRV*`, `LLVM*`, `CLANG*`, `MSVC*`, `VC*` or Windows SDK variables are set.
- **Standard locations:** no SDL3/SDL directory at a drive root, in `Program Files` / `Program Files (x86)`, vcpkg, msys64, LLVM, Windows Kits, Visual Studio, CMake or RenderDoc locations. A drive-root `VulkanSDK` directory exists but is empty (no Vulkan SDK headers or tools).
- **Registry:** no uninstall entry matches SDL, Vulkan SDK, shader tooling, LLVM/Clang, CMake or RenderDoc; only VS Code and Office tooling matched the query.
- **Bundled runtime DLLs only (not a dev SDK):** a bounded scan found `SDL3.dll` inside unrelated third-party applications (Blender 5.2: 3.4.2; DuckStation: 3.4.0; PCSX2: 3.2.26; Steam: 3.5.0). These are runtime DLLs shipped with those apps, not on `PATH`, with no public headers or import libraries next to them; they are not an approved dependency and must not be linked against. An unrelated cross-compilation toolchain ships SDL3 3.4.14 headers for a non-Windows target (PSP); those are not usable for the Windows desktop target and are not approved.

### 1.2 Shader tooling availability

**Result: none of the expected shader tools are installed.**

- Not found on `PATH` or in the bounded search: `SDL_shadercross` / `shadercross`, `glslangValidator` / `glslang`, `glslc`, `spirv-cross`, `spirv-opt`, `spirv-val`, `dxc`, `fxc`, `slangc`, `naga`.
- No Vulkan SDK (so no bundled `glslc` / `glslang` / `spirv-cross`); no Windows SDK (so no `dxc.exe` / `fxc.exe`).
- Windows ships `D3DCompiler_47.dll` (an OS runtime DLL), not a shader compiler CLI usable for an offline build step.
- Consequence: no shader in any format can be compiled here; the shader workflow in §7 is a plan only.

### 1.3 GPU / driver / OS (read-only)

- **OS:** Windows 10 Pro 64-bit, build 19045.
- **CPU:** AMD Ryzen 7 3750H (4 cores / 8 logical processors).
- **GPUs:**
  - NVIDIA GeForce GTX 1650 (discrete), NVIDIA driver 591.86 / reported driver version 32.0.15.9186, Vulkan API 1.4.325 per `vulkaninfo --summary`.
  - AMD Radeon RX Vega 10 Graphics (integrated), AMD driver 19.40.54.01, Vulkan API 1.1.125 per `vulkaninfo --summary`.
- **Graphics runtimes present:** Vulkan loader 1.4.341 (`vulkan-1.dll`, `vulkaninfo` in system directory; `vulkaninfo --summary` enumerated both devices and exited 1 only because of loader warnings about layer manifests and an older OBS layer), plus D3D12 runtime DLLs (`D3D12.dll`, `D3D12Core.dll`).
- **Native build tools absent:** no `clang.exe`, `cl`, `msbuild`, `cmake` or `ninja` on `PATH`; LLVM, MSVC and Windows Kits directories are absent. `blood build` / native `blood test` remain blocked (consistent with `AGENTS.md`).
- This is a hybrid-GPU (laptop) machine. Which GPU SDL_GPU selects, and whether both work, is unverified.

### 1.4 Blood FFI status (`blood guide ffi`, Blood `0.0.27`)

**Verified by guide + temp probe** (temp package outside the repo, VM tests only):

- `extern service S { fn op(p: T) -> R = "c_symbol" }` declarations compile; `@repr(C)` structs pass by pointer (`s: S` = `const S *`, `mut s: S` = `S *`); scalar out-params use `mut x: T` on imports and require `mut` at the call site. [verified 0.0.27]
- `@repr(transparent) struct H { priv raw: u64 }` opaque C handles compile and pass by value unless `mut`; nullable handles use `Option<H>` (`NULL` without `Option` traps). [verified 0.0.27]
- Extern operations require `needs { SdlGpu }` on callers; guide states `ffi: Ffi { symbols: ["SDL_*"] }` is required in `package.blood` for `extern service`. The `ffi` manifest field parses and `blood check` passes with it. **Not verified:** whether `blood check` enforces `ffi.symbols` (it accepted a called extern service without the field); enforcement is presumably at native link/build, which is blocked by the missing compiler. [verified syntax / link unverified]
- Gotchas observed in the probe:
  - `let mut x` is rejected as old syntax in `0.0.27`; write `let x`. [verified 0.0.27]
  - `move` is rejected in an `extern service` parameter position (`unsupported word in this position: move`); use plain typed params. [verified 0.0.27]
  - `@derive(Copy)` on a type holding `str` is refused (`invalid_copy`); error types with text fields must not derive `Copy`. [verified 0.0.27]
  - `blood lint` emits `unmarked_copy` advice for handle/struct types that could derive `Copy`; either derive it or keep the type `linear`/document why. [verified 0.0.27]
- Probe results: `blood check` PASS; `blood test --engine vm` PASS (4/4); `blood lint` exit 0 with 3 `unmarked_copy` advice findings on raw handle wrappers. Native compile/link of an extern symbol: NOT RUN (blocked, no Clang/MSVC/Windows SDK).
- Not verified for SDL3: behaviour of large nested `@repr(C)` structs, C unions, enum-size assumptions, 64-bit handles/pointers, function-pointer callbacks (`allow_callbacks`), `SDL_GPU` struct layouts, DLL import/export linking via `Ffi`/`Link`. These are BE-003/BE-006 risks.

### 1.5 What could not be verified

- SDL3 version, headers, import libraries, `SDL_GPU` API surface and constants, shader format support, swapchain/claim semantics, resize/minimize behaviour, and any runtime GPU call: **NOT RUN / blocked** (no SDL3 SDK, no native compiler/linker).
- Shader compilation/XCF: **NOT RUN / blocked** (no shader tools).
- Blood native build (`blood build`, native `blood test`): **NOT RUN / blocked** (no `clang.exe` / MSVC / Windows SDK).

---

## 2. Backend-independent renderer API surface (`engine/renderer/api/`) [draft]

Design rules (from ADR 0002/0003/0004 and `IMPLEMENTATION_PLAN.md` §3.1): one API shared by 2D and 3D; no SDL_GPU types, native handles or raw pointers in public signatures; typed handles from `core.Handle<T>`; explicit ownership and lifecycle; no render graph; errors as `core.Error`.

### 2.1 Logical modules and dependency direction

| Logical module | Directory | Depends on | Responsibility |
|---|---|---|---|
| `render_api` | `engine/renderer/api/` | `core`, `math` | Public types, handles, descriptors, frame/command contract, shared handle tables/validation, diagnostics, `NullRenderer` (§8). Pure Blood, no native dependency. |
| `render_common` | `engine/renderer/common/` | `core`, `math`, `render_api` | Shared CPU helpers used by 2D/3D/backends (vertex packing, batch scratch, diagnostics helpers). No backend types. |
| `render_2d` | `engine/renderer/2d/` | `core`, `math`, `render_api`, `render_common` | 2D camera, sprites, sorting, later batching/atlas/tilemap/text. |
| `render_3d` | `engine/renderer/3d/` | `core`, `math`, `render_api`, `render_common` | 3D camera, mesh/material draw path, depth state. |
| `render_sdlgpu` | `engine/renderer/sdl_gpu/` | `platform` (approved boundary), `core`, `math`, `render_api`, `render_common` | The only real Alpha backend: SDL_GPU FFI bindings and implementation. |
| `renderer` facade | `engine/renderer/` | `render_api`, `render_sdlgpu`, `core` | Thin `Renderer` enum (`Null` / `SdlGpu`) forwarding to the backend; runtime selects once. No duplicated logic. |

Physical Blood package layout is Agent 1's call (BE-001/BE-050). `render_api` never depends on `render_sdlgpu` or `platform`; `render_sdlgpu` is the only renderer module allowed to see SDL types, and only internally.

### 2.2 Handles [draft, pattern verified in `engine/core/handle.blood`]

Use `core.Handle<T>` (`index: u32` + `generation: u32`, `priv` fields) with empty marker tag structs owned by `render_api`:

```blood
// engine/renderer/api/handles.blood (draft)
pub struct BufferTag {}
pub struct TextureTag {}
pub struct SamplerTag {}
pub struct ShaderTag {}
pub struct PipelineTag {}

// Public signatures use core.Handle<BufferTag>, core.Handle<TextureTag>, ... directly.
// Alias names in this document: BufferHandle, TextureHandle, SamplerHandle, ShaderHandle, PipelineHandle.
```

- Tags make `BufferHandle` and `TextureHandle` distinct types; mixing them is a compile error.
- Tag structs derive `Copy, Eq, Hash, Show` to satisfy lint/derives (as probed).
- Handles are copyable/opaque values; the `Device` owns every live resource. A handle is valid only while its slot is alive and its generation matches (same rule as `core`/`ecs` entities).
- `Device.create_*` returns a fresh handle; `Device.destroy_*` invalidates it by incrementing the slot generation. No raw pointers or backend handles are exposed.

### 2.3 Errors [draft]

All fallible operations return `fails { core.Error }` with stable `core.ErrorCode` values and actionable messages. ADR 0003 / `core.ErrorCode` currently lacks GPU-specific codes; this proposal requests additions (see §10.1):

- `INVALID_HANDLE` — stale, out-of-range, wrong-kind or double-destroyed handle (existing code).
- `INVALID_ARGUMENT` — zero size/dimensions, unsupported format/usage, uniform data too large, bad viewport (existing code).
- `INVALID_STATE` — command outside a pass, pass already open, frame already active, resource mutation/destroy while a frame is active, present without submitted frame, second surface on one device (requested).
- `DEVICE_LOST` — backend reported device loss; subsequent operations fail until destroyed (requested).
- `OUT_OF_MEMORY` — native allocation failed (requested).
- `SHADER_LOAD_FAILED` — shader blob rejected/missing entry point or unsupported stage/format (requested).
- `GPU_DEVICE_CREATE_FAILED` — GPU device creation failed (requested).
- `SURFACE_ATTACH_FAILED` — window claim/swapchain association failed (requested).
- `RESOURCE_CREATION_FAILED` — other native resource/pipeline creation failure (requested).

`Surface.begin_frame` returning `None` is the non-error representation of a skipped frame (minimized/zero-size window or out-of-date swapchain); no `SURFACE_UNAVAILABLE` code is needed. The combined platform + renderer error-code request is in §10.1.

Messages include the resource kind, slot index and `debug_name` when supplied; CLI/runtime serialization uses the existing `core.Error` contract.

### 2.4 Device and surface lifecycle

Per the platform boundary seam (`docs/proposals/platform_graphics_boundary.md` §6), the GPU **device** and the window **surface** are separate: the device is created without a window, then a surface attaches a platform window to the device. This lets `render_api` stay free of platform types.

```blood
// engine/renderer/api/device.blood (draft)
pub struct DeviceDesc {
    pub debug_name: str = ""
}

pub struct DeviceInfo {
    pub backend: str            // "null" | "vulkan" | "d3d12" | ... (diagnostic only)
    pub adapter_name: str       // backend-reported adapter; "null" for NullRenderer
    pub swapchain_format: str   // diagnostic; empty until a surface is attached
}

pub enum PresentMode { Vsync, Immediate }   // default Vsync/FIFO; backend validates support [unverified SDL_GPU] / §10.2 Q5

pub struct SurfaceDesc {
    pub present_mode: PresentMode = .Vsync
}

// Creation/attach seams (platform types never appear in render_api; see the facade row in §2.1):
//   NullRenderer (in render_api):
//     NullRenderer.create_device(desc: DeviceDesc) -> Device                 (infallible; §8)
//     NullRenderer.create_surface(mut d: Device, width: u32, height: u32,
//                                 desc: SurfaceDesc) -> Surface fails { core.Error }
//   sdl_gpu (in render_sdlgpu):
//     create_device(desc: DeviceDesc) -> Device fails { core.Error }
//     attach_window(mut d: Device, platform: platform.Platform,
//                   window: platform.WindowHandle, desc: SurfaceDesc)
//                   -> Surface fails { core.Error }
//       -> calls platform.internal.native_window_handle(...) + Platform.window_metrics(...) once.
//   facade (in engine/renderer/): Renderer.create_null_device / create_gpu_device,
//     Renderer.attach_null_surface / attach_window forwarding to the above.
// Device/attach_window are declared in the backend/facade module, not in render_api, so
// platform.Platform / platform.WindowHandle stay out of render_api signatures.
// Mapping to platform_graphics_boundary.md §6 draft names: create_gpu_device=create_gpu_device,
// GpuDevice=Device, GpuSurface=Surface, GpuDevice.attach_window=Device.attach_window,
// GpuSurface.notify_resized=Surface.notify_resized, GpuSurface.detach=Surface.detach,
// GpuDevice.destroy=Device.destroy.

pub fn Device.info(d: Device) -> DeviceInfo
pub fn Device.is_device_lost(d: Device) -> bool
pub fn Device.wait_idle(mut d: Device) -> () fails { core.Error }
pub fn Device.destroy(move d: Device)                 // after all surfaces are detached
pub fn Device.stats(d: Device) -> RenderStats

pub fn Surface.notify_resized(mut s: Surface, pixel_width: u32, pixel_height: u32)
// Pixel extent from WindowResized/window_metrics; 0 in either dimension means minimized.
// The renderer owns any swapchain/depth-target recreation and applies it on the next frame.
pub fn Surface.size(s: Surface) -> (u32, u32)        // last known drawable pixel size; (0, 0) = minimized
pub fn Surface.detach(move s: Surface) -> () fails { core.Error }
// Waits GPU idle, releases swapchain/surface-bound resources and the window claim from the device.
// Must complete before Platform.destroy_window, Device.destroy and Platform.shutdown.
```

- Alpha supports **one surface per device** (single main window); a second `attach_window` fails `INVALID_STATE` until multi-window is needed (confirms platform proposal §9.6).
- `Device.destroy(move d)` consumes the device, waits for GPU idle, destroys all remaining tracked resources in dependency order (pipelines → shaders/samplers/textures/buffers), then destroys the native GPU device. It is infallible; leftover user resources increment `leaked_resources` in `RenderStats` (§6, §8). Any surface not detached is reported and reclaimed defensively before device destruction.
- After `DEVICE_LOST`, `submit`/`present`/creation calls fail with `DEVICE_LOST`; `destroy`, `detach` and `stats` remain usable for cleanup and diagnostics. The NullRenderer device never reports device loss.

### 2.5 Frame lifecycle

Explicit sequence per ADR 0002: **begin frame → encode passes/commands → submit → present**. No render graph, no multi-frame-in-flight requirement for Alpha (one active frame at a time; backend may internally queue the submitted frame for the GPU).

```blood
// engine/renderer/api/frame.blood (draft)
pub struct Viewport {
    pub x: u32
    pub y: u32
    pub width: u32
    pub height: u32
}  // pixels, origin top-left (screen convention, ADR 0004)

pub struct Color {
    pub r: f32
    pub g: f32
    pub b: f32
    pub a: f32
}

pub struct RenderPassDesc {
    pub clear_color: Option<Color> = Option.None   // None = load existing swapchain contents
    pub depth_test: bool = false                   // enables the backend-managed depth target for this pass
    pub clear_depth: f32 = 1.0                     // used when depth_test
    pub viewport: Viewport                         // pixel rect, origin top-left
}

pub fn Surface.begin_frame(mut s: Surface, mut d: Device) -> Option<Frame> fails { core.Error }
// Some(frame): swapchain/frame acquired (or synthetic frame for NullRenderer).
// None: non-fatal skipped frame — minimized/zero-size window or out-of-date swapchain;
//       caller skips encoding/presenting this tick and keeps pumping events.
// Fails on real errors (frame already active, device lost). [unverified SDL_GPU acquire semantics]

pub fn Frame.size(f: Frame) -> (u32, u32)         // actual swapchain/frame pixel size

pub fn Frame.begin_pass(mut f: Frame, desc: RenderPassDesc) -> () fails { core.Error }
pub fn Frame.end_pass(mut f: Frame) -> () fails { core.Error }

pub fn Frame.bind_pipeline(mut f: Frame, pipeline: core.Handle<PipelineTag>) -> () fails { core.Error }
pub fn Frame.bind_vertex_buffer(mut f: Frame, slot: u32, buffer: core.Handle<BufferTag>, offset: u64) -> () fails { core.Error }
pub fn Frame.bind_index_buffer(mut f: Frame, buffer: core.Handle<BufferTag>, offset: u64, index_type: IndexType) -> () fails { core.Error }
pub fn Frame.push_uniform_data(mut f: Frame, stage: ShaderStage, slot: u32, data: [u8]) -> () fails { core.Error }
pub fn Frame.bind_texture(mut f: Frame, stage: ShaderStage, slot: u32, texture: core.Handle<TextureTag>, sampler: core.Handle<SamplerTag>) -> () fails { core.Error }

pub enum IndexType { U16, U32 }

pub fn Frame.draw(mut f: Frame, vertex_count: u32, instance_count: u32 = 1, first_vertex: u32 = 0) -> () fails { core.Error }
pub fn Frame.draw_indexed(mut f: Frame, index_count: u32, instance_count: u32 = 1, first_index: u32 = 0, base_vertex: i32 = 0) -> () fails { core.Error }

pub fn Frame.submit(move f: Frame) -> () fails { core.Error }
pub fn Surface.present(mut s: Surface, mut d: Device) -> () fails { core.Error }
```

- `Frame` is a move-only token (not `Copy`); `submit` consumes it, so use-after-submit is prevented by Blood ownership where the compiler can see it, and by the frame state machine otherwise.
- State rules (validated identically by NullRenderer and the SDL_GPU backend): draw/bind/push only inside an open pass; one pass open at a time; a pipeline must be bound before draw; vertex/index/texture/sampler/uniform slots are explicit; `submit` requires no open pass; `present` requires a submitted frame (`INVALID_STATE`).
- `Surface.present` presents the frame submitted for that surface; after `present` the surface can begin the next frame. A skipped frame (`None` from `begin_frame`) requires neither `submit` nor `present`.
- `begin_pass` with `depth_test = true` uses a backend-managed depth-stencil target sized to the current swapchain (created lazily, recreated on resize). Depth textures as user-created render targets are deferred until a concrete consumer exists (editor viewport / offscreen capture).
- `Frame.begin_pass`/`Surface.begin_frame` are intentionally the only places the swapchain is abstracted; offscreen color targets are out of scope until a concrete task requires them.
- Uniform data is passed as raw little-endian bytes matching the pipeline layout (Mat4 = 64 bytes, 4-byte aligned; exact std140/std430 rules documented with the shaders). No uniform-buffer resource is required for the minimal path; if a concrete need appears (large arrays/instancing), a buffer binding can be added in BE-050+.

### 2.6 Buffers, textures, samplers

```blood
// engine/renderer/api/resources.blood (draft)
pub struct BufferDesc {
    pub size: u64
    pub usage: BufferUsage
    pub debug_name: str = ""
}
pub struct BufferUsage {                  // plain flags; exact field names at BE-050
    pub vertex: bool = false
    pub index: bool = false
}

pub fn Device.create_buffer(mut d: Device, desc: BufferDesc) -> core.Handle<BufferTag> fails { core.Error }
pub fn Device.write_buffer(mut d: Device, buffer: core.Handle<BufferTag>, offset: u64, data: [u8]) -> () fails { core.Error }
pub fn Device.destroy_buffer(mut d: Device, buffer: core.Handle<BufferTag>) -> () fails { core.Error }
// Update policy: write_buffer is a synchronous upload allowed only while no frame is active;
// it fails INVALID_STATE during an active frame and INVALID_ARGUMENT on out-of-range writes.

pub enum TextureFormat {
    Rgba8Unorm,
    Rgba8UnormSrgb,
    Bgra8Unorm,
    Bgra8UnormSrgb,
    D24UnormS8,        // backend depth target format; names/coverage to verify with SDL_GPU
    D32Float,
}
pub struct TextureDesc {
    pub width: u32
    pub height: u32
    pub format: TextureFormat
    pub sampled: bool = true
    pub debug_name: str = ""
}
pub fn Device.create_texture(mut d: Device, desc: TextureDesc) -> core.Handle<TextureTag> fails { core.Error }
pub fn Device.write_texture(mut d: Device, texture: core.Handle<TextureTag>, data: [u8], bytes_per_row: u32) -> () fails { core.Error }
pub fn Device.destroy_texture(mut d: Device, texture: core.Handle<TextureTag>) -> () fails { core.Error }
// Texture upload: row-major, row 0 = top row of the image, 4-byte aligned rows where the backend
// requires it (bytes_per_row is explicit). Same no-active-frame rule as write_buffer.

pub enum Filter { Nearest, Linear }
pub enum Wrap { Repeat, ClampToEdge }
pub struct SamplerDesc {
    pub min_filter: Filter = .Linear
    pub mag_filter: Filter = .Linear
    pub wrap_u: Wrap = .ClampToEdge
    pub wrap_v: Wrap = .ClampToEdge
}
pub fn Device.create_sampler(mut d: Device, desc: SamplerDesc) -> core.Handle<SamplerTag> fails { core.Error }
pub fn Device.destroy_sampler(mut d: Device, sampler: core.Handle<SamplerTag>) -> () fails { core.Error }
```

### 2.7 Shaders and pipelines

```blood
// engine/renderer/api/pipeline.blood (draft)
pub enum ShaderStage { Vertex, Fragment }

pub struct ShaderDesc {
    pub stage: ShaderStage
    pub entry_point: str          // e.g. "main"
    pub code: [u8]                // compiled shader blob in the backend's format (see §7)
    pub debug_name: str = ""
}
pub fn Device.create_shader(mut d: Device, desc: ShaderDesc) -> core.Handle<ShaderTag> fails { core.Error }
pub fn Device.destroy_shader(mut d: Device, shader: core.Handle<ShaderTag>) -> () fails { core.Error }

pub enum VertexFormat { Float2, Float3, Float4, Ubyte4Norm }
pub struct VertexAttribute { pub location: u32, pub format: VertexFormat, pub offset: u32 }
pub struct VertexBufferLayout {
    pub stride: u32
    pub attributes: [VertexAttribute]
}

pub enum PrimitiveTopology { TriangleList }
pub enum CullMode { None, Front, Back }
pub enum CompareOp { Never, Less, Equal, LessOrEqual, Greater, NotEqual, GreaterOrEqual, Always }
pub enum BlendMode { None, Alpha }

pub struct PipelineDesc {
    pub vertex_shader: core.Handle<ShaderTag>
    pub fragment_shader: core.Handle<ShaderTag>
    pub vertex_layout: VertexBufferLayout
    pub topology: PrimitiveTopology = .TriangleList
    pub cull: CullMode = .None              // cull None for the M0 spike; winding convention needs its own test
    pub depth_test: bool = false
    pub depth_write: bool = false
    pub depth_compare: CompareOp = .LessOrEqual
    pub blend: BlendMode = .Alpha
    pub debug_name: str = ""
}
pub fn Device.create_pipeline(mut d: Device, desc: PipelineDesc) -> core.Handle<PipelineTag> fails { core.Error }
pub fn Device.destroy_pipeline(mut d: Device, pipeline: core.Handle<PipelineTag>) -> () fails { core.Error }
```

- Pipelines target the swapchain color format implicitly (the only color target in the initial Alpha path). sRGB/linear swapchain format is chosen by the backend and reported in `DeviceInfo`/stats.
- `create_pipeline` validates both shader handles, releases any partially created native objects on failure, and returns `SHADER_LOAD_FAILED` / `RESOURCE_CREATION_FAILED` with `debug_name` context.
- Vertex layout: slot 0 is the only vertex buffer slot required for M0/Alpha; multi-slot is a valid `u32` index but not exercised until needed.
- Sampler/uniform staging details (vertex vs fragment visibility, slot counts, maximum push size) are backend-reported limits; exceeding them fails `INVALID_ARGUMENT` with a documented message.

### 2.8 Diagnostics counters [draft]

```blood
pub struct ResourceCounts {
    pub live: u32
    pub created: u64
    pub destroyed: u64
}
pub struct RenderStats {
    pub frames_begun: u64
    pub frames_submitted: u64
    pub frames_presented: u64
    pub passes: u64
    pub draw_calls: u64
    pub indexed_draw_calls: u64
    pub vertices: u64
    pub indices: u64
    pub buffers: ResourceCounts
    pub textures: ResourceCounts
    pub samplers: ResourceCounts
    pub shaders: ResourceCounts
    pub pipelines: ResourceCounts
    pub validation_errors: u64     // invalid/stale/double-destroy attempts and state violations
    pub leaked_resources: u32      // live resources at Device.destroy (must be 0 after clean shutdown)
}
```

`Device.stats` is cheap, deterministic in NullRenderer, and the source for profiler/CLI counters (BE-108/BE-137) and resource-leak tests (BE-133). `validation_errors` increments on every rejected handle/state attempt; successful calls leave it unchanged.

### 2.9 Invalid / stale handle behaviour

Every operation taking a handle resolves it through the device's resource table: range check → slot alive → generation match → kind match (tags make kind mismatch a compile error in typed code). Failures return `core.Error` with `INVALID_HANDLE`, increment `validation_errors`, and never mutate state. `destroy_*` on an already-destroyed handle fails `INVALID_HANDLE` (not silent success); a stale handle after slot reuse fails because the slot generation incremented. NullRenderer and SDL_GPU share the same resource-table code so the rules cannot drift.

---

## 3. 2D minimal path (`engine/renderer/2d/`) [draft]

Scope per `IMPLEMENTATION_PLAN.md` §4.4 / BE-060..BE-067: orthographic camera, textured sprites and colored primitives, layer/order sorting, batching correctness-first, then atlas, animation data, tilemap, text (staged).

```blood
// engine/renderer/2d/camera.blood (draft)
pub struct Camera2D {
    pub center: Vec2 = Vec2 { x: 0.0, y: 0.0 }  // world point at viewport center
    pub ortho_height: f32                        // world units visible vertically (aspect from viewport)
    pub near: f32 = -1.0                         // along the view direction (-Z), engine depth [0,1]
    pub far: f32 = 1.0
}
pub fn Camera2D.projection(c: Camera2D, viewport_width: u32, viewport_height: u32) -> math.Mat4
pub fn Camera2D.view(c: Camera2D) -> math.Mat4
// Pixel-space convenience and screen<->world helpers live in the 2D camera/viewport path only (ADR 0004).

// engine/renderer/2d/sprite.blood (draft)
pub struct SpriteDraw {
    pub texture: core.Handle<TextureTag>
    pub position: Vec2                 // world XY
    pub rotation: f32 = 0.0            // radians, around +Z
    pub scale: Vec2 = Vec2 { x: 1.0, y: 1.0 }
    pub size: Vec2                     // quad size in world units (1 unit = 1 m style scale)
    pub uv: UvRect = UvRect.full()     // top-left origin in texture space (see §5.3)
    pub tint: Color = Color { r: 1.0, g: 1.0, b: 1.0, a: 1.0 }
    pub layer: i32 = 0
    pub order: i32 = 0
}
pub struct UvRect { pub u0: f32, pub v0: f32, pub u1: f32, pub v1: f32 }

pub struct SpriteBatch2D { /* pipeline, white texture, CPU scratch, stats */ }
pub fn SpriteBatch2D.create(mut device: Device) -> SpriteBatch2D fails { core.Error }
pub fn SpriteBatch2D.destroy(move b: SpriteBatch2D, mut device: Device)
pub fn SpriteBatch2D.draw(mut b: SpriteBatch2D, mut frame: Frame, camera: Camera2D,
                          viewport: Viewport, sprites: [SpriteDraw]) -> () fails { core.Error }
```

- **Sorting (BE-063):** deterministic stable sort by `(layer asc, order asc, submission_index asc)` before batching; documented iteration order; no dependence on hash iteration.
- **Correctness first (BE-061):** first implementation may issue one draw per sprite (or simple CPU-quad vertex buffer with per-sprite uniforms). **Batching (BE-062)** comes after BE-061 passes and only merges consecutive sprites sharing texture/sampler/pipeline, preserving the sorted order; not part of M0/BE-007.
- **Colored primitives:** a solid-color quad uses the same pipeline with a 1×1 white texture and `tint`; no separate 2D shader family for M0.
- **Texture atlas (BE-064):** uses `SpriteDraw.uv` with the same single-texture pipeline; no API change expected.
- **Out of scope for BE-060..063:** tilemaps (BE-066), text rendering (BE-067), animation playback data (BE-065, Runtime/QA), 2D lighting, nine-slice, particles.
- M0/BE-007 spike only needs: one textured quad with a hardcoded camera/vertex data (or minimal `SpriteDraw` path) to prove the shader, texture upload, sampler, alpha blend and orientation. It does not wait for batching or sorting.

---

## 4. 3D minimal path (`engine/renderer/3d/`) [draft]

Scope per §4.4 / BE-070..BE-078: perspective camera, vertex/index buffers, mesh draw, depth testing, basic material/shader parameters; lighting and frustum culling deferred to BE-075..BE-077.

```blood
// engine/renderer/3d/camera.blood (draft)
pub struct Camera3D {
    pub position: math.Vec3 = Vec3 { x: 0.0, y: 0.0, z: 0.0 }
    pub rotation: math.Quat = Quat.identity()   // (x, y, z, w), w scalar; identity looks along -Z
    pub fov_y: f32 = 1.0471976                  // radians (60 deg), converted at this API edge only
    pub near: f32 = 0.1
    pub far: f32 = 1000.0
}
pub fn Camera3D.view(c: Camera3D) -> math.Mat4
pub fn Camera3D.projection(c: Camera3D, viewport_width: u32, viewport_height: u32) -> math.Mat4

// engine/renderer/3d/mesh.blood (draft)
pub struct Vertex3D {                    // interleaved layout for the Alpha mesh shader
    pub position: Vec3
    pub normal: Vec3
    pub uv: Vec2
}
pub struct MeshData {
    pub vertices: [Vertex3D]
    pub indices: [u32]
}
pub struct Mesh {                        // CPU-side description of GPU mesh buffers
    pub vertex_buffer: core.Handle<BufferTag>
    pub index_buffer: core.Handle<BufferTag>
    pub index_count: u32
    pub vertex_count: u32
}
pub fn Mesh.create(mut device: Device, data: MeshData) -> Mesh fails { core.Error }   // creates + uploads buffers
pub fn Mesh.destroy(move m: Mesh, mut device: Device)

// engine/renderer/3d/draw.blood (draft)
pub struct MeshDraw {
    pub mesh: Mesh
    pub model: math.Mat4 = Mat4.identity()
    pub texture: Option<core.Handle<TextureTag>> = Option.None
    pub tint: Color = Color { r: 1.0, g: 1.0, b: 1.0, a: 1.0 }
}
// Renderer 3D module owns its pipeline(s) and pushes per-draw uniforms (view_proj, model, normal matrix)
// via Frame.push_uniform_data; material/sampler handles are added by BE-073.
```

- **Depth (BE-074):** 3D passes call `begin_pass` with `depth_test = true` and a pipeline with `depth_test = true`, `depth_write = true`, `depth_compare = .LessOrEqual`; depth clears to `1.0`. Engine near maps to depth 0, far to 1 (§5).
- **Materials (BE-073):** a material is pipeline + shader parameter block + optional texture/sampler; no node graph, no PBR in Alpha. Per-draw parameters in the minimal path are uniform data pushed per draw (e.g. `model`, `view_proj`, tint).
- **Lighting (BE-075/BE-076)** and **frustum culling (BE-077)** are deferred; the M0/3D minimal shader is unlit (optional texture/tint).
- **glTF import (BE-072)** is deferred; the M0 spike and BE-071 use hardcoded vertex/index data.
- **Winding/culling:** keep `cull = .None` for the M0 spike; add winding tests before enabling culling in BE-071.
- **M0/BE-008 spike** needs: perspective camera, vertex+index buffers, two overlapping meshes/triangles at different depths, depth target + depth test/write, clean shutdown and resize.

---

## 5. Coordinate and clip-space mapping (ADR 0004)

### 5.1 Engine-facing convention (fixed by ADR 0004)

- 3D world right-handed, +Y up, +X right; camera looks along **-Z**; 1 unit = 1 m.
- 2D world in XY plane, +X right, +Y up; 2D camera looks along -Z.
- Screen/UI space: origin top-left, +X right, +Y down. Conversion happens in the 2D camera/viewport path only.
- Angles in radians internally; vectors are columns; matrices are column-major; `v' = M * v`; `world = parent_world * local`; quaternions `(x, y, z, w)` with `w` scalar.
- Engine clip space: right-handed view space, clip/NDC x/y in [-1, 1] with **+Y up**, depth **z in [0, 1]** (near = 0, far = 1). `math.Mat4` already stores column-major and `Mat4.mul`/`transform_point` follow `v' = M * v` (verified in `engine/math/matrix.blood`).

### 5.2 Where conversion lives

- 2D/3D camera functions (`engine/renderer/2d/camera.blood`, `engine/renderer/3d/camera.blood`) produce **engine-convention** view/projection matrices only. They do not know the backend.
- The SDL_GPU backend (`engine/renderer/sdl_gpu/`) is the **only** place that applies backend clip-space differences (NDC Y orientation, any depth offset/range mapping, viewport origin handling). If SDL_GPU on Windows expects NDC +Y down or a different convention, the correction is applied in the backend when uploading/translating view-projection data (or in backend-owned shader uniform convention), never in the public matrices or gameplay data.
- **Unverified [unverified SDL_GPU]:** the exact SDL_GPU NDC Y direction and viewport mapping are not verified here. Engine depth [0,1] matches the Vulkan/D3D-style range SDL_GPU is expected to use, so a depth remap may be unnecessary; verify in BE-007/BE-008 against installed headers/docs and record the result in backend docs.
- Expected clear colour value `1.0` = far plane; depth comparison `.Less`/`.LessOrEqual` means smaller depth is nearer, consistent with right-handed `-Z` cameras and near→0/far→1 projection.

### 5.3 2D screen mapping and texture orientation

- **Screen mapping:** the 2D renderer converts top-left-origin screen/UI coordinates to engine clip/world coordinates inside the 2D camera/viewport path (BE-060). Default world camera keeps +Y up; a pixel-space helper maps 1 world unit to 1 pixel with world +Y up. The exact default (bottom-left vs top-left world origin for pixel-space cameras) is an open ADR 0004 item to close in BE-060; gameplay data never stores backend flips.
- **Textures:** upload row 0 is the **top** image row; UV `(0,0)` is the **top-left** of the texture (matching PNG/JPEG reading order). For a +Y-up world quad, the top edge of the sprite has the larger world Y and uses `v0`. The vertex/UV mapping must be verified with an asymmetric test image in BE-007/BE-061 (no upside-down/mirrored sprite).
- **Render target orientation:** if the backend requires a Y-flip to match top-left screen origin, it is applied in the backend projection/viewport only and verified by an asymmetric 2D test image plus a 3D handedness test (right-handed triangle winding visual check).

---

## 6. Resource lifetime, resize, device loss and shutdown

### 6.1 Ownership and destruction

- `Device` owns every resource created from it (buffers, textures, samplers, shaders, pipelines) and the swapchain/depth association. Handles are non-owning copies identifying slots.
- Creation returns a valid handle or `core.Error`; failed creation leaves no live slot and cleans up any partially created native object.
- `Device.destroy_*` is explicit and immediate from the API's point of view: it removes the slot, increments the slot generation, and releases the native resource (or hands it to the backend's deferred release queue if the GPU may still reference a submitted frame). Calling destroy on an invalid/stale/already-destroyed handle fails `INVALID_HANDLE` and leaves state untouched.
- **In-flight rule:** one frame active at a time. While a frame is active (`begin_frame` returned `Some` and `submit` not yet called), `write_buffer`, `write_texture`, `destroy_*` and other resource-mutating calls fail `INVALID_STATE` (NullRenderer and backend enforce the same rule). Destroying resources after `submit` (even before `present`) is allowed; the backend must defer native release until safe if the submitted frame still references them. [unverified SDL_GPU: exact deferred-release behavior of `SDL_ReleaseGPU*` on submitted command buffers.]
- `Surface.detach(move s)` waits for GPU idle, destroys surface-bound resources (internal depth target, swapchain association) and releases the window claim from the device; it must complete before `Platform.destroy_window`, `Device.destroy` and `Platform.shutdown`.
- `Device.destroy(move d)` waits for GPU idle, releases any remaining user resources in dependency order (pipelines → shaders/samplers/textures/buffers), destroys the GPU device, and records `leaked_resources` (live user resource count at destroy time). A still-attached surface is reported and reclaimed defensively. In debug/test flows, tests assert `leaked_resources == 0` and `live == 0` after normal teardown; it does not trap or crash during cleanup.

### 6.2 Device loss and error reporting

- `Device.is_device_lost()` reports backend loss; after loss, all GPU operations fail with `DEVICE_LOST` until destroyed, except `wait_idle` (best effort), `stats`, and `destroy`.
- Backend creation/upload/pipeline failures surface native diagnostics (`debug_name`, stage, slot, size) in the `core.Error` message; never silent success.
- [unverified SDL_GPU] how SDL_GPU reports device loss / submission failure (`SDL_SubmitGPUCommandBuffer` return values, device-lost events) must be checked against the pinned SDL3 version in BE-006; the contract above is backend-independent and applies regardless.

### 6.3 Resize and minimized windows

- Platform owns window resize; renderer does not poll OS events. `Frame.size()` reports the actual swapchain/frame pixel size for the current frame; the runtime/camera uses it to update viewport aspect.
- If swapchain size changes (or the backend recreated its target), the backend recreates the internal depth target to match before the first pass that needs depth; user-created textures are not auto-resized (caller recreates when needed in later tasks).
- If the window is minimized/zero-size or the swapchain is out-of-date, `Surface.begin_frame` returns `None` (non-fatal skipped frame, no encode/present); runtime skips rendering that tick and keeps pumping events. Real acquire/attach failures are errors with context and distinct codes (`SURFACE_ATTACH_FAILED`, `DEVICE_LOST`). [unverified SDL_GPU]
- [unverified SDL_GPU] SDL_GPU window claim/swapchain auto-resize behavior, zero-size swapchain handling and "swapchain texture acquired but not presented" rules must be verified in BE-006/BE-055.

### 6.4 Shutdown order (consistent with `docs/contracts/m0_spike_contract.md` §2)

Normal shutdown:

1. Platform stops event pumping.
2. Renderer `Device.wait_idle` (finish submitted frame).
3. Runtime/editor destroys remaining GPU resources (`destroy_*`), detaches the surface (`Surface.detach`), then `Device.destroy` (waits idle, releases leftover resources and GPU device).
4. Platform destroys the window, then `SDL_Quit`.

Initialization failure unwinds in reverse order of successful steps, releases every partially acquired object, and returns one actionable error (no leaked window/device claim). Each backend creation step must be structured so its failure path is exercised in BE-006 (forced failure tests where practical).

### 6.5 Debug/test stale and double-destroy detection (BE-056)

- Resource tables live in shared pure-Blood code used by NullRenderer and SDL_GPU: `[Slot { generation, alive, kind, debug_name }]` per resource kind (same pattern as `ecs.Entities`).
- Invalid index, dead slot, generation mismatch and double destroy all produce `INVALID_HANDLE`, increment `validation_errors`, and are tested headlessly on NullRenderer (VM tests) plus backend smoke tests once native runs.
- `leaked_resources` + `ResourceCounts.live` provide deterministic leak checks for repeated create/destroy and scene transitions (BE-133/BE-136).
- Tests required for BE-056: stale handle after destroy, stale handle after slot reuse, double destroy, out-of-range index, destroy-while-frame-active, clean zero-live teardown.

---

## 7. Shader workflow proposal (Windows / SDL_GPU)

**All SDL_GPU format/entry-point/binding details below are [unverified SDL_GPU].** They must be confirmed against the installed SDL3 headers/docs and exercised in BE-007/BE-008 before the renderer API is frozen.

### 7.1 Expected SDL_GPU shader model (to verify)

- SDL_GPU consumes **compiled shader bytecode**, not source. Shaders are created with a stage (vertex/fragment), an entry point name, a format, and bytecode, plus shader-stage resource counts/binding metadata. (Exact struct fields, required `num_samplers`/`num_uniform_buffers` values, and format enum names are unverified.)
- On Windows, SDL_GPU can use Vulkan and/or D3D12 depending on the SDL3 version and the device created. Vulkan requires **SPIR-V**; D3D12 requires **DXBC or DXIL**. Shader format support is queried from the device/API in SDL3 (exact query names unverified).
- The machine has a working Vulkan runtime on the NVIDIA GPU (Vulkan 1.4.325), but SDL_GPU backend selection (Vulkan vs D3D12, or SDL's automatic choice) is unverified.
- **SDL_shadercross** is the expected SDL companion compiler/cross-compiler for authoring one source language and producing SPIR-V / DXBC / DXIL as needed (its availability, CLI, DLL, supported source languages and licenses are unverified until installed).

### 7.2 Proposed pipeline

1. **Authoring language:** one portable shader source language for all engine shaders. Recommendation to evaluate first: HLSL (source of truth for SDL_shadercross on all targets), with GLSL as fallback if HLSL/Cross support is incomplete. Decision deferred to BE-007 once a tool is approved/installed.
2. **Compilation:** **offline** at build time (or a documented dev step) into the target format(s) required by the chosen Windows SDL_GPU backend(s). Runtime shader source compilation is out of scope for Alpha; the engine only loads compiled blobs.
3. **Tool pinning:** whichever tool is chosen (SDL_shadercross release, or Vulkan SDK `glslc`/`glslang` + `spirv-cross`) must be recorded with exact version and SHA-256 provenance per ADR 0001/BE-002. Installing/downloading it needs Agent 0/human approval; no tool exists on this machine today.
4. **Artifacts and locations (proposal):**
   - Shader sources: `engine/renderer/shaders/src/` (e.g. `sprite_2d.hlsl`/`.glsl`, `mesh_3d.hlsl`/`.glsl`).
   - Compiled blobs: generated build output only (not committed binaries), under the build output directory or `engine/renderer/shaders/compiled/<backend>/` ignored by git, loaded by path at runtime relative to the built executable/project; **no generated binaries in commits** (AGENTS non-negotiable 11). If a future packaging requirement needs embedded shaders, add an approved generated-header step rather than committing blobs.
   - CI/reproducibility: the build script that produces blobs from sources + pinned tool is the reproducible unit; BE-009/CI should check blob freshness if shader tooling is available in CI.
5. **Runtime loading:** `Device.create_shader(ShaderDesc { stage, entry_point, code })` receives compiled bytes; failures return `SHADER_LOAD_FAILED` with source/debug name, stage, entry point and format context. Shader sources are never parsed by the engine at runtime.

### 7.3 Minimum shader set for M0 and early Alpha

- `sprite_2d`: vertex (position in world/clip, UV, per-vertex tint) + fragment (sample texture × tint, alpha blend).
- `mesh_3d`: vertex (position, normal, UV; view-proj + model uniforms) + fragment (unlit base color / optional texture; depth test/write on).
- Lighting shaders (BE-075/076), text/tilemap shaders come later.

### 7.4 What BE-007/BE-008 must verify and document

- Selected shader tool + exact version/hash + license, and the exact compile command for each blob.
- Actual SDL_GPU shader formats supported on the primary target; whether SPIR-V alone suffices for the chosen backend or DXIL/DXBC is also needed.
- Entry point naming convention, uniform data layout/alignment for `push_uniform_data` (Mat4/vec4 packing; register `b0`/binding slot mapping if applicable), sampler/texture slot mapping, vertex attribute location mapping, and stage visibility.
- Whether the chosen shader creation path needs shader reflection counts filled manually or can be derived (unverified).
- Load path of compiled blobs from a built executable and failure diagnostics for missing/corrupt blobs.

---

## 8. NullRenderer contract (BE-018)

**Purpose:** headless tests and non-rendering workflows must run with no window, GPU device, display or audio device (ADR 0002; `IMPLEMENTATION_PLAN.md` §4.4, §11).

**Contract [draft]:**

- Implements the same public renderer API (`render_api` types/operations, device/surface/frame/resource functions) as the SDL_GPU backend; constructed without a platform window via `NullRenderer.create_device(DeviceDesc)` and `NullRenderer.create_surface(device, width, height, SurfaceDesc)` (or facade `Renderer.create_null_device` / `Renderer.attach_null_surface`). Fails `INVALID_ARGUMENT` only for invalid config (e.g. zero surface dimensions).
- **Validates identically to the real backend:** same shared resource tables and rules — handle validity (range/alive/generation), double destroy, stale handle after reuse, frame state machine (one active frame, pass open/closed, pipeline bound before draw, submit requires no open pass, present requires submitted frame), in-flight mutation/destroy (`INVALID_STATE`), argument validation (zero sizes, unsupported formats, uniform data over documented limit, viewport non-empty). It returns the same `core.ErrorCode` values and increments `validation_errors`.
- **Records deterministically for tests:**
  - `RenderStats` counters (§2.8): frames begun/submitted/presented, passes, draw calls, indexed draws, vertices, indices, live/created/destroyed per resource kind, validation errors, leaked resources.
  - An inspectable recorded frame summary: pass descriptors (clear color/depth, depth_test, viewport), per-pass draw records (pipeline handle, vertex/index buffer handles and counts, bound texture/sampler, pushed uniform bytes hash/length, draw type, vertex/index counts), and `Frame.size()`. Tests assert on this record (e.g. sorted sprite draw order, expected draw count, camera matrices/config); exact accessor names are part of BE-018 and require Agent 4 review.
- **Does not:** allocate GPU memory, compile/validate shader bytecode beyond basic descriptor checks (non-empty code, valid stage, non-empty entry point), produce pixels, open windows or touch SDL/platform. No fake success for invalid input.
- **Stats parity:** after the same call sequence, NullRenderer and SDL_GPU must report identical logical counters (draws, passes, resource live counts); pixel output is only testable on a real backend.
- **Ownership coordination:** Agent 3 owns the NullRenderer implementation, contract and unit tests (in `engine/renderer/api/`, pure Blood; VM-testable). Agent 4 consumes it through public renderer/runtime APIs for headless integration tests (BE-019/BE-135) and must not reach into recorded internals; any needed inspection API goes through Agent 0 review. Agent 0 approves the recorded-frame accessor surface and placement.
- **Headless requirement:** headless Core/ECS/Scene/Runtime tests must not need a GPU; runtime selects NullRenderer in headless mode without creating a window or GPU device.

---

## 9. Feasibility gate evidence plan (BE-006..BE-008)

**Prerequisites (all currently missing/blocked):** native compiler/linker (Clang or MSVC + Windows SDK), SDL3 development SDK with headers/import lib (pinned version/hash in BE-002), shader tool (approved in §7), approved platform↔graphics boundary (`docs/proposals/platform_graphics_boundary.md`) and this renderer contract. No BE-006..008 code starts before those. All checks below are **NOT RUN / blocked** today; they are the planned acceptance evidence for BE-010.

### 9.1 BE-006 — SDL_GPU device, swapchain, present, clean shutdown

**Acceptance evidence to record:**

- Native Blood executable runs on the Windows x86-64 primary target: platform creates SDL3 window → renderer creates GPU device, attaches the window/surface, logs `DeviceInfo` (backend/driver name, adapter, swapchain format, shader formats) → `Surface.begin_frame` returns a frame → clears to a visible color → submits → presents → event loop closes window → shutdown order §6.4 completes (resources → `Surface.detach` → `Device.destroy` → window destroy → platform shutdown) with exit code 0 and no SDL/GPU warnings.
- Log/output of the shutdown sequence (wait idle → destroy resources → detach surface/swapchain → destroy device → destroy window → platform shutdown), `RenderStats` showing `validation_errors == 0`, `leaked_resources == 0`, all resource `live == 0`.
- Repeat create/destroy loop (e.g. 10 cycles in one process or script) with no crash/leak/error.
- **Failure-path cleanup checks:** forced device/swapchain/window-claim failure (invalid args or simulated failure) unwinds in reverse order and returns one actionable error; destroying device with live resources records `leaked_resources` and still exits cleanly; repeated frames; window resize and minimize/restore (if practical in the spike) without crash/hang.
- `Device.stats` counters observed: `frames_submitted/presented >= 1`.
- **Not claimed by BE-006:** any 2D/3D draw, shader, or texture.

### 9.2 BE-007 — Shader workflow and textured 2D quad

**Acceptance evidence to record:**

- Shader tool/commands/versions + output formats; compiled vertex+fragment blob loads via `create_shader` and pipeline creation succeeds.
- Textured quad rendered with correct position, size, orientation (top-left UV vs +Y-up world verified with an asymmetric image, e.g. four-colour corners), alpha blend/tint visually and via captured screenshot evidence retained in the report (not committed binary).
- Texture upload works with explicit `bytes_per_row`, RGBA channel order verified by unique-colour texels; sampler filtering/clamp verified.
- Coordinate check: quad placed at expected screen/world position using engine camera conventions confirms no unexpected Y flip in the engine-facing path.
- Clean shutdown with zero live resources/leaks; **failure paths:** missing/empty/corrupt shader blob returns `SHADER_LOAD_FAILED` with context and leaves no live shader/pipeline; invalid texture dimensions/row pitch return `INVALID_ARGUMENT`; shader/pipeline creation failure releases partially created native objects.
- **Not claimed by BE-007:** sprite batching/sorting, camera API completeness, general resource system.

### 9.3 BE-008 — Depth-tested 3D mesh

**Acceptance evidence to record:**

- Perspective camera + vertex/index buffers + depth-stencil target created/resized by the backend; depth test + depth write + `LessOrEqual` confirmed.
- Two overlapping meshes (or intersecting quads/triangles) at different depths drawn in **both** draw orders (near-first and far-first) produce the same correct occlusion in captured screenshots; without depth test the far-first order would fail (control case documented).
- Indexed draw path verified (index buffer + `draw_indexed`); depth clear to 1.0; unlit 3D shader with pushed Mat4 uniforms tested.
- Resize: swapchain/depth target recreated and depth rendering still correct after resize.
- Clean shutdown with zero leaks; **failure paths:** pipeline creation failure (e.g. incompatible shader/layout) cleans up; missing shader fails with context; invalid handle/state tested; device-loss path documented as read-only note unless reproducible.
- **Not claimed by BE-008:** lighting, materials, glTF import, culling, shadows (deferred to BE-072..078).

### 9.4 Open constraints and risks for the gate

- **Blocked prerequisites:** no Clang/MSVC/Windows SDK, no SDL3 dev SDK, no shader tools (Install requires human/orchestrator go-ahead; SDL3 version/hash must be pinned in BE-002).
- **Storage rule:** builds, downloads, caches and temp artifacts follow the storage rule in `AGENTS.md` (approved non-system drive locations only; temp/cache environment variables redirected per `AGENTS.md`; nothing stored on the system drive).
- **Undocumented SDL_GPU details across SDL3 versions:** bind against the exact pinned headers; do not assume remembered API names/fields. Verify shader formats, claim/swapchain semantics, depth format support, uniform push limits.
- **Hybrid GPU:** SDL_GPU adapter selection on this laptop (NVIDIA GTX 1650 vs AMD Vega 10) must be observed and recorded; Vulkan 1.4.325 on NVIDIA vs 1.1.125 on AMD may constrain device selection.
- **Blood FFI ABI risk:** large nested `@repr(C)` SDL_GPU structs, enum sizes, flags and return structs must be validated against C headers (BE-003/BE-006); a small C shim (Agent 1-owned, approved) is a fallback if direct FFI is brittle. Never wrap guessed layouts.
- **Shader toolchain reproducibility:** requires an approved pinned tool; shader compilation cannot be tested until installed.

---

## 10. Open questions, requested decisions and platform boundary review

### 10.1 Requested `core.ErrorCode` additions (joint list with platform proposal §8)

`engine/core/lib.blood` defines `ErrorCode` with `InvalidArgument` and `InvalidHandle` plus loading/schema codes; it has no GPU/platform lifecycle codes. Agent 1's platform proposal §8 already requests platform codes. Requested for the renderer side (Agent 2 owns `engine/core/lib.blood`; Agent 0 approval required; single enum growth preferred over a parallel error type):

| Code (`as_str`) | Raised when |
|---|---|
| `INVALID_STATE` | Command outside an open pass, pass already open, frame already active, resource mutation/destroy during an active frame, present without a submitted frame, second surface on one device. |
| `DEVICE_LOST` | Backend reported device loss (also returned by `wait_idle`/`submit`/`present` after loss). |
| `OUT_OF_MEMORY` | Native allocation failed. |
| `SHADER_LOAD_FAILED` | Shader blob rejected, empty/corrupt, unsupported stage/format, or missing entry point. |
| `GPU_DEVICE_CREATE_FAILED` | `create_device` / `create_gpu_device` failed. |
| `SURFACE_ATTACH_FAILED` | Window claim / swapchain association failed. |
| `RESOURCE_CREATION_FAILED` | Other native resource or pipeline creation failure. |

Platform codes requested by Agent 1: `PLATFORM_INIT_FAILED`, `PLATFORM_ALREADY_INITIALIZED`, `WINDOW_CREATE_FAILED` (reviewed: reasonable and non-overlapping). Frame skip (`None`) needs no error code. Adopt all together or defer both proposals consistently; do not add one side only.

### 10.2 Open questions / decisions requested from Agent 0

1. **Error code ownership:** approve §10.1 + platform §8 now so BE-018/BE-004/BE-006 can use real codes, or defer all new codes and have proposals use existing `INVALID_ARGUMENT`/`INVALID_HANDLE` plus message text until Agent 2 adds them? Proposal: approve the joint list before BE-050.
2. **Naming:** adopt `Device` / `Surface` (this document) or `GpuDevice` / `GpuSurface` (Agent 1 draft)? Semantics match; only names differ. Proposal: `Device` / `Surface`, with the mapping table in §2.4.
3. **Shader language/tool (BE-007):** choose HLSL via SDL_shadercross or GLSL via glslang/glslc + spirv-cross; both tools are absent today and require human installation and a pinned version/hash. Proposal: decide after BE-006 reports the actual SDL_GPU backend and supported shader formats; keep the contract format-agnostic (binary blobs only).
4. **Swapchain format / sRGB:** which swapchain format and colour-space handling (`Rgba8/Bgra8` sRGB vs linear, sRGB conversion vs manual gamma) is used for Alpha? Unverified until SDL3 is installed. Proposal: backend picks a supported 8-bit swapchain format, records it in `DeviceInfo`/docs, and treats all texture formats explicitly; no implicit gamma magic in the API. Deferred decision in BE-006/BE-007.
5. **Depth format:** backend chooses its supported depth format (e.g. `D24UnormS8`/`D32Float`); user-visible depth textures are deferred; `TextureFormat` names in §2.6 are placeholders pending SDL3 headers.
6. **2D pixel-space camera origin:** ADR 0004 fixes screen space as top-left/+Y down and world as +Y up; the exact default for a pixel-space 2D camera (origin bottom-left with world +Y up vs top-left with internal Y flip) is left to BE-060. Proposal: default `Camera2D` stays +Y-up world (bottom-left world origin); a pixel-space helper maps screen top-left input/output only at the 2D camera API boundary; verified by asymmetric sprite test in BE-007.
7. **Present mode:** confirm `PresentMode { Vsync, Immediate }` (default `Vsync`) and that unsupported requested mode fails `INVALID_ARGUMENT` rather than silently falling back (see §10.3 A5).
8. **Device loss scope:** confirm stop-loop + ordered teardown, no recovery in M0/Alpha.
9. **Uniform-model / resource scope:** confirm the M0/Alpha minimal path needs only `push_uniform_data` + textures/samplers + vertex/index buffers (no uniform buffers, no offscreen targets, no multi-frame-in-flight, no render graph). Any of these can be added after concrete consumers exist.
10. **NullRenderer recorded-frame accessors:** approve the concept (§8) and assign exact accessor API review to Agent 0 with Agent 4 input in BE-018.
11. **Physical package layout:** confirm `render_api`/`render_common`/`render_2d`/`render_3d`/`render_sdlgpu` package/module split and names in BE-001/BE-050; `render_api` must stay platform-free and native-free.
12. **Vendor / local machine portability:** SDL3 and shader tool installs must be documented in `docs/setup.md` (Agent 1 owns) and stored in approved non-system drive locations per the storage rule in `AGENTS.md`; no local machine paths in repo docs beyond generic setup instructions.
13. **Swizzle / sRGB texture formats:** whether the initial 2D/3D path only needs `Rgba8Unorm(Srgb)` and whether asset pipeline (Agent 2) supplies straight vs premultiplied alpha; Alpha default: straight alpha with `SrcAlpha/OneMinusSrcAlpha` blend, documented and verified in BE-007.

### 10.3 Review of `docs/proposals/platform_graphics_boundary.md` (Agent 1, 2026-12-30)

**Verdict: compatible with this contract; agree with its seam and lifecycle semantics.** It follows ADR 0001/0002/0003 and the no-SDL-leak rule, keeps platform out of renderer internals and renderer out of event pumping/window creation, uses an internal `NativeWindowHandle` accessor consumed only by `render_sdlgpu`, and specifies the same shutdown order as `m0_spike_contract.md` §2 and §6.4 here. Points adopted in this document (already reflected in §2.4/§2.5/§6): device without window; separate surface attach; `notify_resized` pixel extent (0 = minimized); non-fatal skipped frame (`Option<Frame>`); single surface per device; ordered init-failure unwind; main-thread-only renderer calls; no SDL init in headless paths. Remaining notes and answers to its §9 questions:

| Agent 1 §9 Q | Agent 3 response |
|---|---|
| 1. Seam naming/shape | Agreed on semantics. Use `Device` / `Surface` names (mapping in §2.4); `Surface` is a renderer-owned opaque, move-only value, not a `core.Handle<T>` (one per device). `attach_window` taking `platform.Platform` + `platform.WindowHandle` + `SurfaceDesc` is declared in `render_sdlgpu`/facade so `render_api` stays platform-free. NullRenderer analogue: `create_surface(device, width, height, desc)`. |
| 2. Swapchain recreation on resize | Renderer owns all swapchain/depth recreation. Runtime forwards only the latest pixel extent from `WindowResized` (or `window_metrics`) via `Surface.notify_resized`; never stale extents; initial extent comes from `Platform.window_metrics` at attach. Renderer does not call platform APIs after attach. Exact SDL3 auto-resize vs release/reclaim behavior to verify in BE-006. |
| 3. Minimized / skipped frames | Confirmed: `Surface.begin_frame` returns `None` (non-fatal, no error, no submit/present); loop keeps pumping events and retries next tick when extent is non-zero. `Surface.notify_resized(0, ...)` reflects minimized state. |
| 4. Device loss / fatal errors | Confirmed stop-loop + ordered unwind (platform proposal §7.4; this document §6.4); no automatic recovery in M0/Alpha. Codes: `DEVICE_LOST`, `SURFACE_ATTACH_FAILED`, `GPU_DEVICE_CREATE_FAILED`, `INVALID_STATE`, etc. (§10.1). Only minimized/out-of-date skip is non-fatal. |
| 5. Present mode / VSync / format | `PresentMode { Vsync, Immediate }` engine-owned in `SurfaceDesc`, default `.Vsync`. Backend validates against pinned SDL3; unsupported requested mode returns `INVALID_ARGUMENT` with supported modes in the message (no silent fallback). Format chosen/reported by backend in `DeviceInfo` (`swapchain_format`); see §10.2 Q4. |
| 6. Single window | Confirmed: one surface per device for M0/Alpha; a second attach returns `INVALID_STATE`. Platform may still support multiple windows internally. |
| 7. SDL_GPU preconditions | Expected none beyond SDL video being initialized and a live window/NativeWindowHandle; `sdl_gpu` owns any SDL hints/properties needed for GPU device creation. If SDL3 requires platform-side setup, Agent 1 should raise it through the boundary proposal (no hidden coupling). Verify in BE-006. |
| 8. FFI handle representation | Unverified: `NativeWindowHandle` as `@repr(transparent)` u64 wrapper typechecks in Blood 0.0.27 and matches my probe; whether SDL_GPU FFI accepts u64 where C expects `SDL_Window*`, and how the SDL_Window* is laid out, must be verified in BE-003/BE-006. Keep `to_raw_u64` internal; a C shim (Agent 1-owned) is allowed only if direct FFI fails and Agent 0 approves. |
| 9. Error code additions | Agreed; joint list in §10.1; prefer growing `core.ErrorCode` in BE-014 over a parallel type. |
| 10. M0 loop driver | Confirmed: BE-005/BE-006 smoke loop lives in an owned example/smoke module using only public boundary calls, and is replaced by Agent 4's runtime loop (BE-011/BE-019/BE-029); per-frame order per platform proposal §7.2: pump events → handle close/resize/focus → `notify_resized` → update → acquire (`None` skips) → encode → `submit` → `present`. |
| 11. HiDPI | Confirmed: renderer uses `pixel_width`/`pixel_height` only (swapchain/viewport/renderer side); input/UI use logical coordinates and a documented scale factor when UI lands. |
| 12. `Platform` move-only strength | Platform's call; my probe did not verify Blood 0.0.27 `linear struct` semantics, and my own `Device.destroy(move d)`/`Frame.submit(move f)`/`Surface.detach(move s)` are draft signatures still to be typechecked. Keep affine + `move` params and lint-enforced move-only until BE-003 verifies linear semantics. |
| 13. `pump_events` fallibility | Fine as infallible for now; if pinned SDL3 exposes an error path, make it `fails { core.Error }` and reopen only that signature. |

Additional review notes for Agent 1:

- **Error propagation through `attach_window`:** preserve `INVALID_HANDLE`/`INVALID_ARGUMENT` from `native_window_handle`/`window_metrics` when they fail; otherwise return `SURFACE_ATTACH_FAILED` with context. Confirmed against §6/§7.4 of the platform proposal.
- **`WindowHandle` unification:** platform proposal §3 shows its own index+generation struct; this contract uses `core.Handle<T>` for renderer resources. Unifying `WindowHandle` with `core.Handle<WindowTag>` is optional and Agent 2/0's call; no renderer-facing impact.
- **`WindowMetrics.pixel_*` = 0 when minimized:** adopted; must be consistent between `WindowResized` events and `window_metrics` (platform owns that invariant).
- **Init-failure unwind (§7.4)** matches my §6.4 reverse-order rule; failure-injection tests for each row are accepted as BE-004/005/006 acceptance evidence.
- **Loop order:** note that runtime must call `Surface.notify_resized` for each `WindowResized` before acquiring that frame, and pump events until close; if a frame was submitted but not presented and the loop exits, teardown sequence waits idle/detaches cleanly (no requirement to present a final frame).

### 10.4 Verification status of this proposal

- All sections are design/specification only: no renderer code or shaders were added (out of scope for M0-GRAPHICS).
- Blood 0.0.27 syntax in this document is draft pseudocode for review, not compiled repo code. Only the probe package in §1.4 was compiled/checked (`blood check` PASS, `blood test --engine vm` 4/4 PASS, `blood lint` exit 0 with 3 `unmarked_copy` advice findings).
- No SDL3/SDL_GPU, shader or native build/run check was executed; BE-006..BE-008 remain NOT RUN pending installed prerequisites and Agent 0 approval of the boundary + this contract.
- Repository state: only `docs/proposals/renderer_contract.md` is authored by Agent 3; other pending working-tree changes (`engine/core/`, `workspace.blood`, `engine/scene/`) and `docs/proposals/platform_graphics_boundary.md` (Agent 1, reviewed in §10.3) belong to other agents. No git mutations were performed.
- Temporary probe package and probe database outside the repository were deleted after capturing the evidence in §1.4; no repo binaries/generated files were added and no local machine paths are recorded in this proposal.

---


