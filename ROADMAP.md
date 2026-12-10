# Roadmap

The milestones for the voxel game, in order. Each one introduces one main idea and has a "done when" test. The decisions behind the plan are in [Decision 001](decisions/001-engine-language-and-graphics.md).

Phases 0 to 3 are planned in detail. Phases 4 to 8 are planned more loosely and can be done in any order once multiplayer works. The phases after that are only named, because what gets learned along the way will change them.

## Phase 0: Rust warm-up

Small terminal programs, written in the game's vocabulary. None of this is engine code.

| # | Milestone | Done when | Rust it covers |
|---|---|---|---|
| 0.1 | A block | A program defines a few block types and prints facts about each | Cargo, structs, enums, `match` |
| 0.2 | A chunk | A chunk holds a 3D grid of blocks, and you can read and change a block by position | Vectors and arrays, ownership, borrowing |
| 0.3 | A block registry | Blocks are looked up by name, and a missing name is handled without crashing | `HashMap`, `String` and `&str`, `Option` |
| 0.4 | An inventory | Items can be added and removed, and impossible requests return an error | Methods, mutable references, `Result` and error handling |
| 0.5 | Shared behaviour | Different kinds of things share one interface, the code is split into modules, and it has tests | Traits, generics, modules, tests |

## Phase 1: Fly-around demo

A throwaway learning prototype: one program, no multiplayer, no block editing. Every milestone puts something new on screen.

| # | Milestone | Done when | What it teaches |
|---|---|---|---|
| 1.1 | A window | A window opens and shows a solid colour | Project setup, the event loop, connecting wgpu to a window |
| 1.2 | A triangle | One coloured triangle is on screen | Shaders, vertex buffers, the render pipeline |
| 1.3 | A coloured cube | A cube with a different colour on each face, seen from a fixed viewpoint and slowly rotating | Index buffers, the depth buffer, the maths that turns 3D positions into 2D screen positions |
| 1.4 | Fly camera | You can fly around the cube with mouse and keyboard | Moving the viewpoint, input, frame timing |
| 1.5 | Debug overlay | A panel shows frame rate and camera position, using a debug-interface library | Adding a library, drawing a second layer over the scene |
| 1.6 | A textured cube | The cube shows a block texture in place of flat colours | Loading images, textures, samplers, texture coordinates |
| 1.7 | One chunk | A 16×16×16 chunk of blocks renders as one mesh, with hidden faces skipped | Storing blocks, generating a mesh from data |
| 1.8 | Block types | Grass, dirt and stone show different textures | Texture arrays, per-face texture data |
| 1.9 | Many chunks | A grid of chunks renders at a good frame rate | Chunk coordinates, managing many meshes |
| 1.10 | Terrain | Hills and valleys generated from noise, different for each seed | Procedural generation |
| 1.11 | Sky and fog | The sky has a colour and distant terrain fades into it | Fog in the shader |

The cube in 1.3 rotates so that the depth buffer can be checked before there is a camera to move. If 1.3 proves too big, it splits into "a flat square using an index buffer" and then "the cube".

From 1.5 onward, each milestone can add its own line to the debug overlay, such as chunk and triangle counts at 1.9.

After 1.11, two short pieces of writing: a one-paragraph pitch for the game, and notes on what to do differently. The notes feed Phase 2.

## Phase 2: The real foundation

A fresh start, with the client and server separated from the first line. Singleplayer runs as a local server inside the same program.

