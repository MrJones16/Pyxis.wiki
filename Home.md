# Pyxis

**Pyxis** is an open-source C++ game engine by Peyton Jones (MrJones16). The README describes its focus as advanced falling-sand simulation and multiplayer networking. This is **V2** of the engine: a rewrite built on **SDL3** and an **ECS** (EnTT) that replaces an earlier inheritance-heavy engine. The game **Pyxel** is built on it.

- Repository: https://github.com/MrJones16/Pyxis (default branch `main`)
- **This wiki describes the newest code:** `main` plus open [PR #2](https://github.com/MrJones16/Pyxis/pull/2) (branch `AgentAssist`, head `1a5e3a0`). Anything marked **(PR #2)** exists only on that branch and is not on `main` yet.
- License: MIT
- Version: `0.1.0` (`CMakeLists.txt`, `vcpkg.json`)

## Key features (as the code shows them)
- **Static library + CMake package.** It builds `libPyxis`, and games consume it with `find_package(Pyxis)` and link `Pyxis::Pyxis`.
- **SDL3 app callbacks main loop.** A fixed-rate tick (60/s by default, for simulation) runs separately from the per-frame update.
- **Global EnTT registry** wrapped by `Pyxis::Entity`, with parent/child hierarchy support.
- **EntityArchive:** deterministic, order-preserving JSON save/load of entities and their components.
- **SDL3 GPU renderer.** HLSL shaders are compiled at runtime through SDL_shadercross. **(PR #2)** It uses explicit render passes (`BeginPass` → `Draw(state, batch)` → `EndPass`), `PipelineState` / `BatchBuffer` / `RenderPassDescription`, a per-frame upload queue, deterministic draw order, and custom deferred G-pass shaders.
  - `DefaultRenderer`: screen-space/NDC quads, text, and UI.
  - `DeferredRenderer`: low-res G-buffer with 2D lighting (point/diffuse) and debug lines.
- **Text** from TTF fonts through a glyph atlas (SDL3_ttf).
- **UI** built with the [Clay](https://github.com/nicbarker/clay) layout library and a small module tree (`UIModule`, buttons, text). **(PR #2)** Adds borders, scissor/scroll clipping, color overlays, rounded corners, image tint, UTF-8 text, and 9-slice panels.
- **Binary greedy meshing** helper that turns a bitmask grid into rectangles (used for sand chunks and colliders).

## Status
- Early development (v0.1.0). The latest change merged into `main` is PR #1 (EntityArchive for EnTT 3.16).
- Open [PR #2](https://github.com/MrJones16/Pyxis/pull/2) (`AgentAssist` → `main`) is a large rendering refactor that **breaks the API**. It has no ETA and is waiting on Peyton's review. It must merge together with the matching Pyxel PR (Pyxel `AgentAssist`). The pages describe the PR #2 API and note where `main` still differs.
- Networking isn't built yet. GameNetworkingSockets is commented out in CMake and missing from `vcpkg.json`. Multiplayer is planned as input lockstep.
- Box2D and Snappy are found and linked by Pyxis's CMake and passed on through `Pyxis::Pyxis`. Pyxel is their main user (PXBodies physics, chunk-save compression).
- Scope: Pyxis is the engine (app, ECS, renderer, UI, EntityArchive). The sand sim, chunk/world code, PXBodies, physics and saving live in **Pyxel**.
- Platforms: Windows and Linux. macOS is untested and treated as unsupported for now.

## Pages
- [[Build and Setup]]
- [[Architecture]]
- [[Gameplay Systems]]
- [[Diagrams]]

## Credits
The Aseprite font comes from David Capello (converted to TTF), per the README.

## Known issues
- On `main`, `Application::OnShutdown()` runs twice (in `SDL_AppQuit` and again in `~Application`). Fixed in commit `9899f44` on the `AgentAssist` branch, part of [PR #2](https://github.com/MrJones16/Pyxis/pull/2): it removes the destructor call, so `OnShutdown()` runs once, from `SDL_AppQuit`. Until PR #2 merges, keep `OnShutdown()` overrides safe to call twice.
- `TEXT_RENDERING.md` (unchanged on both branches) documents an old text API; the real one is `Font::LoadFont` in `include/Renderer/Text.h`.
