# Architecture

## Directory layout
```
CMakeLists.txt, CMakePresets.json, vcpkg.json, PyxisConfig.cmake.in   build/package files
include/
  Pyxis.h                 umbrella header (Application, Core, Entity)
  Core/                   Application, Core (macros/logging/profiling), Entity, EntityArchive,
                          Camera, Input, Timestep, UI, BinaryGreedyMesh
  Components/             TransformComponent, CameraComponent, UIComponent
  Renderer/               Renderer, RenderPass, PipelineState, BatchBuffer, UploadQueue, Material,
                          Texture, Text, DefaultRenderer, DeferredRenderer, clay.h (vendored)
                          (main still has Pipeline, VertexBuffer, RenderCommand instead of
                          RenderPass/PipelineState/BatchBuffer/UploadQueue)
  UI/                     UIModule, UIContainerModule, UIButtonModule, UITextModule, UITextButtonModule,
                          UINineSlice (PR #2)
src/                      implementations (Core/, Renderer/, Components/)
assets/shaders/           HLSL: Texture*, Deferred{G,Light,Line}*, text_*, vertex/fragment
assets/textures/          white.png, Logo.png
TEXT_RENDERING.md         outdated design notes for text (see below)
```

## Module overview
```mermaid
flowchart TD
  Game["Game (e.g. Pyxel)<br/>CreateApplication()"] --> App[Core/Application]
  SDL[SDL3 app callbacks] --> App
  App --> Input[Core/Input]
  App --> UI[Core/UI + UI modules<br/>Clay]
  App --> R[Renderer<br/>window + SDL_GPUDevice]
  App --> ECS[Core/Entity<br/>global entt::registry]
  ECS --> Comp[Components:<br/>Transform, Camera, UI]
  ECS --> Arch[EntityArchive<br/>JSON save/load]
  Cam[Core/Camera<br/>main camera entity] --> ECS
  DR[DefaultRenderer<br/>NDC quads, text, UI] --> PS[PipelineState + BatchBuffer<br/>Material / Texture]
  DefR[DeferredRenderer<br/>G-buffer + lights + lines] --> PS
  DefR --> DR
  PS -->|"BeginPass / Draw / EndPass"| R
  PS --> SC[SDL_shadercross<br/>HLSL at runtime]
  R --> UQ[UploadQueue<br/>staging ring]
  Text[Text / Font atlas] --> DR
  UI --> DR
  Text --> DR
```

## Main loop (`src/Core/Application.cpp`)
The engine defines `SDL_MAIN_USE_CALLBACKS`, so SDL owns `main`.
1. **`SDL_AppInit`** calls `CreateApplication()` (game-defined), then `Application::Init()`.
   - `Init()` initializes SDL video (audio optional), `Renderer::Init`, `DefaultRenderer::Init(10000)`, and `UI::Init`.
   - Then the game's `OnInit()` runs.
2. **`SDL_AppIterate`** computes the frame delta from `SDL_GetTicksNS` and calls `RunFrame(ts)`, which:
   - accumulates time and runs `OnTick(tick)` at a fixed rate (`SetTickRate`, default 60), with at most `MaxTicksPerFrame` (default 5) per frame. Any extra backlog is dropped.
   - then calls `OnUpdate(ts)` once. `GetTickAlpha()` gives the interpolation factor.