| # | Milestone | Done when |
|---|---|---|
| 2.1 | Three-part project | A shared world library, a client and a server exist as separate parts and all compile |
| 2.2 | Local server | The client gets its chunks by asking a server running inside the same program |
| 2.3 | Block registry | Blocks are defined in data files, and adding one needs no code change |
| 2.4 | Chunks follow the player | Chunks load ahead of you and unload behind you as you fly |
| 2.5 | Background work | Generating and meshing chunks happens on other threads, with no stutter while flying |
| 2.6 | Gravity and collision | The player falls, lands on the terrain and can't pass through blocks |
| 2.7 | Walking and jumping | Movement on the ground feels right |
| 2.8 | Crosshair | A small mark sits at the centre of the screen, the first 2D drawing over the 3D world |
| 2.9 | Targeting a block | The block you're looking at is outlined |
| 2.10 | Breaking blocks | Clicking removes the targeted block |
| 2.11 | Placing blocks | Clicking adds a block against the targeted face |
| 2.12 | Choosing a block | Number keys or the scroll wheel change which block you place, and the debug overlay shows the current choice |
| 2.13 | Hotbar | A row of slots with block icons at the bottom of the screen, with the selected one highlighted |
| 2.14 | Saving | The world is written to disk when you quit |
| 2.15 | Loading | Restarting brings back the world with your changes |

The hotbar uses icons only, so it doesn't need the game's own text rendering.

## Phase 3: Multiplayer

| # | Milestone | Done when |
|---|---|---|
| 3.1 | Separate programs | Client and server run as two programs on one machine, talking over the network |
| 3.2 | Second player connects | A second client joins and receives the world |
| 3.3 | Seeing each other | Each player sees the other as a simple shape that moves |
| 3.4 | Smooth movement | Other players glide between updates and don't jump |
| 3.5 | Shared edits | A block one player breaks or places changes for everyone |
| 3.6 | Address screen | On startup, a simple screen lets you choose between a local world and typing a server address to join |
| 3.7 | Dedicated server | The server runs on Linux with no graphics |
| 3.8 | Over the internet | A friend in another house connects, and a dropped connection is handled cleanly |

Until 3.6, the client connects to your own machine by default. The address screen is built with the debug-interface library from 1.5, and the main menu in Phase 7 replaces it.

Reaching 3.8 is the first big goal: friends playing together in a world built from nothing.

## Phase 4: Lighting

| # | Milestone | Done when |
|---|---|---|
| 4.1 | Face shading | Top, side and bottom faces have different brightness, so shapes read clearly |
| 4.2 | Corner shading | Inside corners and crevices are subtly darker (ambient occlusion) |
| 4.3 | Sunlight | Caves and overhangs are dark, and open ground is bright |
| 4.4 | Light-emitting blocks | A torch block lights its surroundings |
| 4.5 | Light updates | Breaking or placing a block updates the lighting around it |
| 4.6 | Day and night | The sun moves and brightness changes over time |

## Phase 5: See-through blocks and water

| # | Milestone | Done when |
|---|---|---|
| 5.1 | Cut-out blocks | Leaves show gaps you can see through |
| 5.2 | Glass | Translucent blocks draw correctly in front of and behind other things |
| 5.3 | Still water | Water blocks render as a translucent surface |
| 5.4 | Being in water | The player swims, and the view changes underwater |
| 5.5 | Flowing water | Water spreads when placed or released |

## Phase 6: Richer terrain

| # | Milestone | Done when |
|---|---|---|
| 6.1 | Caves | Tunnels and caverns exist underground |
| 6.2 | Biomes | Distinct regions such as plains, desert and mountains |
| 6.3 | Trees | Trees generate, including across chunk borders |
| 6.4 | Ores | Rarer blocks appear at depth |

## Phase 7: Interface

| # | Milestone | Done when |
|---|---|---|
| 7.1 | Text on screen | The game draws its own text |
| 7.2 | Inventory screen | A screen opens showing what you carry, and items can be moved |
| 7.3 | Main menu | Start a world or join a server from a menu |
| 7.4 | Chat | Players can type messages to each other |

## Phase 8: Sound

| # | Milestone | Done when |
|---|---|---|
| 8.1 | First sound | A sound plays when a block breaks |
| 8.2 | Footsteps | Walking sounds depend on the block underfoot |
| 8.3 | Positional sound | Sounds come from the right direction and fade with distance |
| 8.4 | Music | Background music plays |

## Later phases

Each of these is its own phase and gets broken into milestones when it is closer:

- Items and crafting
- Creatures
- Combat
- Skills
- Magic
- Lua modding
