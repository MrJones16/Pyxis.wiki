# Pyxis

**Pyxis** is an open-source C++ game engine by Peyton Jones (MrJones16). The README describes its focus as advanced falling-sand simulation and multiplayer networking. This is **V2** of the engine: a rewrite built on **SDL3** and an **ECS** (EnTT) that replaces an earlier inheritance-heavy engine. The game **Pyxel** is built on it.

- Repository: https://github.com/MrJones16/Pyxis (default branch `main`)
- License: MIT
- Version: `0.1.0` (`CMakeLists.txt`, `vcpkg.json`)

## Key features (as the code shows them)
- **Static library + CMake package.** It builds `libPyxis`, and games consume it with `find_package(Pyxis)` and link `Pyxis::Pyxis`.
- **SDL3 app callbacks main loop.** A fixed-rate tick (60/s by default, for simulation) runs separately from the per-frame update.
- **Global EnTT registry** wrapped by `Pyxis::Entity`, with parent/child hierarchy support.
- **EntityArchive:** deterministic, order-preserving JSON save/load of entities and their components.
- **SDL3 GPU renderer.** HLSL shaders are compiled at runtime through SDL_shadercross.
  - `DefaultRenderer`: screen-space/NDC quads, text, and UI.
  - `DeferredRenderer`: low-res G-buffer with 2D lighting (point/diffuse) and debug lines.
- **Text** from TTF fonts through a glyph atlas (SDL3_ttf).
- **UI** built with the [Clay](https://github.com/nicbarker/clay) layout library and a small module tree (`UIModule`, buttons, text).
- **Binary greedy meshing** helper that turns a bitmask grid into rectangles (used for sand chunks and colliders).

## Status
- Early development (v0.1.0). The latest change merged into `main` is PR #1 (EntityArchive for EnTT 3.16).
- PR #2 is open. It is a large rendering refactor that **breaks the API**: pipeline split, upload queue, UI scissor/9-slice, and removal of `Pipeline.h`. These pages describe `main` **before** PR #2. It has no ETA and is waiting on Peyton's review.
- Networking isn't built yet. GameNetworkingSockets is commented out in CMake and missing from `vcpkg.json`. Multiplayer is planned as input lockstep.
- Box2D and Snappy are found and linked by Pyxis's CMake and passed on through `Pyxis::Pyxis`. Pyxel is their main user (PXBodies physics, chunk-save compression).
- Scope: Pyxis is the engine (app, ECS, renderer, UI, EntityArchive). The sand sim, chunk/world code, PXBodies, physics and saving live in **Pyxel**.
- Platforms: Windows and Linux. macOS is untested and treated as unsupported for now.

## Pages
- [[Build and Setup]]
- [[Architecture]]
- [[Gameplay Systems]]

## Credits
The Aseprite font comes from David Capello (converted to TTF), per the README.

## Open questions (TODO: confirm)
1. Is it intended that `OnShutdown()` runs twice (in `SDL_AppQuit` and again in `~Application`)?
2. What are the Steam plans? (`steam_appid.txt` is empty; `src/Steam/` is git-ignored.)
3. What is the standard per-frame render order (BeginFrame â†’ Deferred DrawObjects/DrawLights â†’ DrawToScreen â†’ UI â†’ EndFrame)?
4. Where is `BinaryGreedyMesh` used (sand-chunk colliders in Pyxel)?
