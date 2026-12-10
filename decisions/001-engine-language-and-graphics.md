# Decision 001: custom engine in Rust with wgpu

Date: 9 December 2026

This records what was decided before any code was written, and why. The evidence is in two research documents:

- [Custom voxel engine feasibility](../reports/Custom%20voxel%20engine%20feasibility.md), with its notes in `research_notes/Custom voxel engine feasibility/`
- [Rust Vulkan options](../research_notes/Rust%20Vulkan%20options/rust_vulkan_options.md)

## The engine

**Build a custom engine.** No general-purpose engine (Unity, Unreal, Godot, Bevy) ships blocky voxel terrain or can replicate it over a network. In all of them, chunk storage, meshing, lighting, saves, world generation and terrain sync are still written by hand. An engine would supply the window, input, audio, UI and renderer backend, and that would remove most of the rendering and networking I want to learn.

Small libraries handle the platform layer: windowing, input, audio, maths, image loading. The renderer, the world, and the network protocol are written by hand.

Luanti was the one serious alternative. It is already a block game engine with multiplayer, but a game built on it is written in Lua and teaches nothing about rendering or netcode.

**The engine serves one game.** It has no goal of being reusable. Nothing gets built until the game needs it.

## Language: Rust

The feasibility report recommended C#, with Rust as runner-up and C++ third. I chose Rust.

What that choice accepts:

- Learning the borrow checker and graphics programming at the same time.
- Slower compile and iteration times than C#.
- Modding has to be designed by hand, since Rust has no equivalent of loading C# assemblies at run time.

What it gives: Cargo, which removes the build and dependency problems that put me off C++; the compiler ruling out data races in multithreaded chunk work; and Veloren as an open-source Rust voxel game to study.

## Graphics: wgpu

wgpu is a Rust library that implements the WebGPU standard. Despite the name, a game built on it is an ordinary native program. On Windows it translates to Vulkan or Direct3D 12, on Linux to Vulkan, and on macOS to Metal.

OpenGL was rejected because it is frozen, and starting on it would mean planning a port from day one.

Raw Vulkan through the `ash` crate was the other candidate. It hides nothing, but a first triangle takes about 980 lines against about 300 in wgpu, nearly all of it is `unsafe`, and there is no maintained Rust tutorial, so it would mean translating C++ tutorials while still learning Rust. wgpu has a current and complete tutorial, Learn Wgpu, and its concepts (pipelines, buffers, bind groups, render passes) carry over to Vulkan.

On performance, the research found that wgpu's overhead is on the CPU, estimated by a wgpu maintainer at 5 to 10% typically. For a voxel game the limit comes from the engine's own design (meshing, culling, batching chunks into few draw calls) well before it comes from the API. Nobody has published a voxel-specific measurement of wgpu against Vulkan, so this rests on reasoning as well as evidence.

Three rules follow from this choice:

- All graphics calls stay behind one renderer module with a narrow interface, so the renderer can be rewritten against Vulkan later without touching the rest of the engine.
- The wgpu version is pinned and upgraded deliberately. wgpu ships a breaking release about every three months.
- Learning raw Vulkan through `ash` stays open as a later project.

## The first milestone

A fly-around view of a small procedurally generated block world: a window, a camera, chunk meshing, textures, and noise-based terrain. It has no block breaking or placing and no multiplayer, and it runs as a single program.

This is a learning prototype. I expect to rewrite it.

## Multiplayer

Every block game in the research uses the same structure: a shared world library, a client, and a headless server, with singleplayer running as a local server. Adding that to a single-player codebase afterwards is a major rewrite.

The fly-around demo skips this split. The version that follows the demo adopts it from its first line.

The target is small groups of friends on a self-hosted server. Dedicated servers with 100 or more players are a stretch goal.

## Modding

Mods will be supported fully, at a later stage, through embedded Lua. Until then, one habit keeps that possible: blocks and items are defined as data in a registry and never hardcoded.

## The game

The long-term idea is an RPG with skills, magic, crafting and smithing, and combat. All of that comes much later. Once the fly-around demo works, I'll write a one-paragraph pitch to test engine decisions against.

Combat will make the netcode stricter than a building game needs, because the server has to validate hits. That affects nothing in the demo.

## How the work is done

- I write essentially all of the code. Claude explains Rust and general concepts and reviews what I write.
- A short Rust warm-up comes before the graphics work, with exercises framed in the game's vocabulary: a block type, a chunk of blocks, a block registry, an inventory.
- Milestones are small and focused. There is no time budget.
- The game lives in its own public repository. This repository stays a guide.
- The project is solo for now.
- Refactoring is expected. Before any full restart, I write down what the current code can't do and why a refactor won't fix it.
