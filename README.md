# When RLengine 8.0?

> **Target Release Window**: **Q1–Q2 2027**  
> **Previous Milestone**: [RLengine 7.2 (`v7.2.0`)](https://github.com/idkhowtoname23/RLengine-7.2) (Released November 2026)  
> **Architecture**: C++23 | Native Vulkan 1.3 + DirectX 12 + DirectX 11 Fallback | Rust (`rlengine-rs`) + Lua 5.4

---

## 🗓️ Development Timeline

**RLengine 8.0** is scheduled for **Q1–Q2 2027** as a unified next-generation release (no alpha split). It builds upon the verified dual-RHI foundation, SAT/Capsule physics, skeletal animation/2-Bone IK, and Blender-style editor of **RLengine 7.2**.

---

## 🚀 Planned Core Pillars for RLengine 8.0

> **Note:** The features listed below represent only the initial core roadmap for **RLengine 8.0** — **many additional features, tools, and architectural upgrades are still under wraps and will be announced later!**

### 1. 🖥️ Unified Cross-API RHI (Native Vulkan 1.3 + DX12 + DX11)
* **Native Vulkan 1.3 Backend**: Dynamic Rendering and Timeline Semaphores for native performance on Linux, SteamOS, Android, and Winlator/Turnip without DirectX-to-Vulkan translation overhead.
* **Single-Source HLSL Pipeline**: Unified `DXC` compilation from `.hlsl` to **DXIL** (DX12), **SPIR-V** (Vulkan 1.3), and **DXBC** (DX11 Fallback).

### 2. ⚡ GPU-Driven & Clustered PBR Rendering
* **Bindless Resources & `ExecuteIndirect`**: High-scale GPU-driven rendering with reduced CPU draw-call overhead.
* **Clustered Forward+ Lighting**: Scales from 16 dynamic lights to **hundreds** of active Point/Spot lights.
* **Modern Post-FX & Optional Raytracing**: SSAO, Screen-Space Reflections (SSR), Volumetric Fog, and optional DXR / Vulkan Raytracing on supported GPUs.

### 3. ⚙️ Physics 8.0, Character Controller & NavMesh AI
* **Convex Hull & Triangle Mesh Colliders**: GJK + EPA collision detection for arbitrary level geometry.
* **Character Controller**: Production-ready step-up, slope handling, and wall-sliding physics controller.
* **NavMesh & AI Pathfinding**: Scene navigation mesh generation, `NavAgentComponent`, A* pathfinding, and local obstacle avoidance.

### 4. 🦀 Sub-Engine System (Upgraded from 7.2.1), Rust Bridge (`rlengine-rs`), Material Graph & `.rlpak` Cook
* **Upgraded Modular Sub-Engine System**: Builds on the `ISubEngine` / `SubEngineManager` foundation introduced in **RLengine 7.2.1**, upgrading it with **hot-reloadable `.dll` / Rust `cdylib` sub-engines**, isolated per-sub-engine resource/render scopes, parallel dependency-aware sub-engine scheduling, and pluggable physics/AI solvers & custom render passes.
* **Rust C-ABI Scripting Bridge (`rlengine-rs`)**: Stable `extern "C"` ABI over ECS, Physics (`Raycast`, `ApplyImpulse`), Input, Audio, and Animation, paired with an idiomatic Rust wrapper crate and **hot-reloadable Rust `cdylib` (`.dll`) modules** alongside Lua 5.4.
* **Node-Based Material Graph**: Visual node shader editor generating live hot-reloadable HLSL.
* **Asset Cook & `.rlpak` Bundles**: BC7 texture compression and packed `.rlpak` archives for standalone game exports.

---

## 📊 Current Baseline: RLengine 7.2.1 (`v7.2.1`)
Verified on **NVIDIA GeForce RTX 5060** (1600x900, DirectX 12, VSync OFF):
* **50,001 Entities**: `707.33 FPS` (`1.415 ms`)
* **100,001 Entities**: `416.64 FPS` (`2.406 ms`)
* **1,000,001 Entities**: `41.70 FPS` (`24.212 ms`)
