# Build and Setup

Pyxis builds as a **static library** (`Pyxis`) with CMake, and dependencies come from **vcpkg** in manifest mode. The repo has **no executable target and no submodules**. To run anything, you need a game that links the engine, such as Pyxel.

## Prerequisites
- **CMake ≥ 3.28** (presets file version 8)
- **Ninja**, which every preset uses as the generator
- A **C++23** compiler. The code uses `std::format`, `<bit>`, and `<span>`. The Linux presets select `clang`/`clang++`.
- **vcpkg** (https://github.com/microsoft/vcpkg). `CMakeLists.txt` picks a toolchain automatically, in this order:
  1. `$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake`
  2. Windows: `%USERPROFILE%/Documents/GitHub/vcpkg`, `%USERPROFILE%/vcpkg`, `C:/vcpkg`
  3. Linux/macOS: `~/.local/share/vcpkg`, `~/vcpkg`
  4. Otherwise, pass `-DCMAKE_TOOLCHAIN_FILE=...` yourself.
- A GPU and driver that SDL3 GPU supports (Vulkan / D3D12 / Metal). SDL3 is built with the `vulkan` feature.

## Dependencies (`vcpkg.json`, baseline `39344dff…`)
| Package | Used for |
|---|---|
| `sdl3` (features `vulkan`; Linux: `wayland`, `dbus`, `ibus`) | window, input, GPU, app callbacks |
| `sdl3-shadercross` | runtime HLSL → SPIR-V → backend shader compilation |
| `sdl3-image` | PNG texture loading |
| `sdl3-ttf` | font rasterization |
| `entt` | ECS |
| `glm` | math |
| `nlohmann-json` | serialization |
| `box2d` | physics. Passed on to games through `Pyxis::Pyxis`; Pyxel uses it for PXBodies |
| `snappy` | compression. Passed on through `Pyxis::Pyxis`; Pyxel uses it for chunk saves |

GameNetworkingSockets is commented out in `CMakeLists.txt` and is not in `vcpkg.json`. Networking isn't built yet (multiplayer is planned as input lockstep).

## Clone
```bash
git clone https://github.com/MrJones16/Pyxis.git
cd Pyxis
```

## Configure and build (CMake presets)
| Preset | CMAKE_BUILD_TYPE | Defines | Output dir |
|---|---|---|---|
| `x64-Debug` / `x64-Debug-Linux` | Debug | `PX_DEBUG`, `PX_ENABLE_ASSERTS` | `build/debug` |
| `x64-Release` / `x64-Release-Linux` | RelWithDebInfo | `PX_RELEASE` | `build/release` |
| `x64-Dist` / `x64-Dist-Linux` | Release | `PX_DIST` | `build/dist` |

The `-Linux` presets also set `VCPKG_TARGET_TRIPLET=x64-linux` and clang.

**Linux**
```bash
export VCPKG_ROOT=~/vcpkg        # optional if vcpkg sits in a default location
cmake --preset x64-Debug-Linux
cmake --build --preset x64-Debug-Linux
```

**Windows** (the presets set no compiler; use an MSVC-style toolchain, MSVC or clang-cl, from a Developer prompt with Ninja on PATH)
```bat
cmake --preset x64-Debug
cmake --build --preset x64-Debug
```

**macOS:** unsupported for now. There are no macOS presets and it is untested, although the CMake file defines `PX_PLATFORM_APPLE`.

## Using Pyxis from a game
1. Build and install Pyxis with its own package config:
   ```bash
   cmake --preset x64-Debug-Linux
   cmake --build --preset x64-Debug-Linux
   cmake --install build/debug --prefix <pyxis install dir>
   ```
   This installs `lib/libPyxis.a`, `include/`, and `lib/cmake/Pyxis/{PyxisConfig,PyxisTargets}.cmake`.
2. In the game's CMake:
   ```cmake
   find_package(Pyxis CONFIG REQUIRED)
   target_link_libraries(MyGame PRIVATE Pyxis::Pyxis)
   ```
   Configure the game with `-DCMAKE_PREFIX_PATH=<pyxis install dir>`. Box2D, EnTT, SDL3, Snappy and the other dependencies come along through `Pyxis::Pyxis`, so the game needs them available (e.g. via its own vcpkg manifest).
3. Define `Pyxis::Application* Pyxis::CreateApplication()` in the game. The engine provides `main`.
4. Copy the engine's shaders into the game's shaders folder. Assets aren't installed automatically, and the shaders compile at runtime. Pyxel works this way.

## Running
- The engine defines `main` itself, through `SDL_MAIN_USE_CALLBACKS` in `src/Core/Application.cpp`. The game provides `Pyxis::Application* Pyxis::CreateApplication()`.
- Asset paths are **relative to the working directory**: `assets/shaders/*.hlsl` and `assets/textures/white.png`. Engine assets aren't installed; the game keeps copies (see above).
- On Linux, the engine sets the SDL video-driver hint to `x11`. The `SDL_VIDEO_DRIVER` environment variable overrides it, e.g. `SDL_VIDEO_DRIVER=wayland`.
- Audio init is optional: the engine keeps running without an audio device.
- **(PR #2)** The GPU device runs in debug (validation) mode only in Debug builds. Set `PYXIS_GPU_DEBUG=1` or `=0` to override.
- To build the newest renderer API, check out the open PR branch: `git checkout AgentAssist` (PR #2, not merged). A game built against it also needs the matching Pyxel `AgentAssist` changes.
