# Gameplay Systems

The engine repo holds the reusable systems. Gameplay itself (falling sand, physics, networking, menus) lives in the game, Pyxel: the sand sim, chunk/world code, PXBodies (Box2D physics) and saving (Snappy-compressed chunk saves). Pyxel isn't public, so this page covers engine-side systems.

| System | What it does | Source |
|---|---|---|
| Application / fixed tick | Game base class. `OnTick(tick)` runs at a fixed rate for deterministic simulation (sand, physics, netcode, according to the comments). `OnUpdate(ts)` runs once per frame. | [Application.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Application.h), [Application.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Core/Application.cpp) |
| Entities / ECS | Global EnTT registry, `Entity` handle, hierarchy | [Entity.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Entity.h), [Entity.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Core/Entity.cpp) |
| Save / load | `EntityArchive`: register components by name (default `to_json`/`from_json` or custom save/load functions with entity-reference remapping). Saves to a JSON array in storage-packed order, so a reload keeps iteration order and the simulation stays deterministic. Custom loaders exist for components that create objects in other systems (the comments mention Box2D bodies and chunk colliders). | [EntityArchive.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/EntityArchive.h), [EntityArchive.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Core/EntityArchive.cpp) |
| Transform | Local `mat4` + parent/children, world transform/position helpers, JSON-serializable | [TransformComponent.h](https://github.com/MrJones16/Pyxis/blob/main/include/Components/TransformComponent.h) |
| Camera | `CameraComponent` (ortho/perspective, marked WIP). The static `Camera` class tracks the main camera entity and provides view-projection (including a pixel-snapped version) and mouse-to-world conversion. | [CameraComponent.h](https://github.com/MrJones16/Pyxis/blob/main/include/Components/CameraComponent.h), [Camera.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Camera.h), [Camera.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Core/Camera.cpp) |
| Input | Polling of keys (`GetKeyDown`), mouse buttons, position (pixels/NDC), and wheel, fed from SDL events | [Input.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Input.h), [Input.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Core/Input.cpp) |
| Binary greedy meshing | Merges a column bitmask (â‰¤ 64 rows) into a few rectangles. Ported from the old engine, presumably for sand-chunk meshes/colliders (TODO: confirm usage). | [BinaryGreedyMesh.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/BinaryGreedyMesh.h) |
| 2D lighting | `DeferredRenderer::DrawLight` (Point/Diffuse; radius, intensity, falloff), clear color, debug lines/polylines in world space | [DeferredRenderer.h](https://github.com/MrJones16/Pyxis/blob/main/include/Renderer/DeferredRenderer.h), [DeferredRenderer.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Renderer/DeferredRenderer.cpp) |
| Sprites / quads | `DrawQuad` with texture/material, tint, UV bounds (for atlases), and normal strength | DefaultRenderer / DeferredRenderer |
| Text | TTF fonts, glyph atlas, text measurement | [Text.h](https://github.com/MrJones16/Pyxis/blob/main/include/Renderer/Text.h), [Text.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Renderer/Text.cpp) |
| UI | Clay layout. Module tree of containers, text, and (text) buttons with interaction handlers. | [UI.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/UI.h), [UI.cpp](https://github.com/MrJones16/Pyxis/blob/main/src/Renderer/UI.cpp), [include/UI/](https://github.com/MrJones16/Pyxis/blob/main/include/UI) |
| Profiling | Scope timers and a per-frame profiler | [Core.h](https://github.com/MrJones16/Pyxis/blob/main/include/Core/Core.h) |

## Not in the engine
- **Falling-sand simulation, chunks/world, PXBodies physics, saving:** live in Pyxel, which uses the Box2D and Snappy that Pyxis links.
- **Networking:** not built yet. GameNetworkingSockets is commented out in CMake; multiplayer is planned as input lockstep (which is what the fixed tick and deterministic EntityArchive ordering support).
- **Audio:** SDL audio is initialized, but there is no audio API.
