# Existing game engines and their support for Minecraft-style block/voxel games (as of December 2026)

Research date: 2026-12-09. Scope: desktop only (Windows, Linux, macOS). Focus on blocky voxels. Anything dated before 2025 is flagged "(older, may be stale)". Where a claim rests only on a search-result snippet or a secondary source, that is stated.

## 1. Unity, Unreal, Godot, Bevy: what each provides and where each fights you

### Takeaway
None of the four engines has built-in blocky voxel terrain; each gives you rendering, input, audio, UI, asset pipeline and a runtime mesh API, and leaves chunk storage, meshing, lighting, saving and world sync to you or a plugin. Godot (with the godot_voxel module) and Bevy (with Avian's voxel colliders and a few small crates) have the most relevant blocky-voxel building blocks; Unity has the best-documented multithreaded mesh API; Unreal has the largest built-in world coordinates but the weakest blocky-voxel ecosystem.

### Cited Findings

**Unity**
- Unity's `Mesh.AllocateWritableMeshData` returns a `MeshDataArray` of writable `MeshData` structs that can be accessed from any thread; you set layouts with `SetVertexBufferParams` / `SetIndexBufferParams` and apply with `ApplyAndDisposeWritableMeshData`, which performs very little validation. Docs note allocation has overhead, so allocating several MeshData in one call is more efficient. Docs now exist for versions labelled 6000.0 through 6000.7 and 7000.0. — [Unity docs: AllocateWritableMeshData](https://docs.unity3d.com/ScriptReference/Mesh.AllocateWritableMeshData.html), [Unity docs: MeshData](https://docs.unity3d.com/ScriptReference/Mesh.MeshData.html)
- Unity's 2020.1 MeshData design document reports a benchmark merging scene meshes: 0.75 s for 4.6M vertices on the main thread versus 0.08 s with Jobs + Burst + the MeshData API (older, 2020; a single non-voxel benchmark; from a search summary of the doc). — [Unity MeshData design doc](https://docs.google.com/document/d/1QC7NV7JQcvibeelORJvsaTReTyszllOlxdfEsaVL2oA/export?format=pdf)
- `Mesh.SetVertexBufferData` gives direct access to the vertex buffer "with minimal validation or data conversion overhead"; Unity forum advice for voxel chunks is to avoid managed-array allocation and GC per mesh update. — [Unity docs: SetVertexBufferData](https://docs.unity3d.com/ScriptReference/Mesh.SetVertexBufferData.html), [Unity Discussions thread](https://discussions.unity.com/t/voxel-chunk-not-rendering-properly/1719479)
- vektor-voxels, a cubic-voxel research framework developed with Unity 6000.2.2f1, uses a custom thread pool, flood-fill RGB sun/block lighting baked into packed vertex data, and greedy meshing that "does not function with smooth lighting". Its README says voxel collision was minimised because "This was necessary to get around PhysX stuttering when loading in new chunks rapidly", and that the world "is still limited in size as a robust virtual-memory, cache, and streaming system for chunks has yet to be implemented." — [vektor-voxels README](https://github.com/VektorKnight/vektor-voxels)
- Two search-result summaries attribute to the same author the conclusion that voxel games are "just not viable in engines such as Unity/Unreal without significantly limiting scope and/or significant changes/workarounds within the engines themselves" and that "PhysX really hates updates to static mesh geometry". A direct fetch of the current README did not find the "not viable" sentence, so treat it as possibly removed or from an older revision. — [vektor-voxels](https://github.com/VektorKnight/vektor-voxels)
- From Unity 6.3, Havok Physics is no longer included with Pro/Enterprise/Industry plans. — [Unity pricing updates](https://unity.com/products/pricing-updates)

**Unreal Engine**
- UE5 Large World Coordinates (double precision) are enabled by default since 5.1; Epic's docs give the default `WORLD_MAX` as 88 million km, and warn the value may change and may exhibit stability issues. — [Epic docs: Large World Coordinates](https://dev.epicgames.com/documentation/unreal-engine/large-world-coordinates-in-unreal-engine-5), [Epic docs: LWC conversion guidelines](https://dev.epicgames.com/documentation/unreal-engine/large-world-coordinates-project-conversion-guidelines-in-unreal-engine-5)
- Forum users building blocky worlds favour the third-party RealtimeMeshComponent over the built-in ProceduralMeshComponent (PMC); the RMC project claims 50%+ memory reduction versus PMC (project's own claim) and its Core version on Fab lists support for UE 5.5 to 5.8. — [RealtimeMeshComponent listing (via docsearch index)](https://docsearch.algolia.com/mcp/docs/repo/triaxis-games/realtimemeshcomponent), [UE forum: Runtime Mesh Component](https://forums.unrealengine.com/t/runtime-mesh-component/66022/226)
- Reported pain points in UE blocky-voxel threads: one Actor per chunk; CPU-to-GPU sync described as slow because it needs "2 copy and 2 conversion operations"; occlusion/visibility cost with many PMC chunks; 16x16x256 chunks causing hitches where 16x16x16 was smooth (forum posts of mixed age, several pre-2022, may be stale). — [UE forum: Voxel Engine by ProceduralMesh](https://forums.unrealengine.com/t/voxel-engine-by-proceduralmesh-too-much-calculations/62672), [UE forum: VisibilityCommands](https://forums.unrealengine.com/t/visibilitycommands-takes-too-much-time/222195), [UE forum: How to Optimize Minecraft-Style Chunk Loading](https://forums.unrealengine.com/t/how-to-optimize-minecraft-style-chunk-loading-in-ue/2680515)

**Godot**
- Stable docs are for Godot 4.7. Godot 4.6 (January 2026) made Jolt the default 3D physics engine for new projects and Direct3D 12 the default renderer on Windows. — [Godot docs: Large world coordinates](https://docs.godotengine.org/en/stable/tutorials/physics/large_world_coordinates.html), [Godot 4.6 release page](https://godotengine.org/releases/4.6/)
- Godot's recommended single-precision range from the origin: about 2048 to 4096 units for first-person 3D, 4096 to 8192 for third-person, up to 32768 to 65536 for "any 3D game"; beyond that double precision is usually required. — [Godot docs: Large world coordinates](https://docs.godotengine.org/en/stable/tutorials/physics/large_world_coordinates.html)
- Double precision in Godot requires recompiling the editor and all export templates with `precision=double`; GDExtensions must be rebuilt for it (incompatible API); server and clients should use the same build type; triplanar materials, some shader modes and GPU particles do not gain precision; it carries a performance and memory penalty. Origin shifting is named as the alternative. — [Godot docs: Large world coordinates](https://docs.godotengine.org/en/stable/tutorials/physics/large_world_coordinates.html)
- In GDScript, `float` is 64-bit but `Vector3` is 32-bit in standard builds. — [Godot docs: Large world coordinates](https://docs.godotengine.org/en/stable/tutorials/physics/large_world_coordinates.html)
- A guide surfaced in search states Godot has no voxel terrain in the core engine (secondary source). — [neta.art voxel engines guide](https://neta.art/use-cases/en/voxel-game-engines)
- C# (.NET) in Godot 4: sources agree desktop works and web export is experimental as of mid-2026 (secondary sources). — [Godot docs FAQ](https://docs.godotengine.org/en/stable/about/faq.html), [oflight Godot 2026 guide](https://www.oflight.co.jp/en/columns/godot-engine-complete-guide-2026)

**Bevy**
- Release cadence in 2026: Bevy 0.18 on 13 January 2026, 0.19 on 19 June 2026, 0.20 on 8 October 2026. Bevy is still pre-1.0 with breaking releases roughly every 3 to 5 months. 0.19 notes say a first-party `.bsn` scene asset loader is not yet shipping and the release "focuses on the code-driven workflow". — [Bevy 0.18](https://bevy.org/news/bevy-0-18/), [Bevy 0.19](https://bevy.org/news/bevy-0-19/), [Bevy 0.20](https://bevy.org/news/bevy-0-20/)
- Avian (the main ECS-native physics engine for Bevy) added voxel colliders in 0.4 "for efficient representation of Minecraft-like worlds and other volumetric data", and supports Bevy 0.20; its `f64` feature uses double precision for body positions and world-space coordinates. — [Avian 0.4 blog post](https://joonaa.dev/blog/09/avian-0-4), [Avian releases](https://github.com/avianphysics/avian/releases)
- One Rust developer's criticism (not voxel-specific): with Bevy "you have to do everything Bevy's way"; another report says Bevy's wgpu usage runs everything through one queue (opinions, 2024 to 2025). — [Rust users forum: Game dev in Rust, a year later](https://users.rust-lang.org/t/game-dev-in-rust-a-year-later/123522)

### Inferences
- Per-chunk engine objects (GameObject + MeshFilter + MeshCollider in Unity, Actor + mesh component in Unreal, Node + ArrayMesh + collision shape in Godot) are the common friction point: the engines' scene and physics systems are designed for a modest number of long-lived objects, while a block game creates and destroys thousands of meshes continuously. The sources above show developers responding by bypassing engine physics for terrain (vektor-voxels; godot_voxel's "alternative fast Minecraft-like collision system").
- Coordinate precision is a solved problem only in Unreal (default doubles). Godot needs a custom engine build; Unity has no documented built-in double-precision transforms in the sources found, so a floating origin is the usual route; Bevy relies on third-party crates plus Avian's f64 mode.
- For this developer's background, Unity (C#) and Godot (GDScript/C#) have the gentlest language ramp; Unreal means C++ with a large framework; Bevy means Rust with frequent breaking upgrades and no shipped visual editor, which matters less for a procedurally generated block game than for an authored-level game.
- Engine-provided lighting (real-time GI, shadow maps) does not replace Minecraft-style flood-fill block/sky light; every blocky project found (vektor-voxels, godot_voxel's baked AO) computes its own per-voxel lighting and bakes it into vertices.

### Gaps
- No authoritative per-engine benchmarks were found for blocky chunk meshing throughput, mesh upload cost, or collider bake cost (`Physics.BakeMesh` in Unity, Chaos cooking in Unreal, Jolt in Godot). Evidence is anecdotal.
- Memory overhead per chunk object in each engine: no measured figures found.
- Unity: no source found in this session on the status of built-in large-world/double-precision transforms, on DOTS/Entities suitability for voxel worlds, or on what "Unity 7000.0" docs correspond to in release terms.
- Unreal: nothing found on Chaos physics behaviour with frequently rebuilt chunk collision, or on dedicated-server workflow specifics for a voxel world (source build is commonly required for dedicated servers; not verified here).
- Godot: no source fetched on ArrayMesh/RenderingServer thread-safety details or GDScript meshing speed. Headless/dedicated-server export documentation was not located in this session.
- Bevy: `big_space` (floating origin crate) status and compatibility with Bevy 0.20 not verified; Bevy editor status not verified.

## 2. Voxel-specific plugins and frameworks: maturity, licence, cost, blocky versus smooth

### Takeaway
Zylann's godot_voxel is the only actively maintained, free, blocky-capable terrain framework found for a general-purpose engine, but its multiplayer is experimental and it needs either a custom Godot build or a less-tested GDExtension. Unreal's Voxel Plugin 2 is smooth-terrain oriented and still in preview builds; Unity's main option is the paid Voxel Play 4 asset; Bevy has only small crates with significant gaps.

### Cited Findings

**godot_voxel (Voxel Tools for Godot, Zylann)**
- MIT licence; about 4.3k stars, 5,057 commits, 251 open issues; described as "A C++ module/extension for creating volumetric terrains in Godot Engine 4"; volunteer, non-profit project. — [godot_voxel GitHub](https://github.com/Zylann/godot_voxel)
- Latest release 1.7 dated 20 August 2026; 1.6 on 4 February 2026; 1.5 on 16 September 2025; 1.7.1 in development on master. — [Voxel Tools changelog](https://voxel-tools.readthedocs.io/en/latest/changelog/)
- Supports both blocky (Minecraft-style, multiple materials, baked ambient occlusion) and smooth (Transvoxel with LOD) terrain; infinite paged worlds; custom generators and streams; 8-bit or 16-bit voxel channels; integration with Godot physics plus "an alternative fast, Minecraft-like collision system"; instancing of foliage. — [godot_voxel GitHub](https://github.com/Zylann/godot_voxel)
- Recent blocky-specific work: `VoxelMesherBlocky` usable with `VoxelLodTerrain` and experimental shadow occluders (1.3, Aug 2024); basic fluid models in blocky mesher (1.4, Mar 2025); tint mode for blocky meshing (1.5); `tags_mask` on `VoxelBlockyModel` and ZSTD save compression (1.6). — [Voxel Tools changelog](https://voxel-tools.readthedocs.io/en/latest/changelog/)
- README roadmap still lists as not done: multiplayer synchronisation, level of detail for blocky voxels, smooth voxel texturing. — [godot_voxel GitHub](https://github.com/Zylann/godot_voxel)
- Multiplayer is "experimental": supported on `VoxelTerrain` only (not `VoxelLodTerrain`); server-authoritative via `VoxelTerrainMultiplayerSynchronizer` and Godot high-level RPCs; docs note sending large voxel volumes over Godot's UDP RPCs may be slow, and that client-side caching, block versioning, client-requested blocks and block diffing are unexplored. The docs assume you already understand multiplayer programming. — [Voxel Tools multiplayer docs](https://voxel-tools.readthedocs.io/en/latest/multiplayer/)
- Distribution: a Module edition shipped as a custom Godot build plus custom export templates, or a GDExtension for official Godot 4.4.1+. GDExtension caveats: no FastNoise2, less tested, development builds may crash. GDExtension platforms: Windows x86_64, Linux x86_64, macOS universal, iOS, Android. — [Voxel Tools: getting the module](https://voxel-tools.readthedocs.io/en/latest/getting_the_module/)
- C# with godot_voxel: Module edition C# builds "no longer work out of the box" (you generate the SDK yourself); via GDExtension, classes are reachable only through `call`/`get`/`set`/`ClassDB.instantiate` with no typed API. — [Voxel Tools: getting the module](https://voxel-tools.readthedocs.io/en/latest/getting_the_module/)

**Voxel Plugin (Unreal)**
- Voxel Plugin 2 docs list "2.0p8 (latest)" plus a "2.0p8 - v2 (beta)" entry, state "Voxel Plugin 2.0 is actively being developed and can be buggy at times", and target Unreal Engine 5.6 and 5.7 only. — [Voxel Plugin 2 docs](https://docs.voxelplugin.com/)
- Licence: $349 perpetual (plus tax), with one year of feature updates and three years of bug fixes and Unreal upgrades; shareable within a project team rather than per-seat; projects with a budget over $100k USD need a custom licence; sold directly rather than via the marketplace; free upgrade for Voxel Plugin 1 owners but the two versions are not compatible. — [Voxel Plugin licensing](https://docs.voxelplugin.com/resources/licensing)
- Blocky support is unclear and sources conflict: a third-party blog says that when migrating from v1 "some workflows, such as cubic setups or MagicaVoxel imports, are no longer supported" — [Jettelly](https://jettelly.com/blog/voxel-plugin-advanced-voxel-worlds-in-unreal-engine); the official docs sidebar has a "Flat Normals & Blocky Rendering" article under Materials, which is a rendering style rather than a block-grid data model — [Voxel Plugin 2 docs](https://docs.voxelplugin.com/); low-quality aggregator pages mention an "experimental Minecraft-style cubic renderer".
- Marketing for Voxel Plugin 2 centres on runtime Nanite and Lumen, tessellation, splines, sculpting, PCG and shaping terrain with meshes (smooth terrain features). — [80.lv announcement](https://80.lv/articles/voxel-plugin-2-for-unreal-engine-5-announced/)
- Other Unreal options seen: the community "UnrealVoxel" blocky project (forum thread, old) and "VoxelWeaver" (GPU-accelerated biomes/caves plugin); neither verified for maturity. — [UE forum: UnrealVoxel](https://forums.unrealengine.com/t/unrealvoxel-blocky-minecraft-like-infinite-world-download/66327?page=7), [UE forum: VoxelWeaver](https://forums.unrealengine.com/t/voxelweaver-a-voxel-plugin-for-gpu-accelerated-biomes-caves-and-infinite-worlds/2277063)

**Unity assets**
- Voxel Play (Kronnect) is the main cube-based sandbox asset: "a procedural, fast, sandbox environment based on cubes" covering sky, terrain, water, vegetation, physics, world interaction, UI and inventory. — [Kronnect Voxel Play introduction](https://kronnect.freshdesk.com/support/solutions/articles/42000001704-introduction)
- Voxel Play 2 and Voxel Play 3 are deprecated on the Asset Store; the replacement is Voxel Play 4 (version 52.1 named on the VP3 page). Listed price $149.99 (seen discounted to $74.99). — [Voxel Play 3 listing](https://assetstore.unity.com/packages/tools/game-toolkits/voxel-play-3-310775), [Voxel Play 4 integration listing](https://assetstore.unity.com/packages/tools/integration/voxel-play-4-integration-game-creator-2-396362)
- The only multiplayer material found for Voxel Play is the "Pirates of Voxel Play" sample using Mirror, which requires Voxel Play 2 and does not support Voxel Play 3. — [Pirates of Voxel Play listing](https://assetstore.unity.com/packages/templates/systems/pirates-of-voxel-play-189096)
- Cheaper Unity listings exist (Voxelica $50, Voxel Sandbox System $29.99); feature sets not verified. — [Asset Store listing](https://assetstore.unity.com/packages/slug/162883), [Voxel Sandbox System](https://assetstore.unity.com/packages/tools/utilities/voxel-sandbox-system-353644)

**Bevy crates**
- bevy_voxel_world: MIT/Apache dual licence; blocky only ("Half-slabs are not" supported); procedural layer plus in-memory `HashMap` of modified voxels; multithreaded meshing via block-mesh-rs using the "simple" algorithm, not greedy; up to 256 material types; raycasting; multiple worlds. Stated limitations: hard-coded assumptions, performance not prioritised, memory may grow with large spawn distance. No mention of LOD, on-disk persistence, multiplayer or lighting. — [bevy_voxel_world (fork README)](https://github.com/dtaralla/bevy_voxel_world)
- A crate mirror lists bevy_voxel_world 0.13 for Bevy 0.17 and newest version 0.14.0 updated 2025-11-21; no evidence found of a Bevy 0.20-compatible release. — [rust-digger](https://rust-digger.code-maven.com/crates/bevy_voxel_world)
- Other crates: block-mesh-bgm 0.2.0 (binary greedy mesher compatible with block-mesh API); bevy_meshem (pre-release meshing crate); voxy (depends on Bevy 0.14, stale). — [block-mesh-bgm](https://docs.rs/crate/block-mesh-bgm/0.2.0), [bevy_meshem](https://github.com/Adamkob12/Meshem), [voxy](https://docs.rs/crate/voxy/latest)

### Inferences
- godot_voxel covers roughly: chunk storage, paging, blocky meshing with AO, basic fluids, save streams, simple collision. It does not cover: production multiplayer sync, game-level block registry semantics (block entities, ticking, inventories), flood-fill dynamic light as in Minecraft (only baked AO is documented in the README), or mod loading.
- Using godot_voxel couples you to one volunteer maintainer's C++ codebase and to a custom engine build (or a less-tested extension). If double precision is also needed, that implies a custom double-precision Godot build with the module compiled in.
- Voxel Plugin 2 is a poor fit for a Minecraft-style game: smooth-terrain focus, preview status, and at best ambiguous cubic support.
- Bevy crates lag Bevy releases; with three breaking Bevy releases in 2026, depending on small voxel crates means either pinning an old Bevy or maintaining forks. In practice a Bevy block game means writing the voxel layer yourself and using Bevy for windowing, rendering, ECS, assets and (via Avian) voxel collision.

### Gaps
- Could not confirm from an official source whether Voxel Plugin 2 has any true cubic/block-grid mode in 2.0p8.
- Voxel Play 4: full feature list, Unity 6 compatibility details, render pipeline support, multiplayer story, source-code access and last update date were not retrieved.
- godot_voxel: no data found on real shipped block games using it, or on maximum practical view distance and server player counts.
- Bevy: did not verify the upstream (splashdust) bevy_voxel_world's latest release date or Bevy 0.20 support.

## 3. Voxel-specific engines and platforms where the engine is already a block game

### Takeaway
Luanti is the only open, actively released block-game engine suitable as a base, at the cost of Lua-only server-side scripting, a hard-coded feel, and an LGPL fork if you want a standalone branded game. Hytale (released January 2026) and Vintage Story are modding platforms for their own games, not licensable engines for an original standalone title.

### Cited Findings

**Luanti (formerly Minetest)**
- Actively released: 5.15 in January 2026 (rendering performance gains via a modern OpenGL feature), 5.16 in May 2026 (game aliases so games can be renamed), 5.17.0 on 21 August 2026. — [Luanti blog 5.16](https://blog.luanti.org/2026/05/24/5.16-released/), [Luanti blog 5.17.0](https://blog.luanti.org/2026/08/21/5.17.0-released/), [GamingOnLinux on 5.15](https://www.gamingonlinux.com/2026/01/luanti-formerly-minetest-v5-15-brings-ui-improvements-mod-upgrades-and-a-big-performance-boost)
- Licence: LGPL 2.1 "and others". Selling games is allowed if you comply; modifications to the engine must have source published. — [Luanti FAQ](https://docs.luanti.org/about/faq/)
- Standalone distribution outside the Luanti launcher "is not officially supported in the engine" and requires maintaining a rebranded fork. — [Luanti FAQ](https://docs.luanti.org/about/faq/)
- Scripting is Lua on LuaJIT (Lua 5.1 based); other languages only via transpiling or embedding your own interpreter. — [Luanti FAQ](https://docs.luanti.org/about/faq/)
- Mods run only on the server; client-side mods are "very limited and require to be manually installed"; server-sent client-side modding is not fully implemented. Scripts cannot check arbitrary keys; node textures cannot be changed on the fly. — [Luanti limitations](https://docs.luanti.org/for-creators/limitations/)
- World is a cube of about 60,000 nodes per side (default range −30912 to 30927 on each axis; mapgen limit max 31000). — [Luanti world boundaries](https://docs.luanti.org/for-players/world-boundaries/)
- Threading: client and server run in different threads; server map generation in worker threads but limited to one by default; client meshing in worker threads. Rendering uses IrrlichtMt (the project's Irrlicht fork), with plans to move toward SDL2 and a custom pipeline. — [Luanti FAQ](https://docs.luanti.org/about/faq/)
- Official console releases are not possible due to NDA/LGPL conflict; no iOS App Store release for licence reasons. — [Luanti FAQ](https://docs.luanti.org/about/faq/)

**Hytale platform**
- Modding is entirely server-hosted: Java `.jar` server plugins, JSON data assets (blocks, items, NPCs, worldgen, loot), art assets via Blockbench, and save files/prefabs. "we don't intend to support any client mods." No text scripting: "We do not have text-based scripting and we do not intend to add it"; visual scripting is planned. — [Hytale Modding Strategy and Status (Nov 2025)](https://hytale.com/news/2025/11/hytale-modding-strategy-and-status)
- The same post admits gaps: "we are missing years of development time that we now need to compress into months", documentation gaps, three UI frameworks in use (consolidating on NoesisGUI), and "we cannot guarantee data integrity." — [Hytale Modding Strategy and Status](https://hytale.com/news/2025/11/hytale-modding-strategy-and-status)
- Shared Source: announced 22 June 2026, covering full server source, protocol and all assets on GitHub, with access modelled on Epic's Unreal source programme (valid game licence plus accepting programme terms). The Escapist describes initial access going to select/trusted creators; the client is not covered. — [Hypixel Studios on X](https://x.com/Hypixel/status/2069162358510076105), [The Escapist](https://www.escapistmagazine.com/news-hytale-releases-server-source-code-assets-shared-source-programme/)
- EULA: players may distribute and monetise their own mods; redistributing game files is prohibited (via Wikipedia's summary of the EULA). — [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale), [Hytale EULA](https://hytale.com/eula)
- Server plugins target Java 25 (secondary sources). — [hytalemodding.dev](https://hytalemodding.dev/en/docs/established-information/server/content-categories/plugin)

**Vintage Story engine**
- Engine is custom-built in C#; the official site says the game is "powered by our own cross-platform game engine". Wikipedia describes it as C# with OpenTK and a fork of the ManicDigger engine (not confirmed by an official source found here). — [Vintage Story press kit](https://www.vintagestory.at/presskit.html/), [Wikipedia: Vintage Story](https://wikipedia.com/wiki/Vintage_Story)
- Engine code lives in VintageStoryLib.dll and VintageStoryApi.dll; the game itself is built as three mods (essentials, survival, creative) that are on GitHub under a readable-source licence. Single player runs a server instance on a separate thread with a client connected through memory. — [VS wiki: Understanding the VS Engine](https://wiki.vintagestory.at/index.php/Modding:Understanding_the_VS_Engine)
- The API repo states: "This is proprietary software owned by Anego Studios. All rights reserved", readable and usable as a basis for mods of Vintage Story. — [anegostudios/vsapi](https://github.com/anegostudios/vsapi)

### Inferences
- Luanti is closest to "an engine that is already a block game": networking, chunk storage, meshing, lighting, map database, mod loading and dedicated server (Linux first-class) all exist. The trade-offs for an original game are the Lua 5.1 server-only scripting model, inability to run custom client code without forking C++, a fixed world size, a dated renderer, and the need to maintain an LGPL engine fork to ship a standalone branded product (engine changes must be published; game Lua code and assets can carry their own licences per the FAQ's framing, but this was not explicitly confirmed).
- Hytale offers the richest block-game platform (Java plugins, server source visible), but anything built on it is a Hytale mod/server: players must own Hytale, the client is closed and unmoddable, and the licence prohibits redistributing game files. It cannot be the base for an independently sold game.
- Vintage Story is likewise a mod platform only; its engine is proprietary and not offered for standalone games.
- Architecturally, all three (and Minecraft) converge on the same pattern: single player is a local server; game content is implemented as server-side mods over a thin engine. That is a design reference for a custom engine with mod support.

### Gaps
- No documented maximum or typical-large player count for Luanti servers was found; no benchmark for ~100 concurrent players. Whether server-side Lua is single-threaded was not confirmed from official docs in this session.
- Whether a proprietary game (closed Lua/assets) on an unmodified or forked Luanti engine is clearly permitted was not stated in the FAQ.
- Exact terms of the Hytale Shared Source licence (derivative works, forks, standalone use) were not retrieved; whether general access has opened beyond selected creators by December 2026 is unverified.
- No sources retrieved for other candidates (Terasology, ClassiCube, Minecraft itself as a modding platform via Fabric/NeoForge, Roblox/Core-style platforms).

## 4. Shipped or notable block/voxel games, the engines they used, and what developers said

### Takeaway
The best-known block games run on custom engines (Minecraft-lineage, Hytale, Vintage Story, Teardown, Veloren, Cube World, Enshrouded); Unity hosts some shipped voxel games (7 Days to Die; Eco's client), usually with a custom server. Hytale's history is the sharpest data point: a three-year C++ engine rewrite was abandoned in November 2025 in favour of the original C# client / Java server "Legacy Engine", which shipped to early access on 13 January 2026.

### Cited Findings

**Hytale (engine status verified)**
- Development began in 2015 with a C# client and Java server. A C++ engine rewrite started around 2022. — [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale), [Hytale Summer 2022 Development Update](https://hytale.com/news/2022/7/summer-2022-development-update)
- Riot cancelled the game and closed Hypixel Studios on 23 June 2025; Simon Collins-Laflamme reacquired it in November 2025. — [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale)
- Official statement: "We've made the decision to abandon the Cross-platform Engine and return to the Legacy Engine." The C++ engine had been in development about three years, lagged on gameplay, and was estimated to need about two more years before early access; the Legacy Engine "is playable now" and "lets us build a game rather than an engine." — [Hytale is saved! (Nov 2025)](https://hytale.com/news/2025/11/hytale-is-saved)
- Legacy Engine is C#/Java and was PC-only; Windows first, Linux and Mac "attempted"; more than 30 developers rehired; server source promised. — [Hytale is saved!](https://hytale.com/news/2025/11/hytale-is-saved)
- Early access released 13 January 2026 for Windows, macOS and Linux at US$20 base; surpassed one million players shortly after launch; Chapter 1 update posted October 2026. — [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale), [Hytale: Chapter I](https://hytale.com/news/2026/10/chapter-i-out-of-the-breach)
- Current status as of December 2026: custom engine, C# client (closed) plus Java server (shared source since mid-2026). Not built on Unity, Unreal or any general-purpose engine. — [Hytale Modding Strategy and Status](https://hytale.com/news/2025/11/hytale-modding-strategy-and-status), [Hypixel Studios on X](https://x.com/Hypixel/status/2069162358510076105)

**Vintage Story**
- Tyron left Hypixel in February 2016 and began building a new engine; in a 2020 forum post he said he generally shies away from large libraries/frameworks like Unity and codes as much as he can himself; the studio says a custom engine "allows us to tailor the engine exactly to our needs while still keeping hardware requirements low". — [Vintage Story About Us](https://www.vintagestory.at/aboutus.html/), [Vintage Story forum interview](https://www.vintagestory.at/forums/topic/2347-interview-with-the-great-tyron-developer-of-the-vintage-story)

**Teardown**
- Custom engine by Dennis Gustafsson, started 2017 after Mediocre wound down; objects are voxel volumes on a regular grid "and the whole engine has been built around that". Multiplayer could not sync destruction by sending voxel data ("simply too much data") and relies partly on determinism. He is building a new voxel engine for future projects. (Teardown is small-volume destructible voxels, not Minecraft-style blocks.) — [80.lv: Teardown multiplayer and destruction tech](https://80.lv/articles/teardown-developer-breaks-down-multiplayer-and-voxel-destruction-tech), [80.lv: new voxel engine](https://80.lv/articles/teardown-creator-is-working-on-a-new-voxel-engine), [Acko.net frame teardown](https://acko.net/blog/teardown-frame-teardown/)

**Veloren**
- Open-source Rust voxel RPG with its own engine, rewritten from scratch once; renderer uses wgpu directly rather than a third-party engine (second point from a secondary summary). — [Veloren book](https://book.veloren.net/print.html), [rustutils: Veloren](https://rustutils.com/tools/veloren/)

**Cube World**
- Wollay (Wolfram von Funck) is reported to be building a custom Vulkan engine from scratch for the newer Cube World work instead of using Unreal, for full control over rendering, lighting and memory (secondary news source). Cube World intentionally lacks sandbox building/destruction. — [ConsolePCGaming](https://consolepcgaming.com/cube-world-dev-builds-custom-vulkan-engine-for-total-control), [Wikipedia: Cube World](https://www.Wikipedia.org/wiki/Cube_World)

**Enshrouded**
- Keen Games built custom voxel technology (the "Holistic" engine) to allow terrain sculpting; secondary analysis notes this "imposes major optimization and data management challenges". Smooth-ish voxels, not blocks. — [GamingTrend preview](https://gamingtrend.com/previews/enshrouded-preview-voxels-pickaxes-and-wingsuits/), [foro3d analysis](https://foro3d.com/en/2026/march/technical-analysis-of-the-holistic-engine-from-enshrouded.html)

**7 Days to Die**
- Built on Unity (community reports of Unity 2020.3 around Alpha 20); performance has long been described as a weak point (GamingOnLinux; forum posts). No developer statement on Unity's limits was found. — [Steam discussion](https://steamcommunity.com/app/251570/discussions/0/4039228371164233575), [GamingOnLinux](https://www.gamingonlinux.com/2019/10/the-survival-game-7-days-to-die-has-a-huge-new-experimental-release-out/comment_id=166201)

**Eco**
- The dedicated server is a standalone .NET application (runs on Linux distributions supporting .NET), separate from the Unity client; modding uses Unity for new objects/items/blocks and C# plugins for server behaviour. — [Eco wiki: Server on Linux](https://wiki.play.eco/en/Server_on_Linux), [IndieDB: How modding works in Eco](https://www.indiedb.com/games/eco-global-survival-game/news/how-modding-works-in-eco)

### Inferences
- Among successful block games, the simulation/server side is custom everywhere, including where a commercial engine renders the client (Eco). General-purpose engines appear as a client/rendering shell at most.
- Hytale's reversal is direct evidence for two things: (a) a C#/Java custom stack is adequate for a million-player-scale block game on PC, so C++/Rust is not mandatory; (b) rewriting an engine mid-project cost a well-funded team about three years with nothing shippable. The team's own phrase, "build a game rather than an engine", is the central risk for a solo developer choosing a custom engine.
- Vintage Story shows the solo/small-team custom-engine path can succeed over many years (engine started 2016), in a managed language (C#), with the game implemented as mods on its own API.
- 7 Days to Die shows a Unity voxel game can ship and sell while carrying persistent performance complaints; causation to Unity specifically is not established by the sources.

### Gaps
- No primary developer statements found from The Fun Pimps (7 Days to Die) or Strange Loop Games (Eco) about their engine experience; no GDC talks or postmortems retrieved.
- Why Riot/Hypixel started the C++ rewrite: official posts cite cross-platform goals, but the 2022 post was not fetched directly.
- Whether Vintage Story is truly a ManicDigger fork is asserted by Wikipedia only.
- No shipped, commercially notable Minecraft-style block game built on Godot or Unreal with a developer postmortem was found. LEGO Fortnite (Unreal), Creativerse (Unity), Minecraft Dungeons/Legends and Dragon Quest Builders were not researched.
- Minecraft Java (custom, LWJGL) and Bedrock (custom C++) engine details were not sourced in this session.

## 5. What a general-purpose engine does not help with, and how much remains custom

### Takeaway
The voxel-specific core (chunk data structures, meshing, lighting propagation, world generation, storage format, authoritative world sync, block-accurate collision) is custom in every case examined, even with a plugin; the engine contributes the generic shell (window, input, renderer, audio, UI, asset import, export). No source quantifies the split; a reasonable reading is that well over half of the technically hard work is engine-independent.

### Cited Findings
- godot_voxel, the most complete free framework, still lists multiplayer synchronisation and blocky LOD as unfinished roadmap items, and its multiplayer docs leave block caching, versioning, diffing and transport of large voxel volumes as open questions. — [godot_voxel GitHub](https://github.com/Zylann/godot_voxel), [Voxel Tools multiplayer docs](https://voxel-tools.readthedocs.io/en/latest/multiplayer/)
- vektor-voxels (Unity) wrote its own thread pool, lighting engine, mesher and voxel collision, and still lacks chunk streaming/virtual memory; engine physics was worked around rather than used. — [vektor-voxels README](https://github.com/VektorKnight/vektor-voxels)
- bevy_voxel_world provides chunk spawn/despawn and simple meshing only; no LOD, disk persistence, multiplayer or lighting are documented. — [bevy_voxel_world README](https://github.com/dtaralla/bevy_voxel_world)
- Unreal forum builders hand-roll chunk Actors, face culling and meshing, and substitute a third-party mesh component for the built-in one. — [UE forum: Voxel Engine by ProceduralMesh](https://forums.unrealengine.com/t/voxel-engine-by-proceduralmesh-too-much-calculations/62672), [UE forum: Runtime Mesh Component](https://forums.unrealengine.com/t/runtime-mesh-component/66022/226)
- A general guide notes a MeshCollider per chunk is expensive to cook, so many projects write their own voxel raycasts and AABB-versus-grid collision (secondary source, from search summary). — [neta.art voxel engines guide](https://neta.art/use-cases/en/voxel-game-engines)
- Eco pairs a Unity client with a separate .NET server process, i.e. the authoritative world simulation lives outside the engine. — [Eco wiki: Server on Linux](https://wiki.play.eco/en/Server_on_Linux)
- Teardown's developer found voxel world state too large to replicate naively and designed sync around determinism; engine networking layers (which replicate objects/properties) do not address this class of problem. — [80.lv](https://80.lv/articles/teardown-developer-breaks-down-multiplayer-and-voxel-destruction-tech)
- Hytale's team chose the engine that "lets us build a game rather than an engine" after a multi-year engine effort stalled gameplay. — [Hytale is saved!](https://hytale.com/news/2025/11/hytale-is-saved)

### Inferences
- Custom regardless of engine: block registry and palette-compressed chunk storage; chunk load/unload scheduling; mesher (face culling, greedy/binary meshing, AO, transparent and non-cube blocks, fluids); sky and block light flood-fill with relighting on edits; world generation (noise, biomes, caves, structures, cross-chunk features); region/save format with versioning; server-authoritative chunk streaming, block-edit replication, interest management and anti-cheat validation; block ticking/scheduled updates and block entities; AABB-versus-grid player/mob collision and voxel raycasts; mod/plugin API and sandboxing; headless dedicated server.
- What an engine does save: window/input across Windows/Linux/macOS, a modern renderer backend (Vulkan/D3D12/Metal abstraction), shader/material tooling, skeletal animation, particles, audio, UI toolkit, asset importers, packaging, profilers and debuggers. For a programmer with no graphics background this is non-trivial and front-loaded: it is what stands between a custom-engine developer and first pixels.
- Rough estimate (inference, not sourced): for a Minecraft/Hytale-style game with multiplayer and mods, perhaps 60 to 80 percent of the hard, risky engineering is voxel/simulation/netcode work that is the same with or without an engine. The engine removes most of the remaining generic 20 to 40 percent, but adds integration friction (per-chunk object overhead, physics cooking, GC or scripting-boundary costs, custom engine builds, upgrade churn) and makes a lean headless server harder, since the server either runs the whole engine headless or is a separate codebase sharing no engine code (the Eco pattern).
- The dedicated-server requirement (Linux, ~100 players, mods) pushes toward a server that is plain code with no engine dependency. Once the server is engine-independent, the engine's role shrinks to "client renderer and UI", which weakens the case for a heavyweight engine and strengthens the case for either a thin framework (Bevy, or a windowing + graphics library stack) or a mid-weight engine used only as a client (Godot/Unity).

### Gaps
- No source gives a measured breakdown of effort (person-months or code volume) between voxel-specific and generic systems for any shipped block game.
- No sourced comparison of "engine as headless server" (Unity/Godot/Unreal dedicated server builds) versus standalone server memory/CPU cost for voxel worlds.

## 6. Licensing and pricing for Unity, Unreal and Godot (late 2026)

### Takeaway
Godot is MIT with no fees; Unity is free up to $200k revenue/funding and then $2,310 per seat per year with no runtime fee; Unreal is free until a product earns $1M lifetime gross, then 5% (3.5% under the Epic Games Store launch programme). For a solo developer none of these costs bite until the game is already commercially successful.

### Cited Findings

**Unity**
- Unity Personal: free for those with up to $200,000 revenue and funding (prior 12 months); splash screen optional with Unity 6. — [Unity pricing updates](https://unity.com/products/pricing-updates)
- Unity Pro: required above $200k; $2,310 per seat per year prepaid or $210 per seat per month; Pro and Enterprise rose 5% from 12 January 2026. — [Unity pricing updates](https://unity.com/products/pricing-updates)
- Unity Enterprise: required above $25M annual revenue and funding; custom pricing. — [Unity pricing updates](https://unity.com/products/pricing-updates)
- Runtime Fee cancelled 12 September 2024; it "does not apply to games made with Unity 6 or any other version". Unity 6 requires accepting the 10 October 2024 Editor Software Terms. — [Unity pricing updates](https://unity.com/products/pricing-updates)
- From Unity 6.3, Havok Physics is no longer bundled with paid plans; from 1 March 2026 Unity DevOps includes unlimited cloud seats, 25 GB storage and 100 GB egress free. — [Unity pricing updates](https://unity.com/products/pricing-updates)

**Unreal Engine**
- 5% royalty on lifetime gross revenue above $1M per product, regardless of who collects it; revenue from Epic Games Store sales is royalty-free (from search summaries of Epic's licence page; the page returned HTTP 403 to direct fetch). — [Unreal Engine license page](https://www.unrealengine.com/en-US/license)
- A Meta developer page updated 17 April 2026 still describes a 5% royalty above $1,000,000 lifetime gross. — [Meta developer docs](https://developers.meta.com/vr/documentation/unreal/unreal-oculus-license/)
- "Launch Everywhere with Epic": from 1 January 2025, a reduced 3.5% royalty on all platforms/stores for eligible games published on the Epic Games Store at or before launch elsewhere; reverts to 5% if the game is sold on another PC/Android store but not on EGS for that platform. Royalty terms now live in a Royalty Addendum to the EULA. — [Unreal EULA change log](https://www.unrealengine.com/en-US/eula-change-log/unreal), [Unreal Fest Seattle 2024 news](https://www.unrealengine.com/blog/catch-up-on-the-big-news-from-unreal-fest-seattle-2024)

**Godot**
- MIT licence, no royalties; supported by the Godot Foundation, a Dutch non-profit. — [Godot license page](https://godotengine.org/license/)
- In late June 2026 the Foundation tightened contributor policy to ban autonomous AI-agent contributions to the engine codebase (secondary source; affects contributing to Godot, not using it). — [oflight Godot 2026 guide](https://www.oflight.co.jp/en/columns/godot-engine-complete-guide-2026)

**Related plugin/platform costs**
- godot_voxel: MIT, free. — [godot_voxel GitHub](https://github.com/Zylann/godot_voxel)
- Voxel Plugin 2: $349 perpetual, custom licence above $100k project budget. — [Voxel Plugin licensing](https://docs.voxelplugin.com/resources/licensing)
- Voxel Play 4: $149.99 list. — [Voxel Play 4 integration listing](https://assetstore.unity.com/packages/tools/integration/voxel-play-4-integration-game-creator-2-396362)
- Bevy and its ecosystem crates cited above: MIT/Apache-2.0 dual licence (shown for bevy_voxel_world). — [bevy_voxel_world](https://github.com/dtaralla/bevy_voxel_world)
- Luanti: LGPL 2.1 engine; engine modifications must be published. — [Luanti FAQ](https://docs.luanti.org/about/faq/)

### Inferences
- Licensing cost is not a deciding factor at this project's scale. The licence properties that matter more are: source access and the right to modify (Godot full, MIT; Unreal source-available under EULA; Unity closed for Personal/Pro), the right to ship a modified engine and a headless server freely to modders and server hosts, and exposure to unilateral term changes (Unity's 2023 to 2024 Runtime Fee episode, since reversed).
- For a moddable game with community-run dedicated servers, permissive licences (Godot MIT, Bevy MIT/Apache, or a custom engine) avoid questions about redistributing server binaries and tooling to players.

### Gaps
- Epic's licence and FAQ pages could not be fetched directly (HTTP 403); Unreal terms above rely on search summaries, the EULA change log snippet and third-party confirmation. Per-seat fees for non-game use, the quarterly royalty reporting exemption, and any change made later in 2026 were not verified.
- Unity terms for redistributing dedicated-server builds to players, and for mod tooling, were not researched.
- No check was made of the current Unreal Engine version number or Unity LTS naming as of December 2026.