3. **`SDL_AppEvent`** routes events to `Input::OnEvent`, handles resizes (`UI::OnWindowResize`, `app->OnWindowResize`) and mouse-wheel events for UI, then calls `app->OnEvent`. A window-close request ends the app.
4. **`SDL_AppQuit` / `~Application`** call `OnShutdown`, `Entity::ClearRegistry`, `DefaultRenderer::Shutdown`, and `Renderer::Shutdown`.
   - **Known issue:** on `main`, `OnShutdown()` runs twice: once in `SDL_AppQuit` and again in `~Application`. Commit `9899f44` on the `AgentAssist` branch ([PR #2](https://github.com/MrJones16/Pyxis/pull/2)) removes the call from the destructor, so it runs only once (from `SDL_AppQuit`) after PR #2 merges.

The game is responsible for rendering inside `OnUpdate`: `Renderer::BeginFrame()` (PR #2: returns `bool`; skip the frame and don't call `EndFrame` when it's `false`), then draws with Default/Deferred renderer, then `EndFrame()`.

**(PR #2)** `Init()` creates the GPU device in debug mode only in Debug builds; `PYXIS_GPU_DEBUG=0/1` overrides. The `Application` constructor no longer takes an icon path.

## ECS ([Entity.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Entity.h))
- There is a single **global** `entt::registry` (`Entity::s_Registry`). `Entity` is a thin handle around `entt::entity`, with `AddComponent` / `GetComponent` / `TryGetComponent` / `RemoveComponent` and parent/child helpers (`AddChild`, `GetChildren`, ...).
- `TransformComponent` holds a local `mat4` plus `parent` and `children`. World transforms are computed recursively.
- Systems are plain game code iterating the registry. There is no engine scheduler.

## Rendering
This section describes the renderer **after PR #2** (branch `AgentAssist`). The differences on `main` are listed at the end.

### Core (`Renderer`, [Renderer.h](https://github.com/MrJones16/Pyxis/blob/AgentAssist/include/Renderer/Renderer.h))
- Static: window, `SDL_GPUDevice`, swapchain, samplers (Point/Linear × Clamp/Wrap).
- `bool BeginFrame()` acquires the frame command buffer and swapchain texture. It returns `false` (e.g. minimized window). `EndFrame()` records pending uploads and submits. `IsFrameActive()` / `GetFrameData()` are also available.
- A frame draws in **render passes**:
  ```cpp
  Renderer::BeginPass(passDescription);              // targets
  Renderer::Draw(stateA, batchA, &vertexUniform);    // records only
  Renderer::Draw(stateB, batchB);
  Renderer::EndPass();   // prepares batches, ONE copy pass for all uploads, then draws in Draw order
  ```
- **`UploadQueue`** ([UploadQueue.h](https://github.com/MrJones16/Pyxis/blob/AgentAssist/include/Renderer/UploadQueue.h)): a per-frame staging ring. Texture-region and buffer uploads are recorded in one copy pass on the frame command buffer instead of one submit each. `Renderer::GetUploadQueue()` / `FlushPendingUploads()` give access to it.

### Building blocks
| Type | Role | File |
|---|---|---|
| `RenderPassDescription` | color attachments (texture or swapchain, load/store/clear) and an optional depth attachment | [RenderPass.h](https://github.com/MrJones16/Pyxis/blob/AgentAssist/include/Renderer/RenderPass.h) |
| `PipelineState` (+ `PipelineStateDescription`) | HLSL vertex/fragment pair (compiled at runtime via SDL_shadercross, entry `main`), vertex layout, color targets with `BlendStates::Opaque/Alpha/Additive`, depth state, primitive type. Holds no geometry or targets. | [PipelineState.h](https://github.com/MrJones16/Pyxis/blob/AgentAssist/include/Renderer/PipelineState.h) |
| `BatchBuffer` | CPU mesh list + GPU vertex/index buffers. `Queue(vertices, indices, bindable, sortDepth)`, scissor rects, `DrawOrder::Submission` or stable `BackToFront`. Consecutive same-Bindable/same-scissor records merge into one draw, so the order is deterministic. | [BatchBuffer.h](https://github.com/MrJones16/Pyxis/blob/AgentAssist/include/Renderer/BatchBuffer.h) |
| `Texture`, `Material`, `Uniform` (`Bindable`) | textures (PNG via SDL_image; region updates via the upload queue) and materials binding textures + uniform data | Texture.h, Material.h |

### DefaultRenderer
- Screen-space (NDC) textured quads, alpha blended, with no depth buffer: one `BackToFront` batch sorted by z (0 = front, 1 = back).
- Calls: `DrawQuad`, `DrawText`, `QueueQuad` / `QueueText` (with color overlay and an optional `UIShape` rounded-rect mask), `SetUICornerPixelSize(n)` (stepped pixel-art corners), and `DrawUICommands(clayCommands)`.
- `Draw()` (no arguments in PR #2) renders everything queued in one pass to the swapchain, then clears it.

### DeferredRenderer
- Renders the world at a low internal resolution (default 480×270) with a camera (`SetViewProjectionMatrix`).
- **G-pass** (`DrawObjects()`): quads queued with `DrawQuad(position|mat4, …, normalStrength, gPassShader)` / `DrawText` go into three targets: albedo RGBA8, normal/uv RGBA16F, position + normal strength RGBA32F, plus depth.
- **Custom G-pass shaders (PR #2):** `CreateGPassShader(name, vsPath, fsPath, options)` returns a `Ref<DeferredGPassShader>` that you pass to `DrawQuad`. It is drawn as long as you hold the Ref. The shader contract is documented in `DeferredRenderer.h`: the vertex layout, a `b0, space1` viewProj, three `SV_Target`s, and discarding transparent pixels.
- **Lighting** (`DrawLights()`): `DrawLight(pos, color, radius, intensity, falloff, Point|Diffuse)` lights accumulate additively by reading the G-buffer (at `SV_Position` in PR #2). Queued unlit debug lines (`DrawLine` / `DrawLines`) are then drawn on top.
- `DrawToScreen(depth, useMainCamera)` composites the lit image through the DefaultRenderer. The `Debug_Draw*ToScreen` functions show individual G-buffer targets. `SetClearColor` sets the background.

### Text
`Font::LoadFont(path, size)` returns `Ref<Font>` with a glyph atlas (`ATLAS_WIDTH = 1024`; PR #2 uses `SDL_PIXELFORMAT_RGBA32` surfaces). `Text::DrawText` builds glyph quads. `Text::DecodeUTF8` (PR #2) decodes UTF-8, with `?` for invalid bytes. `Text::Clay_MeasureText` feeds Clay. `TEXT_RENDERING.md` documents an older API (`Renderer::LoadFont`, `QueueText`, a 512×512 atlas) and is outdated.

### What differs on `main` (before PR #2)
- `Pipeline` (`Pipeline.h`) combined the shaders, state and vertex batching. `RenderPass`, `PipelineState`, `BatchBuffer` and `UploadQueue` don't exist.
- Each pipeline submitted its own uploads and command buffers.
- `BeginFrame()` returns `FrameData&`. `DefaultRenderer::Draw(frameData)`, `DeferredRenderer::DrawObjects(frameData)` / `DrawLights(frameData)` take frame data, and `DefaultRenderer::Resize` exists.
- No custom G-pass shaders, no UI border/scissor/overlay/9-slice/rounded corners, and `DeferredRenderer::DrawQuad(mat4, …)` is declared but not implemented.
- Draw order follows the pointer-hash order of an `unordered_map` (non-deterministic).
- `RenderCommand.h` / `VertexBuffer.h` are unused stubs.

## Assets
There is no asset manager. Shaders and textures load by relative path (`Texture::CreateTexture("assets/...png")` through SDL_image, and HLSL paths passed to `Pipeline`). Shaders compile at runtime, so the `.hlsl` files must ship alongside the executable (games copy them into their own shaders folder). PR #2 syncs the engine shaders with Pyxel's.

## UI
`UI::BeginUILayout()` / `EndUILayout(ts)` wrap Clay and produce a `Clay_RenderCommandArray` that `DefaultRenderer::DrawUICommands` renders. UI trees are built from `UIModule` subclasses and attached to entities through `UIComponent`.

**(PR #2)** `UI/UINineSlice.h` adds the Clay custom element `UINineSlice` (texture insets, scale, stretch or tile fill, tint, optional center) and `UINineSliceModule`. The UI renderer also handles BORDER, SCISSOR (clip/scroll, nested), OVERLAY_COLOR, rounded corners, IMAGE tint and UTF-8 text. UI depth follows Clay's command order.

## Utilities ([Core.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Core.h))
- `Ref<T>` / `WeakRef<T>` (shared/weak pointers)
- `PX_LOG` / `PX_WARN` / `PX_ERROR` and the step-logging macros. These are active only with `PX_DEBUG`.
- `PX_ASSERT`, `PX_SCOPETIMER`, and `Profiler` / `PX_SCOPEPROFILE`
- **(PR #2)** `PX_ASSERT` is debug-only (programmer errors). `PX_VERIFY(x, ...)` is always on, returns the condition, and logs on failure (runtime failures). Errors are logged in all builds, `PX_STEPWARN` is defined in release, and the `__LINE__` concat in the scope timers is fixed.
