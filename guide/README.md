# The guide

One unit per milestone in the [roadmap](../ROADMAP.md), in the same order. Work through them in sequence: each unit assumes the code and the ideas from the ones before it.

## How to work through a unit

Every unit is one file with three parts.

1. The lesson. Read it top to bottom and do the assigned reading as you reach it. The reading is part of the unit. The lesson explains an idea and then sends you to the chapter or page that covers it in full.
2. The exercise. This is the milestone, and you build it yourself in the game repository. The unit gives hints and a way to check the result, and no solution. Code snippets in the lesson show each idea on a different example, so there is nothing to copy.
3. The quiz. When the exercise passes every step under "How to check your work", take the quiz before starting the next unit.

Each unit also lists what you need before starting, the concepts it covered, and further reading.

## How to use the quiz prompts

The last section of each unit is a prompt in a code block.

1. Open a new Claude session. Starting it inside the game repository is best, because the session can then read your code itself. In any other session it asks you to paste the code.
2. Copy the whole block and paste it as your first message. If you have earlier results in `PROGRESS.md`, paste them underneath, and the session may come back to old weak spots.
3. Answer in your own words, one question at a time. You may look at your own code. Looking things up defeats the purpose.
4. The session ends with a result: pass or not yet. There are no scores. You pass when you have explained every concept the unit lists. A wrong or vague answer gets one follow-up question, and a second miss on the same concept means not yet. The session then tells you what to review, and you retake the quiz later in a fresh session.

The prompts contain no answers, so reading one in advance tells you what will be asked about and nothing more.

## Saving results

Keep a file called `PROGRESS.md` in the root of the game repository. Each quiz ends with a short block like this, which you append to the file and commit:

```text
Unit: 0.1 A block
Date: 2026-12-14
Result: pass
Weak spots: none
```

Keep "not yet" results as well as passes. The weak spots they record are what the next quiz session uses to check whether an old gap has closed.

## Where the code goes

All code lives in the game repository, never in this one.

- Phase 0 uses one Cargo package called `warmup`. Its five units extend the same package, and it is thrown away afterwards.
- Phase 1 uses one Cargo package for the fly-around demo. Each unit builds on the program from the unit before. Commit at the end of every unit so that you can always get back to a working state.

## Phase 0: Rust warm-up

Small terminal programs in the game's vocabulary. Written for Rust 1.100, edition 2024.

| Unit | What you build | What it teaches |
|---|---|---|
| [0.1 A block](phase-0/0.1-a-block.md) | A program that defines block types and prints facts about each | Cargo, structs, enums, `match` |
| [0.2 A chunk](phase-0/0.2-a-chunk.md) | A 3D grid of blocks you can read and change by position | Vectors and arrays, ownership, borrowing |
| [0.3 A block registry](phase-0/0.3-a-block-registry.md) | Blocks looked up by name, with missing names handled | `HashMap`, `String` and `&str`, `Option` |
| [0.4 An inventory](phase-0/0.4-an-inventory.md) | Items added and removed, with errors for impossible requests | Methods, mutable references, `Result` |
| [0.5 Shared behaviour](phase-0/0.5-shared-behaviour.md) | One interface over several types, code in modules, tests | Traits, generics, modules, tests |

## Phase 1: fly-around demo

A throwaway prototype in Rust with wgpu and winit. Every unit puts something new on screen. The versions the phase targets are stated at the top of each unit.

| Unit | What you build | What it teaches |
|---|---|---|
| [1.1 A window](phase-1/1.1-a-window.md) | A window filled with one colour | Project setup, the event loop, connecting wgpu to a window |
| [1.2 A triangle](phase-1/1.2-a-triangle.md) | One coloured triangle | Shaders, vertex buffers, the render pipeline |
| [1.3 A coloured cube](phase-1/1.3-a-coloured-cube.md) | A slowly rotating cube with a colour per face | Index buffers, the depth buffer, 3D to 2D maths |
| [1.4 Fly camera](phase-1/1.4-fly-camera.md) | Flying around the cube with mouse and keyboard | Moving the viewpoint, input, frame timing |
| [1.5 Debug overlay](phase-1/1.5-debug-overlay.md) | A panel showing frame rate and camera position | Adding a library, drawing a second layer |
| [1.6 A textured cube](phase-1/1.6-a-textured-cube.md) | The cube with a block texture | Loading images, textures, samplers, texture coordinates |
| [1.7 One chunk](phase-1/1.7-one-chunk.md) | A 16×16×16 chunk drawn as one mesh | Storing blocks, generating a mesh from data |
| [1.8 Block types](phase-1/1.8-block-types.md) | Grass, dirt and stone with different textures | Texture arrays, per-face texture data |
| [1.9 Many chunks](phase-1/1.9-many-chunks.md) | A grid of chunks at a good frame rate | Chunk coordinates, managing many meshes |
| [1.10 Terrain](phase-1/1.10-terrain.md) | Hills and valleys from noise, different per seed | Procedural generation |
| [1.11 Sky and fog](phase-1/1.11-sky-and-fog.md) | A sky colour that distant terrain fades into | Fog in the shader |
