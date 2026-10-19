# Architecture

## Directory layout
```
CMakeLists.txt, CMakePresets.json, vcpkg.json, PyxisConfig.cmake.in   build/package files
include/
  Pyxis.h                 umbrella header (Application, Core, Entity)
  Core/                   Application, Core (macros/logging/profiling), Entity, EntityArchive,
                          Camera, Input, Timestep, UI, BinaryGreedyMesh
  Components/             TransformComponent, CameraComponent, UIComponent
  Renderer/               Renderer, Pipeline, Material, Texture, Text, DefaultRenderer,
                          DeferredRenderer, VertexBuffer, RenderCommand (stub), clay.h (vendored)
  UI/                     UIModule, UIContainerModule, UIButtonModule, UITextModule, UITextButtonModule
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
  DR[DefaultRenderer<br/>NDC quads, text, UI] --> Pipe[Pipeline / Material / Texture]
  DefR[DeferredRenderer<br/>G-buffer + lights + lines] --> Pipe
  Pipe --> R
  Pipe --> SC[SDL_shadercross<br/>HLSL at runtime]
  Text[Text / Font atlas] --> Pipe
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
   - `OnShutdown()` is called twice: once explicitly in `SDL_AppQuit` and again in the destructor. TODO: confirm whether that is intended.

The game is responsible for rendering inside `OnUpdate`: `Renderer::BeginFrame()`, then draws with Default/Deferred renderer, then `EndFrame()`. TODO: confirm the canonical frame sequence (see Pyxel).

## ECS ([Entity.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Entity.h))
- There is a single **global** `entt::registry` (`Entity::s_Registry`). `Entity` is a thin handle around `entt::entity`, with `AddComponent` / `GetComponent` / `TryGetComponent` / `RemoveComponent` and parent/child helpers (`AddChild`, `GetChildren`, ...).
- `TransformComponent` holds a local `mat4` plus `parent` and `children`. World transforms are computed recursively.
- Systems are plain game code iterating the registry. There is no engine scheduler.

## Rendering
- **`Renderer`** (static): window, `SDL_GPUDevice`, swapchain, and samplers (Point/Linear Ã— Clamp/Wrap). `BeginFrame()` returns `FrameData` (command buffer + swapchain texture); `EndFrame()` submits.
- **`Pipeline`**: wraps an SDL GPU graphics pipeline. It loads HLSL, compiles it to SPIR-V with SDL_shadercross, reflects it, and builds the backend shader. It also batches vertex data and binds `Material`s / `Texture`s / `Uniform`s (`Bindable`).
- **`DefaultRenderer`**: unlit textured quads in NDC with a depth texture. Also draws text and Clay UI render commands.
- **`DeferredRenderer`**: renders at a low internal resolution (default 480Ã—270).
  - The G-buffer has three color targets: color, position+normal-strength, normal+UV.
  - A lighting pass adds point/diffuse lights.
  - An unlit debug-line pass follows.
  - `DrawToScreen` upscales the result, and Debug_* views show individual G-buffer targets.
- **Text**: `Font::LoadFont(path, size)` returns `Ref<Font>` with a glyph atlas (`ATLAS_WIDTH = 1024`). `Text::DrawText` produces glyph quads, and `Text::Clay_MeasureText` feeds Clay.
  - `TEXT_RENDERING.md` describes an older API (`Renderer::LoadFont`, `QueueText`, a 512Ã—512 atlas) that no longer matches the code. That doc is outdated; the real API is `static Ref<Font> Font::LoadFont(...)` in `include/Renderer/Text.h`.

## Assets
There is no asset manager. Shaders and textures load by relative path (`Texture::CreateTexture("assets/...png")` through SDL_image, and HLSL paths passed to `Pipeline`). Shaders compile at runtime, so the `.hlsl` files must ship alongside the executable.

## UI
`UI::BeginUILayout()` / `EndUILayout(ts)` wrap Clay and produce a `Clay_RenderCommandArray` that `DefaultRenderer::DrawUICommands` renders. UI trees are built from `UIModule` subclasses and attached to entities through `UIComponent`.

## Utilities ([Core.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Core.h))
- `Ref<T>` / `WeakRef<T>` (shared/weak pointers)
- `PX_LOG` / `PX_WARN` / `PX_ERROR` and the step-logging macros. These are active only with `PX_DEBUG`.
- `PX_ASSERT`, `PX_SCOPETIMER`, and `Profiler` / `PX_SCOPEPROFILE`
