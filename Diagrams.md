# Pyxis architecture diagrams

Generated from the `AgentAssist` branch (PR #2, commit `1a5e3a0`). Items marked **★ AgentAssist** exist only on that branch, not on the default branch (determined with `git diff --name-status origin/HEAD...AgentAssist`).
Scripts to regenerate them are in the `diagrams/tools/` folder of the generator workspace (`include_graph.py`, `class_graph.sh`, `render.py`, `regenerate.sh`).

## 1. Module dependencies

<!-- png: pyxis-modules -->
```mermaid
flowchart LR
  subgraph Root["Pyxis.h (umbrella header)"]
  end
  subgraph Core["Core/"]
    App["Application"]; Ent["Entity / EntityArchive (EnTT)"]; In["Input"]; Cam["Camera"]; BGM["BinaryGreedyMesh"]; CoreH["Core.h (log / assert / Ref)"]
  end
  subgraph Components["Components/"]
    TC["TransformComponent"]; CC["CameraComponent"]; UIC["UIComponent"]
  end
  subgraph Renderer["Renderer/"]
    R["Renderer (SDL3 GPU)"]; DefR["DefaultRenderer"]; DeferR["DeferredRenderer"]
    PS["PipelineState ★ AgentAssist"]; RP["RenderPass ★ AgentAssist"]; BB["BatchBuffer ★ AgentAssist"]; UQ["UploadQueue ★ AgentAssist"]
    Tex["Texture / Material"]; Txt["Text / Font"]; Clay["clay.h + UI.cpp"]
  end
  subgraph UI["UI/"]
    UIM["UIModule + Button / Text / TextButton / Container"]; NS["UINineSlice ★ AgentAssist"]
  end
  Root -->|3| Core
  Components -->|4| Core
  Components -->|1| UI
  Core -->|4| Components
  Core -->|2| Renderer
  Core -->|5| UI
  Renderer -->|11| Core
  Renderer -->|1| Components
  Renderer -->|1| UI
  UI -->|1| Core
  UI -->|4| Renderer
```

Shows the engine's four source directories and the `#include` edges between them. The edge labels count the cross-module includes. `tools/include_graph.py` builds the graph by parsing every `#include` in `include/` and `src/` and grouping files by directory. The per-file graph (88 edges) is in `raw_pyxis_files.mmd`. The class names inside each box come from universal-ctags.

## 2. Runtime flow

<!-- png: pyxis-runtime -->
```mermaid
flowchart TD
  A["SDL_AppInit (SDL_MAIN_USE_CALLBACKS)"] --> B["CreateApplication() (defined by the game)"]
  B --> C["Application::Init"]
  C --> C1["SDL_Init VIDEO (+ optional AUDIO)"]
  C1 --> C2["GPU debug flag: PX_DEBUG / PYXIS_GPU_DEBUG ★ AgentAssist"]
  C2 --> C3["Renderer::Init: window, GPU device, swapchain, samplers, UploadQueue"]
  C3 --> C4["DefaultRenderer::Init(10000)"] --> C5["UI::Init (Clay arena + text measure)"]
  C5 --> D["app->OnInit() (game hook)"]
  D --> E{{"SDL_AppIterate, every frame"}}
  E -->|"!IsRunning"| Q
  E --> F["delta = SDL_GetTicksNS diff → Timestep"]
  F --> G["Application::RunFrame"]
  G --> H{"accumulator ≥ 1/TickRate?"}
  H -->|yes| I["OnTick(tickCount) (game hook)"] --> J{"ticks ≥ MaxTicksPerFrame?"}
  J -->|no| H
  J -->|yes| K["drop backlog (fmod)"]
  H -->|no| L["OnUpdate(ts) (game hook: render passes here)"]
  K --> L
  L --> E
  EV["SDL_AppEvent"] --> EV1["Input::OnEvent → UI resize / mouse wheel → app->OnEvent"]
  EV -->|"WINDOW_CLOSE_REQUESTED"| Q
  Q["SDL_AppQuit"] --> Q1["Close() → OnShutdown() (game hook)"]
  Q1 --> Q2["~Application: Entity::ClearRegistry → DefaultRenderer::Shutdown → Renderer::Shutdown"]
```

Traced by hand from `src/Core/Application.cpp`. SDL3's callback entry points drive a fixed-tick accumulator: `OnTick` runs zero or more times per frame, then `OnUpdate` runs once.

## 3. Renderer pipeline (per frame)

<!-- png: pyxis-renderer -->
```mermaid
flowchart TD
  subgraph Frame["Renderer::BeginFrame … EndFrame"]
    BF["BeginFrame: acquire command buffer + swapchain texture (returns bool ★)"]
    subgraph Record["Game records draws"]
      DQ["DeferredRenderer::DrawQuad / DrawText / DrawLine → GPass shader BatchBuffers"]
      DL["DeferredRenderer::DrawLight → lighting batch"]
      UIL["UI::BeginUILayout … EndUILayout (Clay) → DefaultRenderer::DrawUICommands"]
    end
    P1["Pass 'DeferredGPass': G-buffer Color + NormalUV + PositionNS + depth"]
    P2["Pass 'DeferredLighting': lighting texture (lights + debug lines)"]
    TS["DeferredRenderer::DrawToScreen → full-screen quad of the lighting texture into DefaultRenderer"]
    P3["Pass 'DefaultRenderer': swapchain (world quad + UI + text)"]
    EF["EndFrame: final copy pass → SubmitGPUCommandBuffer → UploadQueue::OnFrameSubmitted"]
  end
  BF --> Record --> P1 --> P2 --> TS --> P3 --> EF
  subgraph PassAPI["Each pass: Renderer::BeginPass → Draw → EndPass ★ AgentAssist"]
    E1["BatchBuffer::PrepareDraw (sort / merge runs)"] --> E2["FlushPendingUploads: one copy pass (UploadQueue staging ring)"]
    E2 --> E3["SDL_BeginGPURenderPass (RenderPassDescription attachments)"]
    E3 --> E4["per draw: bind PipelineState, vertex/index buffers, push uniforms, scissor, DrawIndexedPrimitives"]
    E4 --> E5["SDL_EndGPURenderPass"]
  end
  P1 -.uses.-> PassAPI
  P2 -.uses.-> PassAPI
  P3 -.uses.-> PassAPI
  TEX["Texture / Font atlas updates"] -->|"QueueTextureRegion"| E2
```

Traced from `Renderer.cpp` (`BeginFrame`, `EndPass`, `EndFrame`), `DeferredRenderer.cpp` (`DrawObjects`, `DrawLights`, `DrawToScreen`) and `DefaultRenderer::Draw`. The pass order comes from the game's `OnUpdate` in Pyxel. The pass-based API (`PipelineState`, `RenderPassDescription`, `BatchBuffer`, `UploadQueue`) replaced the old `Pipeline` / `RenderCommand` / `VertexBuffer` and exists only on AgentAssist.
