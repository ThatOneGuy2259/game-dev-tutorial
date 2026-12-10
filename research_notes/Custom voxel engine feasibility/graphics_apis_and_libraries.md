# Graphics APIs and libraries for a custom Minecraft-style voxel engine (state as of December 2026)

Reader notes for the report writer:

- Research date: 2026-12-09. Version numbers below were checked by web search in this session unless a line says otherwise.
- "Search summary" after a link means I saw the fact in a search-result digest of that page and did not open the page itself. Treat those as slightly weaker than fetched pages.
- Items I know from background knowledge but could not source in this session are placed under Inferences or Gaps and labelled "unverified this session". Do not present them as cited facts.
- Opinion is labelled as opinion.

## 1. Raw APIs: OpenGL, Vulkan, Direct3D 11, Direct3D 12, Metal, WebGPU

### Takeaway
Vulkan 1.4 is the only raw API that is both still evolving and reaches Windows, Linux and (through a now-conformant Metal layer) macOS. OpenGL 4.6 is frozen at its 2017 specification but still works everywhere except modern macOS features, and it remains by far the cheapest raw API to reach a first triangle.

### Cited Findings

**OpenGL**
- OpenGL 4.6 was released on 31 July 2017; it added `GL_ARB_gl_spirv` (SPIR-V ingestion) and `GL_KHR_no_error`. — [GamingOnLinux, 2017](https://gamingonlinux.com/2017/07/opengl-46-officially-released) (search summary)
- A Khronos community thread states OpenGL has had only one release since 2014 (4.6 in 2017); the poster found no public roadmap. This is a forum post, not an official Khronos statement. — [Khronos forum: The future of OpenGL](https://community.khronos.org/t/the-future-of-opengl/106317) (search summary)
- New extensions still land occasionally: an NVIDIA developer forum thread says `GL_EXT_mesh_shader` was merged into the OpenGL registry, AMD planned to support it, and Mesa/Zink support was due in Mesa 25.3; NVIDIA driver support was reported missing at the time. Thread is undated. — [NVIDIA developer forum](https://forums.developer.nvidia.com/t/gl-ext-mesh-shader-support/350412) (search summary)
- Mojang, explaining its move away from OpenGL, says OpenGL "stopped receiving updates", is deprecated on macOS, and "in the future" will not run on macOS at all. — [minecraft.net: Another step towards Vibrant Visuals for Java Edition](https://www.minecraft.net/en-us/article/another-step-towards-vibrant-visuals-for-java-edition) (search summary; direct fetch timed out)
- macOS: OpenGL was deprecated in macOS 10.14 Mojave (2018). The macOS 26 release notes say "OpenGL still remains in the SDK" (only the AGL framework was removed). An Apple Developer Forums answer says Apple has announced no removal date. — [Apple macOS 26 release notes](https://developer.apple.com/documentation/macos-release-notes/macos-26-release-notes.md); [Apple Developer Forums](https://developer.apple.com/forums/thread/796543) (search summaries)
- The Cubyz project (Zig voxel game) states it does not support Mac "as it does not have OpenGL 4.3". This is the practical consequence of Apple's frozen OpenGL version: no compute shaders, no multi-draw indirect, no SSBOs. — [Cubyz README](https://github.com/pixelguys/cubyz) (search summary)

**Vulkan**
- Current core version is Vulkan 1.4. No 1.5 was found. Spec patch revisions in 2026 include 1.4.340 (January 2026, added the descriptor heap extension), 1.4.350 (1 May 2026) and 1.4.367 (30 October 2026, `VK_KHR_maintenance12`). — [Phoronix 1.4.340](https://phoronix.com/news/vulkan-1.4.340-descriptor-heap); [Phoronix 1.4.350](https://phoronix.com/news/vulkan-1.4.350); [Phoronix 1.4.367](https://phoronix.com/news/Vulkan-1.4.367) (search summaries)
- Khronos published the "Roadmap 2026" milestone alongside `VK_EXT_descriptor_heap`; it mandates variable rate shading, host image copies, shader clock queries and compute shader derivatives. — [Khronos news](https://www.khronos.org/news/permalink/vulkan-introduces-roadmap-2026-and-new-descriptor-heap-extension); [Phoronix](https://phoronix.com/news/vulkan-roadmap-2026) (search summaries)
- Vulkan 1.4 core was built largely from the 2022 and 2024 roadmap features. — [Vulkan docs: VK_VERSION_1_4](https://docs.vulkan.org/features/latest/features/proposals/VK_VERSION_1_4.html) (search summary)
- LunarG SDK 1.4.341.0 shipped 2 February 2026; the latest SDK found was 1.4.357.0, which exposes full Vulkan 1.4 through KosmicKrisp on Apple platforms. — [LunarG 1.4.341.0](https://www.lunarg.com/lunarg-releases-vulkan-sdk-1-4-341-0/); [LunarG 1.4.357.0](https://lunarg.com/lunarg-releases-vulkan-sdk-1-4-357-0/) (search summaries)
- macOS: KosmicKrisp is LunarG's Mesa-based Vulkan-on-Metal driver. It is a Khronos-conformant Vulkan 1.4 implementation on Apple Silicon, is built on Metal 4, and requires macOS 26 or newer. It ships in the macOS Vulkan SDK. iOS is not supported. — [Mesa docs: KosmicKrisp](https://docs.mesa3d.org/drivers/kosmickrisp.html); [Khronos blog: From portability to conformance](https://khronos.org/blog/from-portability-to-conformance-a-new-chapter-for-layered-vulkan-on-apple) (search summaries)
- Khronos now describes KosmicKrisp as the recommended path for shipping Vulkan applications on macOS, replacing MoltenVK in that role. MoltenVK still works. — [Phoronix: KosmicKrisp now the go-to solution](https://phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp); [Khronos blog](https://khronos.org/blog/from-portability-to-conformance-a-new-chapter-for-layered-vulkan-on-apple) (search summaries)
- Date conflict: the Khronos blog says KosmicKrisp passed the 1.3 conformance suite in October 2025 and the 1.4 suite in September 2026; a gamedev.net item dates a 1.4 announcement to 25 September 2025. I could not resolve this. — [Khronos blog](https://khronos.org/blog/from-portability-to-conformance-a-new-chapter-for-layered-vulkan-on-apple); contradicted by [gamedev.net](https://gamedev.net/news/6019/) (search summaries)
- Mojang's footnote on its Vulkan move: GPUs 10 years old or more may not support Vulkan. — [minecraft.net](https://www.minecraft.net/en-us/article/another-step-towards-vibrant-visuals-for-java-edition) (search summary)

**Direct3D 12**
- Actively developed through the Agility SDK. Agility SDK 1.620 went retail on 28 October 2026; 1.620.2 followed on 9 November 2026; a preview track sits at 1.722.1. — [DirectX blog: Agility SDK 1.620](https://devblogs.microsoft.com/directx/agilitysdk-1-620-retail-and-1-722-preview/); [Agility SDK downloads](https://devblogs.microsoft.com/directx/directx12agility) (search summaries)
- Shader Model 6.9 went retail in February 2026. — [DirectX blog](https://devblogs.microsoft.com/directx/shader-model-6-9-retail-and-more/) (search summary)
- A press report says Shader Model 6.10 shipped with Agility SDK 1.621; date not verified. — [wccftech](https://wccftech.com/microsoft-brings-neural-rendering-to-the-masses-with-directx-12-shader-model-6-10-delivering-up-to-10x-faster-neural-network-inference-in-evolve/) (search summary, unverified)

**Direct3D 11**
- Experienced developer opinion (Andre Weissflog, "flohofwoe", author of sokol): D3D11 on Windows, or Metal v1 on macOS, is "close enough" to modern APIs for knowledge to carry over while being less low-level than Vulkan or D3D12. Counterpoint in the same thread: D3D11 has few beginner resources comparable to LearnOpenGL. — [Hacker News thread on LearnOpenGL](https://news.ycombinator.com/item?id=49022634)
- D3D11 lacks multi-draw indirect; one voxel developer's write-up uses vertex pulling specifically because D3D11 cannot do `DrawMultiIndirect`. — [Shuyelin graphics blog, 27 June 2025](https://shuyelin06.github.io/Obsidian-Notes/Graphics/Blog/6-27-25) (search summary)

**Metal**
- Metal 4 exists and requires macOS 26; KosmicKrisp is built on it. — [Mesa docs: KosmicKrisp](https://docs.mesa3d.org/drivers/kosmickrisp.html) (search summary)
- SDL_GPU's Metal backend supports macOS 10.14+ and iOS/tvOS 13+, so older Metal remains a valid target for abstraction layers. — [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU)

**WebGPU**
- WebGPU is supported in Chrome, Edge, Firefox and Safari. Firefox shipped it on Windows in Firefox 141 and on Apple Silicon macOS in Firefox 145; Linux, Android and Intel Macs were still in progress when the post was written (December 2025). Safari 26 shipped it on macOS 26, iOS 26, iPadOS 26 and visionOS 26. — [web.dev: WebGPU is now supported in major browsers](https://web.dev/blog/webgpu-supported-major-browsers) (search summary)
- The W3C specification was still a Candidate Recommendation Draft as of September 2026. — [Wikipedia: WebGPU](https://en.wikipedia.org/wiki/WebGPU) (search summary; secondary source)
- Chromium implements WebGPU with Dawn (C++), Firefox with wgpu (Rust); both are usable as standalone native libraries. — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers) (search summary)
- Criticism from a library author (Branimir Karadžić, bgfx, 12 January 2026): four different `webgpu.h` headers that are hard to tell apart, confusing texture-format tiers, no API to query format capabilities, indirect draws that force extra validation, some over-strict validation. He wrote "As of this writing in January 2026, WebGPU isn't quite ready yet" and expected the issues to resolve within the year. He also praised its simple buffer/texture API, default object labels and useful validation. — [bkaradzic.github.io: WebGPU](https://bkaradzic.github.io/posts/webgpu)
- Opinion in the HN thread: WebGPU "lags OpenGL 4.6 in features" (m-schuetz) and is "the worst of both worlds" (unclad5968); supporters call it "a more streamlined Vulkan" with clearer errors. — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Difficulty and code volume**
- AMD's GPUOpen guide (2023): OpenGL or D3D11 need "about 10 lines of code" for a first triangle; Vulkan and D3D12 need "at least an order of magnitude more". It recommends learning legacy APIs first, then modern ones. — [GPUOpen: How do I become a graphics programmer?](https://gpuopen.com/learn/how_do_you_become_a_graphics_programmer/) (search summary; the "10 lines" figure excludes window and context setup)
- sokol's entire Vulkan backend is "a bit over 3 kloc", roughly the size of its GL backend, which gives a sense of how much code a thin single-developer Vulkan renderer layer is. — [floooh: sokol Vulkan backend part 1, December 2025](https://floooh.github.io/2025/12/01/sokol-vulkan-backend-1.html) (search summary)
- Sascha Willems' "How to Vulkan in 2026" tutorial reaches multiple lit, textured 3D models in a single source file explained in about 13,000 words, using Vulkan 1.3 with dynamic rendering, buffer device address and descriptor indexing. — [saschawillems.de](https://saschawillems.de/blog/2026/01/03/new-how-to-vulkan-in-2026-tutorial/)

**Debugging tools**
- WebGPU/Dawn: objects carry labels by default and validation can break on the exact failing call in a debug build. — [bkaradzic.github.io](https://bkaradzic.github.io/posts/webgpu)
- LunarG's SDK ships the Vulkan validation layers, including GPU-assisted validation (GPU-AV), which gained a scoped mode in SDK 1.4.357.0. — [LunarG 1.4.357.0](https://lunarg.com/lunarg-releases-vulkan-sdk-1-4-357-0/) (search summary)

### Inferences
- For Windows-first, Linux-second, macOS-optional, three raw routes are realistic: OpenGL 4.5/4.6 (Windows and Linux only in practice, because macOS stops at an older GL version), Vulkan 1.3/1.4 (all three, with macOS needing macOS 26 and Apple Silicon for the conformant path), or D3D11/D3D12 (Windows only, Linux only through Proton-style translation).
- OpenGL's risk is not that it stops working on Windows or Linux, where vendor drivers and Mesa continue to ship it; the risk is that nothing new is added and that Apple is a dead end. For a blocky rasterised voxel game the 4.6 feature set already contains everything needed (see section 4).
- Rough beginner effort ordering, from the cited code-volume figures: OpenGL and D3D11 lowest; WebGPU and SDL_GPU in the middle; Vulkan and D3D12 highest. Calendar-time estimates ("a weekend for an OpenGL triangle, weeks for a Vulkan one") are common community lore but I found no citable measurement.
- Unverified this session (background knowledge): RenderDoc supports OpenGL 3.2+ core, Vulkan, D3D11 and D3D12 on Windows and Linux and does not support Metal; PIX is Microsoft's D3D12 debugger; Xcode's Metal debugger is the macOS equivalent; OpenGL has `KHR_debug` message callbacks. These are stable, long-standing facts, but the writer should treat them as uncited.

### Gaps
- No primary source found this session on Direct3D 11's formal support status. It ships with Windows and I found no deprecation notice, but I did not find a Microsoft statement either way.
- No source found on Apple's plans for OpenGL removal beyond "no date announced"; nothing found for macOS 27.
- No measured "time to first textured chunk" figures for any API. Dev-log anecdotes exist but none surfaced that I would cite.
- Metal 4 feature details and WWDC 2026 announcements were not retrieved.
- RenderDoc's current version and 2026 feature state were not checked.

## 2. Is OpenGL still a reasonable first API in late 2026? The camps

### Takeaway
The debate is unresolved and current. The most common position from experienced practitioners is still "learn rendering concepts on a simple API first" (OpenGL, or D3D11), but a sizeable camp now says to skip OpenGL for WebGPU or a thin modern wrapper, and a smaller camp says to go straight to modern Vulkan because its newer features removed much of the 2016-era pain.

### Cited Findings
All of the following are opinion unless noted. Main source is a 2026 Hacker News thread about learnopengl.com (270 points, 142 comments, shown as "4 months ago" on 2026-12-09, so roughly August 2026). — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Camp A: OpenGL first**
- Victor Blanco ("vblanco", author of vkguide.dev): OpenGL is "significantly easier" and teaches the terminology and maths needed before Vulkan. — [Hacker News](https://news.ycombinator.com/item?id=49022634)
- "cyber_kinetist": beginners are "supposed to learn how to render things first"; Vulkan and D3D12 are "flawed APIs that are unnecessarily complex"; LearnOpenGL is the best graphics resource. — [Hacker News](https://news.ycombinator.com/item?id=49022634)
- "fasterik": OpenGL is "arguably still better for learning the fundamentals of computer graphics". "jplusequalt": Vulkan first will likely burn beginners out before a triangle. — [Hacker News](https://news.ycombinator.com/item?id=49022634)
- vkguide.dev itself is written for readers who already know 3D graphics basics and have used OpenGL or DirectX. — [vkguide.dev](https://vkguide.dev/)
- A Khronos forum answer: concepts carry from OpenGL to Vulkan, so learn on the easy API, though "this will become increasingly less true as time goes on". — [Khronos forum](https://community.khronos.org/t/will-there-be-new-versions-of-opengl-whats-the-future-of-opengl/109396) (search summary)
- AMD GPUOpen (2023): legacy APIs first, then modern. — [GPUOpen](https://gpuopen.com/learn/how_do_you_become_a_graphics_programmer/) (search summary)
- Caveat inside this camp, from "corysama": early GL is beginner-friendly but instils habits the modern APIs avoid (global state machine, implicit binding). — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Camp B: WebGPU first**
- "coffeeaddict1": "in 2026 I would not really bother with OpenGL"; WebGPU is "much nicer" and runs in browsers or natively. "rezmason": upfront descriptors and clear errors make problems easier to diagnose than in OpenGL. "hmry": it resembles D3D and Metal and is "a more streamlined Vulkan". — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Camp C: Vulkan (or another modern API) first**
- "the__alchemist" and "reactordev": OpenGL is obsolete or deprecated on Apple; learn Vulkan or WebGPU. — [Hacker News](https://news.ycombinator.com/item?id=49022634)
- A Vulkanised 2026 talk asked "Should you learn Vulkan as your first graphics API?" and answered "Maybe…?": with no 3D experience you learn more than one thing at a time, "but it can be done". — [Vulkanised 2026 slides, Caden Lafollette, ETSU](https://vulkan.org/user/pages/09.events/vulkanised-2026/1000-Caden-Lafollette-ETSU.pdf) (search summary)
- Sascha Willems (January 2026): Vulkan has changed a lot since 1.0 and many tutorials "still teach people how to do Vulkan like it's 2016"; his new tutorial drops render passes and uses 1.3 features to simplify. — [saschawillems.de](https://saschawillems.de/blog/2026/01/03/new-how-to-vulkan-in-2026-tutorial/)
- Khronos now maintains an official tutorial targeting a Vulkan 1.4 baseline with dynamic rendering, timeline semaphores and Slang, and ran a SIGGRAPH 2026 course "How to write a Vulkan application in 2026" using shader objects and descriptor heaps. — [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/00_Introduction.html); [SIGGRAPH 2026 course page](https://docs.vulkan.org/tutorial/latest/courses/siggraph2026_vk_tutorial/00_Overview.html) (search summaries)

**Camp D: D3D11 (or Metal v1) first**
- "flohofwoe": D3D11 or Metal v1 are close enough to modern APIs to transfer while staying manageable. Weakness noted by others: few good beginner tutorials. — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Camp E: a thin cross-platform wrapper**
- "AyanamiKaine": use sokol or SDL's GPU API once basics are learned. "cyber_kinetist": SDL3 for cross-platform apps. — [Hacker News](https://news.ycombinator.com/item?id=49022634)

**Evidence from shipping voxel games (fact, not opinion)**
- Mojang is leaving OpenGL for Vulkan after 17 years because OpenGL stopped evolving and is deprecated on macOS, and expects the migration to cost modders more effort than a normal release. — [minecraft.net](https://www.minecraft.net/en-us/article/another-step-towards-vibrant-visuals-for-java-edition); [Tom's Hardware](https://www.tomshardware.com/video-games/after-17-years-minecraft-java-edition-starts-replacing-opengl-with-a-vulkan-multi-threaded-renderer-update-will-prove-a-boon-for-performance-and-modding) (search summaries)
- Yet Luanti, Vintage Story, Cubyz, Hytale and Teardown all ship on OpenGL today (see section 5).

### Inferences
- For this specific person (professional developer, no graphics background, years available, wants to understand rendering), every camp's advice is compatible with a two-stage plan: a short concept-learning phase on a forgiving API, then the long-lived engine on a modern explicit API. The disagreement is only about what the first stage should be (OpenGL 4.5/4.6 with direct state access, WebGPU, or SDL_GPU) and whether to skip it.
- OpenGL's strongest argument in 2026 is teaching material: learnopengl.com has no equal in the other ecosystems. Its weakest is that a Windows+Linux+macOS engine built on GL 4.5+ cannot run natively on macOS, and that Mojang's migration shows where a long-lived OpenGL voxel codebase ends up.
- The "Vulkan first" position is stronger in 2026 than in 2020 because dynamic rendering, sync2, buffer device address and (new in 2026) descriptor heaps removed several of the hardest beginner topics, and current tutorials reflect that.
- Because the person values understanding over time-to-first-pixel and is undecided on language, the API choice interacts with language: Rust pushes toward wgpu; C++/Zig/Odin/C keep all options open; C# and Java have the best-trodden path on OpenGL (OpenTK, LWJGL).

### Gaps
- I could not retrieve the Graphics Programming Discord's beginner guidance or current r/GraphicsProgramming and r/VoxelGameDev wiki advice; the camps above rest mainly on one large HN thread plus individual authors.
- No survey data on what beginners actually start with in 2026.

## 3. Abstraction libraries

### Takeaway
wgpu (Rust) and SDL3's GPU API (C) are the two actively maintained, well-documented "modern but simpler than Vulkan" layers; both hide synchronisation and memory management but still expose pipelines, bind groups and passes. bgfx, sokol_gfx, raylib and the heavier C++ RHIs each fit narrower needs, and several could not be verified as current this session.

### Cited Findings

**wgpu (Rust) and wgpu-native (C API)**
- Latest release is v31.0.1 (5 December; year not shown on the page but follows v30.0.2 in November and v30.0.0 on 1 July 2026). Release cadence is a major version roughly every three months with breaking changes: v29.0.0 (19 March 2026), v30.0.0 (1 July 2026), v31.0.0 (4 December). — [wgpu releases](https://github.com/gfx-rs/wgpu/releases)
- v29 set a minimum supported Rust version of 1.87 and added D3D12 Agility SDK support. Backends named across release notes: Vulkan, Metal, DX12, GLES, WebGPU. — [wgpu releases](https://github.com/gfx-rs/wgpu/releases)
- Native-only features beyond the WebGPU spec include `MULTI_DRAW_INDIRECT_COUNT` (multi-draw with a GPU-side draw count) and `PUSH_CONSTANTS`. Backend support for the count variant differs between doc versions: the 27.0.1 docs list DX12, Vulkan, Metal and OpenGL; the 26.0.0 docs list only DX12 and Vulkan 1.2+. Check the version in use. — [docs.rs wgpu-types 27.0.1 FeaturesWGPU](https://docs.rs/wgpu-types/27.0.1/wgpu_types/struct.FeaturesWGPU.html); [docs.rs wgpu-types 26.0.0](https://docs.rs/wgpu-types/26.0.0/wgpu_types/struct.FeaturesWGPU.html) (search summaries)
- wgpu is the WebGPU implementation inside Firefox. — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers) (search summary)
- wgpu-native exposes the C `webgpu.h` API; its version tracks wgpu-core with a fourth build number. v29.0.x is packaged on conda-forge and AUR. A v30 build was not confirmed. — [wgpu-native binary releases wiki](https://github.com/gfx-rs/wgpu-native/wiki/Binary-Releases); [conda-forge wgpu-native](https://anaconda.org/conda-forge/wgpu-native) (search summaries)
- Bindings lag: a Go binding (`oliverbestmann/webgpu`) tracked upstream v27.0.2.0 while Rust was at v29+; Python's wgpu-py had moved to 29.0.0.0. — [pkg.go.dev](https://pkg.go.dev/github.com/oliverbestmann/webgpu); [wgpu-py changelog](https://raw.githubusercontent.com/pygfx/wgpu-py/main/CHANGELOG.md) (search summaries)
- Notable user: Veloren (voxel RPG) moved from gfx (OpenGL only) to wgpu. — [Veloren devblog 67](https://veloren.net/devblog-67); [Veloren renderer module docs](https://docs.veloren.net/veloren_voxygen/render/renderer/index.html) (search summaries)

**Dawn (Google, C++)**
- Dawn is Chromium's WebGPU implementation and is usable standalone. It documents a multi-draw-indirect feature. — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers); [Dawn docs: multi_draw_indirect](https://dawn.googlesource.com/dawn.git/+/chromium/7037/docs/dawn/features/multi_draw_indirect.md) (search summaries)
- bgfx's author reports users must build Dawn themselves, and that Dawn and wgpu-native headers are not interchangeable in practice. — [bkaradzic.github.io](https://bkaradzic.github.io/posts/webgpu)

**SDL3 GPU API (SDL_GPU)**
- SDL 3.4.0 was announced in late 2025; point releases continued through 2026 up to at least 3.4.16. 3.4 added GPU device property queries, Vulkan feature options at device creation, and interop between the GPU API and the 2D renderer. — [SDL 3.4.0 announcement](https://discourse.libsdl.org/t/announcing-sdl-3-4-0/65438); [gamedev.net: SDL 3.4.16](https://gamedev.net/news/5499-sdl-release-3416-released/) (search summaries)
- Backends: Vulkan (Windows, Linux, Switch, some Android; needs only Vulkan 1.0 plus a few extensions), D3D12 (Windows 10+, Xbox; feature level 11_0), Metal (macOS 10.14+, iOS/tvOS 13+), and a WebGPU backend for browsers. — [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU)
- Design level: "a relatively thin layer" following Metal/Vulkan/D3D12 conventions, designed so apps do not branch on feature support. Compute pipelines and indirect dispatch are supported. Ray tracing and mesh shaders are not planned for the near future. The wiki says that if you need cutting-edge features with limited hardware availability, "this API is probably not for you". — [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU)
- Indirect draws: `SDL_DrawGPUPrimitivesIndirect` and the indexed variant take a buffer of tightly packed draw commands and a draw count (multi-draw indirect, CPU-provided count). The docs warn that `first_vertex`/`first_instance` are not compatible with built-in vertex/instance ID variables across backends. — [SDL wiki: SDL_DrawGPUPrimitivesIndirect](https://wiki.libsdl.org/SDL3/SDL_DrawGPUPrimitivesIndirect) (search summary)
- Bindless texture arrays: a 2024 community discussion concluded they would not be supported because backends differ too much. This is old and unofficial. — [r/GraphicsProgramming thread mirror, August 2024](https://redlib.hackliberty.org/r/GraphicsProgramming/comments/1f4zczx/sdl3_new_gpu_api_merged/lkr5j5e/?context=3) (search summary; may be stale)
- Shaders: each backend needs its own format (SPIR-V, DXIL/DXBC, MSL). The app declares what it can supply. SDL_shadercross translates HLSL or SPIR-V into SPIR-V, DXBC, DXIL, MSL or HLSL using DirectXShaderCompiler and SPIRV-Cross, as a CLI or runtime library. — [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU); [Moonside Games: Introducing SDL_shadercross](https://moonside.games/posts/introducing-sdl-shadercross/) (second is a search summary)
- Bindings exist for Odin, Go and Dart among others. — [Odin forum: SDL_shadercross bindings](https://forum.odin-lang.org/t/sdl-shadercross-bindings/1687); [go-sdl3 shadercross](https://pkg.go.dev/github.com/Zyko0/go-sdl3/shadercross) (search summaries)

**bgfx (C++ with C API)**
- Mojang's Bedrock RenderDragon is described by a community modding wiki as an abstraction over Mojang's closed-source fork of bgfx. — [Bedrock native modding wiki](https://bedrock-native-modding.github.io/wiki/rendering/overview.html) (search summary; unofficial)
- Author-confirmed status (January 2026): a WebGPU backend was added in 2020, removed in 2023, and reimplemented, modelled on the D3D12 backend and locked to native Dawn. Shaders use bgfx's own GLSL dialect compiled by `shaderc` through HLSL, glslang, SPIRV-Cross and Tint, which the author calls a "shader compiler Frankenstein". — [bkaradzic.github.io](https://bkaradzic.github.io/posts/webgpu)
- bgfx is a draw-call-submission API with sort keys and views rather than explicit passes and pipelines; see its overview. — [bgfx overview](https://bkaradzic.github.io/bgfx/overview.html) (search result; page not opened)

**sokol_gfx (C, single header)**
- A first Vulkan backend was merged on 2 December 2025, described as experimental and intended to eventually replace the OpenGL path on Linux; it is a little over 3,000 lines. — [floooh: sokol Vulkan backend part 1](https://floooh.github.io/2025/12/01/sokol-vulkan-backend-1.html) (search summary)
- sokol has had a WebGPU backend since the early 2020s. — [floooh: Sokol spring 2020 update](https://floooh.github.io/2020/04/26/sokol-spring-2020-update.html) (search summary; old)

**raylib (C)**
- raylib 6.0 was released in 2026 (reported April 2026). It added `rlsw`, a CPU software renderer implementing OpenGL 1.1+, and a headless memory framebuffer backend. GPU rendering is still OpenGL only (1.1, 2.1, 3.3, 4.3, ES 2.0, ES 3.0). — [raylib 6.0 devlog](https://raysan5.itch.io/raylib/devlog/1497342/raylib-60-released); [AlternativeTo news](https://alternativeto.net/news/2026/4/raylib-6-0-adds-cpu-only-software-renderer-and-new-memory-framebuffer-backend/); [Wikipedia: Raylib](https://en.wikipedia.org/wiki/Raylib) (search summaries)

**Diligent Engine, The Forge**
- Diligent Engine: latest release notes found are v2.5.5, which added multi-draw commands; Apache 2.0 licence. Release date not found. — [Diligent Engine releases](https://www.github.com/DiligentGraphics/DiligentEngine/releases) (search summary)
- The Forge: latest release found is 1.62 on 27 February 2025, which is more than 21 months old as of this research. — [The Forge GitHub](https://github.com/ConfettiFX/The-Forge) (search summary; could be a stale cache)

### Inferences
- Level of abstraction, from most to least hidden: raylib (immediate-style drawing over OpenGL) > bgfx (submission API, own shader dialect) > sokol_gfx (small explicit API, pipelines and bindings but few features) > SDL_GPU and wgpu (explicit passes, pipelines, bind groups; hide memory allocation, synchronisation, image layouts) > Diligent/NVRHI/The Forge (C++ RHIs that track D3D12/Vulkan closely) > raw Vulkan/D3D12.
- For a learner who wants to understand rendering, wgpu and SDL_GPU teach the same mental model as Vulkan/D3D12/Metal (pipelines, passes, bind groups, explicit buffers) without the parts that are mostly bookkeeping. Knowledge transfers upward. raylib and bgfx hide enough that less transfers.
- Language fit: wgpu is most natural in Rust, where its API is the reference; from C/C++/Zig/Odin/C#/Go it is used through `webgpu.h` (wgpu-native or Dawn), where bindings lag by one or two major versions and the header situation is messy. SDL_GPU is plain C and binds easily into Zig, Odin, C#, Go and Rust. bgfx, Diligent, NVRHI, The Forge and Magnum are C++-first.
- wgpu's quarterly breaking releases are a real maintenance cost over a multi-year solo project; SDL3 has an ABI-stability promise within the 3.x line (unverified this session), which suits a long project better.
- SDL_GPU's stated refusal to chase cutting-edge features means mesh shaders and probably bindless are out; for a blocky voxel renderer this blocks only the most advanced GPU-driven designs (see section 4).

### Gaps
- NVRHI and Magnum: no current information retrieved; status as of December 2026 unknown.
- bgfx: no 2026 release or commit-activity data retrieved beyond the author's January 2026 post; full current backend list not confirmed.
- sokol_gfx: 2026 status of the Vulkan backend (still experimental or not) not confirmed.
- Diligent Engine and The Forge: 2026 activity not confirmed. The Forge may be dormant or may simply have stopped tagging releases.
- wgpu mesh shader support, and whether `MULTI_DRAW_INDIRECT` (non-count) is now core or emulated on each backend, were not confirmed for v31.
- Whether wgpu-native has a release matching v30 or v31 was not confirmed.
- Quality and currency of Zig, Odin and C# bindings for wgpu-native and Dawn were not checked.
- Whether SDL_GPU has gained bindless or texture-array-of-textures support since the 2024 discussion was not checked against current headers.

## 4. What a blocky voxel renderer needs from the graphics layer

### Takeaway
A Minecraft-style renderer needs very little: vertex/index buffers that can be updated per chunk, array textures, depth testing, back-face culling and alpha blending. Every candidate stack provides those. Only the advanced tier (multi-draw indirect with GPU-side counts, vertex pulling from storage buffers, compute-driven culling, mesh shaders) separates the stacks, and it is where macOS OpenGL, D3D11, raylib and to a degree SDL_GPU fall short.

### Cited Findings

**Meshing and ambient occlusion (CPU-side; no API requirement)**
- Per-vertex ambient occlusion for voxel worlds is computed from the two side neighbours and the corner neighbour of each vertex, giving four possible values per vertex; it is view independent and cheap. Quads must be split along the diagonal chosen by comparing the four corner AO values to avoid anisotropy artefacts. — [0fps: Ambient occlusion for Minecraft-like worlds](https://0fps.net/2013/07/03/ambient-occlusion-for-minecraft-like-worlds/) (search summary)
- Greedy meshing can be combined with AO by merging only faces whose per-vertex AO values match, at a modest cost in meshing time. — [0fps](https://0fps.net/2013/07/03/ambient-occlusion-for-minecraft-like-worlds/) (search summary)
- "Binary greedy meshing" implementations (bitmask-based) exist as reference code. — [binary-greedy-meshing](https://github.com/remorses/binary-greedy-meshing) (search result)

**Array textures**
- Luanti 5.15 (January 2026) adopted array textures, which require OpenGL 3.2+ or OpenGL ES 3.0, and users reported up to 10 times higher FPS in some situations. — [GamingOnLinux: Luanti 5.15](https://gamingonlinux.com/2026/01/luanti-formerly-minetest-v5-15-brings-ui-improvements-mod-upgrades-and-a-big-performance-boost) (search summary)

**Packed vertices, vertex pulling, multi-draw indirect**
- One developer's notes show packing voxel vertex data down to 4 bytes per vertex from 28, then batching all chunks into one multi-draw indirect call, with the shader reading each chunk's world offset by `gl_DrawID`. — [Voxel Project notes](https://publish.obsidian.md/ve/Projects/Voxel+Project) (search summary; personal notes, numbers are the author's)
- Vertex pulling: store per-quad or per-instance data in a buffer and index it in the vertex shader from the vertex index, instead of using vertex attributes. — [bevy-vertex-pulling](https://www.github.com/superdump/bevy-vertex-pulling) (search summary)
- On D3D11, which lacks multi-draw indirect, one developer used vertex pulling as the workaround. — [Shuyelin graphics blog](https://shuyelin06.github.io/Obsidian-Notes/Graphics/Blog/6-27-25) (search summary)
- vkguide's Project Ascendant article describes indirect chunk drawing with GPU culling at up to around 400,000 chunks. — [vkguide: Ascendant geometry](https://www.vkguide.dev/docs/ascendant/ascendant_geometry/) (search summary)

**What production Minecraft renderers do**
- Sodium's changelogs: multi-draw chunk rendering "can drastically improve frame rates where supported"; shared index buffers cut video memory use by up to 25%. — [Sodium changelog on Modrinth](https://modrinth.com/mod/sodium/changelog?page=7) (search summary)
- Translucency: Sodium 0.7.0 added quad splitting to its translucent sorting so that intersecting geometry sorts correctly; 0.6.4 fixed sorting bugs caused by wrong camera coordinates. Sorting is done on the CPU per chunk section. — [Sodium changelog](https://modrinth.com/mod/sodium/changelog) (search summary)
- Nvidium replaces Sodium's backend with an NVIDIA-only pipeline that uses mesh shaders to cull and draw terrain; one version gained up to 35% by removing vertex attributes and pulling quads in the shader. A newer mod, Meshelium, targets the cross-vendor mesh shader extension instead. — [Nvidium on Modrinth](https://modrinth.com/mod/nvidium); [Nvidium changelog](https://modrinth.com/mod/nvidium/changelog); [Meshelium on Modrinth](https://modrinth.com/mod/meshelium) (search summaries)
- Distant Horizons renders distant terrain as simplified low-resolution geometry built from visited or background-generated chunks and stored per world; its 2.0 rewrite replaced a grid with a quadtree; it uses instanced rendering where available (not on Mac OpenGL) and later moved to Mojang's Blaze3D abstraction. — [CurseForge blog: Distant Horizons FAQ](https://blog.curseforge.com/distant-horizons-frequently-asked-questions/); [Distant Horizons changelog](https://modrinth.com/mod/distanthorizons/changelog?page=2) (search summaries)
- Mojang's new Java renderer runs rendering on a separate thread from game logic. — [Tom's Hardware](https://www.tomshardware.com/video-games/after-17-years-minecraft-java-edition-starts-replacing-opengl-with-a-vulkan-multi-threaded-renderer-update-will-prove-a-boon-for-performance-and-modding) (search summary)

**API feature availability**
- wgpu: multi-draw indirect with count and push constants are native-only features. — [docs.rs wgpu-types FeaturesWGPU](https://docs.rs/wgpu-types/27.0.1/wgpu_types/struct.FeaturesWGPU.html) (search summary)
- SDL_GPU: multi-draw indirect with a CPU-side count is in the API; compute is supported; mesh shaders are not planned. — [SDL wiki: SDL_DrawGPUPrimitivesIndirect](https://wiki.libsdl.org/SDL3/SDL_DrawGPUPrimitivesIndirect); [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU)
- macOS OpenGL lacks 4.3 features (Cubyz refuses to support it for that reason). — [Cubyz README](https://github.com/pixelguys/cubyz) (search summary)
- WebGPU indirect draws force extra validation, per bgfx's author. — [bkaradzic.github.io](https://bkaradzic.github.io/posts/webgpu)

### Inferences
The mapping below is my synthesis from the cited sources plus standard API knowledge; treat the API-version column as uncited background.

| Technique | Where the work happens | API features needed | Blocked on |
|---|---|---|---|
| Chunk mesh upload, per-chunk buffers | CPU meshing thread, then buffer upload | Buffer create/update; ideally sub-allocation from large buffers | Nothing |
| Hidden-face removal, greedy meshing | CPU | None | Nothing |
| Texture atlas | CPU UVs | 2D textures | Nothing (but mip bleeding, and greedy-meshed quads cannot tile inside an atlas) |
| Texture arrays | Shader samples by layer | Array textures (GL 3.0+, everywhere else) | Nothing; preferred with greedy meshing because quads can repeat UVs |
| Back-face and frustum culling | Fixed-function and CPU | Standard | Nothing |
| Occlusion culling | CPU graph search between chunk sections (Minecraft-style) or GPU hierarchical depth | CPU variant: none. GPU variant: compute plus indirect draws | GPU variant: macOS GL, raylib |
| Water and glass | Separate pass, per-chunk CPU sort back to front | Alpha blending, depth-write control | Nothing |
| Per-vertex AO, block light, sky light | CPU bakes into vertex data | 4 to 8 spare bits per vertex | Nothing |
| Fog | Fragment shader | None | Nothing |
| Packed 4- or 8-byte vertices | Vertex shader unpacks | Integer vertex attributes, bit operations (GL 3.3+) | Nothing |
| Multi-draw indirect | One call for all chunks | GL 4.3, or 4.6 for the count variant; Vulkan 1.0, count variant in 1.2; D3D12 ExecuteIndirect; wgpu native feature; SDL_GPU with CPU count | D3D11, macOS GL, raylib; WebGPU in browsers |
| Vertex pulling | Vertex shader reads storage buffer | SSBOs (GL 4.3) or equivalents | macOS GL; workable on D3D11 with buffers bound as SRVs |
| GPU-driven culling | Compute shader writes indirect buffer | Compute plus indirect count | macOS GL, D3D11 (partly), raylib |
| Mesh shaders | Replaces vertex stage | Vulkan/D3D12 extension-level features | OpenGL in practice, wgpu (unconfirmed), SDL_GPU, WebGPU |
| Far-terrain LOD (Distant Horizons style) | CPU builds coarse meshes in a quadtree; separate draw pass | Nothing special; many draws or instancing | Nothing |

- The basic tier, which is what Minecraft Java shipped on for over a decade, runs on OpenGL 3.3. Nothing in a first voxel renderer forces a modern API.
- No candidate stack blocks a competent voxel renderer. The realistic constraints are: (1) OpenGL 4.3+ features mean no native macOS; (2) SDL_GPU and browser WebGPU exclude mesh shaders and probably bindless; (3) raylib's abstraction (rlgl, no multi-draw indirect or compute in its high-level API) will be outgrown first.
- For blocky voxels the performance wins come overwhelmingly from CPU-side design (meshing, culling, threading, buffer management), not from the API. That weakens the case for starting on the hardest API.

### Gaps
- The original 0fps greedy meshing article ("Meshing in a Minecraft Game", 2012) was not retrieved; only the AO article was.
- No developer-authored technical description of Sodium's renderer or of Distant Horizons' mesh generation was found; cited material is changelogs and mod pages.
- Voxy (a hierarchical-LOD Minecraft mod) was not found in searches.
- No authoritative source retrieved for the per-API feature-version column in the table above.
- Minecraft's own cave-culling algorithm (the 2014 "advanced cave culling" flood-fill) was not sourced this session.

## 5. What existing voxel games and engines use

### Takeaway
Most shipping blocky voxel games still run on OpenGL (Luanti, Vintage Story, Cubyz, Hytale, Teardown, and Minecraft Java by default), while the direction of travel is toward Vulkan (Minecraft Java in testing, Sodium 0.9 following it) and wgpu (Veloren).

### Cited Findings

- **Minecraft: Java Edition.** Mojang announced a move from OpenGL to Vulkan as part of bringing Vibrant Visuals to Java. Vulkan runs on macOS through a translation layer that Mojang says has no performance penalty. Players can toggle renderers during testing, and OpenGL will be removed once Vulkan is stable. — [minecraft.net](https://www.minecraft.net/en-us/article/another-step-towards-vibrant-visuals-for-java-edition); [Windows Central](https://www.windowscentral.com/gaming/minecraft/minecraft-java-edition-is-moving-to-a-new-graphics-api-for-its-vibrant-visuals-update) (search summaries)
- Vulkan entered snapshot testing in 26.2 Snapshot 1 with a "Graphics API" setting (Default, Prefer Vulkan, Prefer OpenGL); the default then was Vulkan where supported. — [minecraft.net: 26.2 Snapshot 1](https://minecraft.net/en-us/article/minecraft-26-2-snapshot-1) (search summary)
- By 26.2 Snapshot 8 Mojang reversed the default: "Default" uses OpenGL and Vulkan is marked "Experimental", with a warning about performance and stability on some systems. — [minecraft.net: 26.2 Snapshot 8](https://www.minecraft.net/en-us/article/minecraft-26-2-snapshot-8) (search summary); contradicted by a third-party mod page claiming Vulkan became the default in 26.2: [CurseForge: BackToGL](https://www.curseforge.com/minecraft/mc-mods/backtogl) (likely describes an earlier snapshot)
- **Sodium.** Sodium 0.9.x for Minecraft 26.2 shipped by 16 June 2026 "with early support for Vulkan"; its developers said Vulkan backend performance was "already in a good place". — [Sodium on Modrinth](https://modrinth.com/mod/sodium/changelog) (search summary)
- **Minecraft: Bedrock Edition (RenderDragon).** Community documentation lists D3D11, D3D12 and D3D12 with ray tracing on Windows; OpenGL ES on Android; Metal on Apple platforms; Vulkan on Switch; GNM on PlayStation. RenderDragon is described as built over Mojang's closed fork of bgfx. — [Bedrock native modding wiki](https://bedrock-native-modding.github.io/wiki/rendering/overview.html); [Miraheze Minecraft wiki: RenderDragon](https://minecraft.miraheze.org/wiki/RenderDragon) (search summaries; unofficial sources)
- **Luanti (formerly Minetest).** C++ with its own Irrlicht fork (IrrlichtMt, kept in-tree and not buildable separately). OpenGL 2.0 became the minimum in 5.11 (February 2025). 5.15 (January 2026) made SDL mandatory and introduced the "opengl3" driver path with array textures; Android uses OpenGL ES. 5.16 was released on 24 May 2026. — [Luanti blog: 5.11.0](https://blog.luanti.org/2025/02/14/5.11.0-released/); [GamingOnLinux: 5.15](https://gamingonlinux.com/2026/01/luanti-formerly-minetest-v5-15-brings-ui-improvements-mod-upgrades-and-a-big-performance-boost); [Luanti blog: 5.16](https://blog.luanti.org/2026/05/24/5.16-released/) (search summaries)
- **Veloren.** Rust; migrated its renderer from gfx (OpenGL backend only) to wgpu; a FreeBSD port note says Vulkan is required by default on Linux/BSD. — [Veloren devblog 67](https://veloren.net/devblog-67); [FreeBSD ports review](https://reviews.freebsd.org/R11:609b3b168f392f5a36779fe4a33ce9d8ae4f5f46) (search summaries; sources are older than 2026)
- **Vintage Story.** C# with OpenGL through OpenTK. The developer describes "our own cross-platform game engine written in C# and OpenGL". OpenTK's project list shows it on OpenTK 4.8.2 with OpenGL 3.3. Wikipedia says the engine began as a fork of ManicDigger. — [Vintage Story wiki: Programming languages](https://wiki.vintagestory.at/index.php/Modding:Programming_Languages); [OpenTK: Projects using OpenTK](https://opentk.net/resources.html); [Wikipedia: Vintage Story](https://wikipedia.com/wiki/Vintage_Story) (search summaries)
- **Cubyz.** Zig (rewritten from Java starting August 2022); OpenGL 4.3+ required; Windows and Linux only; a forum reply from the developers says using MoltenVK is "the plan" for macOS, implying a future Vulkan path. — [Cubyz README](https://github.com/pixelguys/cubyz); [Ziggit thread](https://ziggit.dev/t/cubyz-a-voxel-game-written-in-zig/8406) (search summaries; the MoltenVK plan is a forum comment)
- **Teardown.** Custom engine; a third-party frame analysis says the renderer is built on OpenGL 3.3 and ray-marches voxel volumes rather than rasterising triangle meshes. It is not a blocky-chunk mesh renderer. — [Teardown breakdown](https://juandiegomontoya.github.io/teardown_breakdown.html); [acko.net: Teardown frame teardown](https://acko.net/blog/teardown-frame-teardown/) (search summaries; third-party analyses)
- Teardown's creator is working on a new voxel engine not intended for Teardown itself. — [80.lv](https://80.lv/articles/teardown-creator-is-working-on-a-new-voxel-engine) (search summary)
- **Hytale.** Launched in early access on 13 January 2026 on its "legacy" engine: C# client, Java server. A C++ cross-platform rewrite begun under Riot was abandoned when the founders reacquired the game in November 2025. — [Contabo: What is Hytale](https://contabo.com/blog/what-is-hytale); [Wikiwand: Hytale](https://wikiwand.com/en/articles/Hytale) (search summaries; secondary sources)
- Hytale's client renders through OpenGL: published system requirements call for OpenGL 4.1 support and say future versions may need Vulkan 1.3 and DirectX 12; a shader mod works by intercepting the game's OpenGL shaders. — [Pro Game Guides: Hytale system requirements](https://progameguides.com/hytale/hytale-system-requirements-can-you-run-it/); [CurseForge: Hyshade](https://www.curseforge.com/hytale/mods/hyshade) (search summaries; secondary sources)

### Inferences
- OpenGL 3.3 to 4.3 is demonstrably sufficient for commercially successful voxel games in 2026 (Vintage Story, Hytale at 4.1). The API has not been the limiting factor for any of them.
- The two projects with the largest engineering budgets (Mojang, Hypixel) both name Vulkan as their future, and Mojang's stated reasons are macOS deprecation and the feature ceiling, not Windows or Linux problems.
- Mojang reverting the snapshot default from Vulkan back to OpenGL within one release cycle shows that even a well-funded team finds a Vulkan port hard to stabilise across consumer hardware. A solo developer starting on Vulkan takes on the same driver-diversity risk, but without legacy code to port.
- Hytale requiring OpenGL 4.1 exactly matches the last version Apple supports, which suggests the version was chosen to keep macOS possible (inference only).
- Language pairings seen in the wild: Java+LWJGL+OpenGL (Minecraft), C#+OpenTK+OpenGL (Vintage Story, Hytale's client is C#), C+++OpenGL (Luanti, Teardown), Zig+OpenGL (Cubyz), Rust+wgpu (Veloren).

### Gaps
- Whether Minecraft Java 26.2 final shipped with Vulkan as experimental, and what later 2026 releases did with the default, was not confirmed. The Mojang article's publication date was not retrieved because the page fetch timed out.
- No official Mojang documentation of RenderDragon's backends was found.
- No official Hypixel statement on Hytale's graphics API was found; the OpenGL 4.1 figure comes from secondary sites repeating the published requirements.
- Veloren's current wgpu version and 2026 renderer state were not confirmed.
- Vintage Story's current OpenGL version in its 2026 releases was not confirmed.
- Whether Cubyz has started a Vulkan port was not confirmed.

## 6. Supporting libraries

### Takeaway
The supporting stack is mature and mostly language-neutral C: SDL3 or GLFW for windows and input, Dear ImGui for debug UI, miniaudio or SDL audio for sound, Tracy for profiling. None of these choices constrains the graphics decision except that SDL3 bundles a GPU API and Rust has its own parallel ecosystem (winit, egui, glam, Rapier).

### Cited Findings

**Windowing and input**
- SDL 3.4.x is current (3.4.16 the latest point release found); 3.4 added native PNG support. SDL covers windowing, input, gamepads, audio and the GPU API in one C library. — [SDL 3.4.0 announcement](https://discourse.libsdl.org/t/announcing-sdl-3-4-0/65438); [Linuxiac: SDL 3.4](https://linuxiac.com/sdl-3-4-brings-native-png-support-and-expanded-gpu-rendering-features/) (search summaries)
- GLFW 3.5.1 is the latest version found; its docs were last updated 31 July 2026. — [GLFW 3.5 docs](https://www.glfw.org/docs/3.5/pages.html) (search summary; release notes not read)
- Luanti made SDL mandatory for its client in 5.15, an example of a voxel engine standardising on SDL. — [GamingOnLinux](https://gamingonlinux.com/2026/01/luanti-formerly-minetest-v5-15-brings-ui-improvements-mod-upgrades-and-a-big-performance-boost) (search summary)

**UI**
- Dear ImGui: the 1.92 series runs to v1.92.9b, and a v1.93.0 tag is listed. 1.92.0 added a backend protocol for creating, updating and destroying textures (dynamic font atlas). An official WebGPU backend (`imgui_impl_wgpu`) exists. — [Dear ImGui releases](https://github.com/ocornut/imgui/releases); [imgui_impl_wgpu.cpp mirror](https://flutter.googlesource.com/third_party/imgui/+/refs/heads/docking/backends/imgui_impl_wgpu.cpp) (search summaries)
- Hytale uses WebAssembly for its UI, per a secondary overview. — [Contabo](https://contabo.com/blog/what-is-hytale) (search summary; secondary)

**Audio**
- Steam Audio (spatial audio: HRTF, occlusion, reverb) is fully open source under Apache 2.0 since SDK 4.5.2 in February 2024. — [Phoronix](https://www.phoronix.com/news/Steam-Audio-SDK-Fully-Open); [Steam news](https://store.steampowered.com/news/app/596420/view/7745698166044243232) (search summaries)
- FMOD: free Indie licence for developers with under $200k revenue per year and a development budget under $600k; a paid Indie tier at $2,000 above the free threshold. — [FMOD licensing](https://www.fmod.com/licensing) (search summary)
- OpenTK describes itself as a C# wrapper for OpenGL, OpenAL and OpenCL, so C# engines commonly get OpenAL through it. — [OpenTK GitHub](https://github.com/opentk/opentk) (search summary)

**Math**
- glam (Rust): latest is in the 0.34.x line (0.34.1 on 6 October 2026 per lib.rs; 0.34.3 on 8 November 2026 per since.dev). 0.34.0 ended the pre-1.0 breaking-change period, with 1.0 as the stated next target. — [lib.rs: glam](https://lib.rs/crates/glam); [since.dev: glam](https://since.dev/packages/crates/glam) (search summaries; the two disagree on the latest patch)

**Noise**
- FastNoise2 has reached v1.0.0 ("1.0 Release!") with a v1.0.1 fix; dates not shown. — [FastNoise2 releases](https://github.com/Auburn/FastNoise2/releases) (search summary)

**Physics**
- Rapier (Rust): v0.36.0 added soft-body simulation (September 2026); Dimforge published a Q3 2026 technical report covering performance work and bindings. — [Dimforge: soft bodies, September 2026](https://dimforge.com/blog/2026/09/25/advanced-soft-bodies-for-games-in-the-rapier-physics-engine/); [Dimforge Q3 2026 report](https://dimforge.com/blog/2026/10/25/dimforge-Q3-technical-report/) (search summaries)

**Image loading**
- SDL 3.4 has native PNG support built in. — [Linuxiac](https://linuxiac.com/sdl-3-4-brings-native-png-support-and-expanded-gpu-rendering-features/) (search summary)

### Inferences
- A voxel game does not need a physics engine at first. Block worlds use axis-aligned bounding-box collision against the voxel grid (swept AABB), written by hand in a few hundred lines; this is how Minecraft-style games work, and a general rigid-body engine cannot consume a chunked voxel world efficiently without custom collision shapes. Jolt or Rapier become relevant only for ragdolls, vehicles or loose physics props. (Background knowledge; uncited.)
- Unverified this session (background knowledge, long-stable): miniaudio is a single-file public-domain/MIT-0 C audio library; OpenAL Soft is LGPL; Wwise has a free tier with asset limits; GLM is the header-only C++ maths library mirroring GLSL; cglm is its C counterpart; stb_image is the usual single-header image loader; FastNoiseLite is the portable single-file predecessor to FastNoise2 with ports to many languages (C, C++, C#, Java, Go, Rust, Zig, GLSL, HLSL), while FastNoise2 is C++ with SIMD and a node graph; Jolt Physics is the C++ engine used by Horizon Forbidden West and is Godot's built-in 3D physics option; Tracy is a C++ frame profiler with C API and bindings for Rust, Zig and Odin, including GPU zones for OpenGL, Vulkan and D3D; winit is the Rust windowing crate normally paired with wgpu; egui is the Rust immediate-mode UI with a wgpu backend; RmlUi is an HTML/CSS-like retained UI for C++; Clay is a small C layout library that needs your own renderer.
- Language coverage summary (inference): C libraries (SDL3, GLFW, miniaudio, cglm, stb, FastNoiseLite, Dear ImGui via cimgui/dcimgui, Tracy's C API) bind cleanly into Zig and Odin (Odin ships vendor bindings for several) and are usable from C#, Go and Rust. C++-only libraries (GLM, Jolt, FastNoise2, RmlUi, Magnum) are awkward outside C++ unless a C wrapper exists. Rust has native equivalents for all categories.
- Dear ImGui is the default debug UI for a custom engine but is not designed for player-facing game UI; in-game menus and inventories are usually hand-built or done with RmlUi/Clay-style libraries.

### Gaps
- Not verified this session: current versions and 2026 maintenance status of miniaudio, OpenAL Soft, Tracy, Jolt Physics, GLM, cglm, FastNoiseLite, winit, egui, RmlUi, Clay, stb_image. The combined search for these returned only Dear ImGui and GLFW results.
- Wwise licensing terms were not retrieved.
- FastNoise2 1.0 release date was not found.
- Quality of specific Zig, Odin, C# and Go bindings for each library was not surveyed.

## 7. Shader authoring, tooling and hot reload

### Takeaway
The practical choice in late 2026 is between GLSL (OpenGL, and still common on Vulkan), HLSL via DXC (D3D12, SDL_GPU, Vulkan), WGSL (wgpu and WebGPU) and Slang, which Khronos now hosts and promotes as the main language in its Vulkan tutorial. Hot reload is a small, well-understood feature: watch files, recompile, validate, swap the pipeline, keep the old one on failure.

### Cited Findings
- Khronos launched the Slang Initiative in November 2024, hosting the open-source Slang compiler contributed by NVIDIA. Slang ships in the Vulkan SDK as one of the shading language options. — [Khronos: Slang Initiative](https://www.khronos.org/news/permalink/khronos-group-launches-slang-initiative-hosting-open-source-compiler-contributed-by-nvidia); [Vulkan Guide: Slang](https://docs.vulkan.org/guide/latest/slang.html) (search summaries)
- The Khronos Vulkan Tutorial now uses Slang as its main shading language. NVIDIA's nvpro-samples were being moved from GLSL to Slang (SIGGRAPH 2026 talk). — [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/00_Introduction.html); [Khronos developer library, shading language tag](https://www.khronos.org/developers/library/tag/shadinglanguage) (search summaries)
- Slang release tags use a year-based scheme; v2026.9.1 was the newest tag seen on a third-party mirror. Per a README mirror, Slang's Metal target and its WebGPU/WGSL target are both labelled experimental. — [Slang releases](https://github.com/shader-slang/slang/releases); [ecosyste.ms mirror of Slang README](https://awesome.ecosyste.ms/projects/github.com%2Fshader-slang%2Fslang) (search summaries; the "experimental" labels may be out of date)
- Khronos's 2024 positioning: Slang and HLSL are on "complementary evolutionary paths". Microsoft presented "HLSL - Decades in the Making" at SIGGRAPH 2026, and shipped Shader Model 6.9 in February 2026. — [Khronos: Slang Initiative](https://www.khronos.org/news/permalink/khronos-group-launches-slang-initiative-hosting-open-source-compiler-contributed-by-nvidia); [DirectX blog: SM 6.9](https://devblogs.microsoft.com/directx/shader-model-6-9-retail-and-more/) (search summaries)
- Khronos ran a 2026 Real-Time Shading Ecosystem Survey (16 June to 10 July 2026, 404 responses). — [Khronos: Real-time shading BoF, SIGGRAPH 2026](https://www.khronos.org/developers/linkto/real-time-shading-bof-sigg26) (search summary; results not read)
- OpenGL 4.6 can ingest SPIR-V. — [GamingOnLinux](https://gamingonlinux.com/2017/07/opengl-46-officially-released) (search summary)
- SDL_GPU workflow: write HLSL, compile offline with SDL_shadercross to SPIR-V, DXIL and MSL; or ship SPIR-V and translate at runtime to avoid a runtime dependency on `dxcompiler`. — [SDL wiki: CategoryGPU](https://wiki.libsdl.org/SDL3/CategoryGPU); [Moonside Games](https://moonside.games/posts/introducing-sdl-shadercross/) (second is a search summary)
- wgpu: WGSL is the native language, compiled by naga; recent releases added WGSL `enable` extensions and feature-gated 16-bit integers. — [wgpu releases](https://github.com/gfx-rs/wgpu/releases)
- bgfx: own GLSL-like dialect compiled by its `shaderc` tool through a long cross-compilation chain. — [bkaradzic.github.io](https://bkaradzic.github.io/posts/webgpu)
- Hot reload patterns seen in real code: a file watcher (the `notify` crate in Rust) with debouncing so rapid editor saves cause one reload; parse and validate the new source (naga) before swapping; keep the last working shader if compilation fails. — [par-term shader_watcher.rs](https://docs.rs/par-term/0.19.0/src/par_term/shader_watcher.rs.html); [comfy-wgpu hot_reload.rs](https://docs.rs/comfy-wgpu/latest/src/comfy_wgpu/hot_reload.rs.html) (search summaries)
- A Vulkan/D3D12 write-up compiles GLSL to SPIR-V with glslang or glslc (or HLSL with DXC) on file change and queues changed files for recompilation under a mutex. — [Nicolas Wejdell: shader hot compile](https://wejdell.github.io/shader-hot-compile/) (search summary)
- Hytale's shaders are plain OpenGL shaders that a mod can intercept before compilation. — [CurseForge: Hyshade](https://www.curseforge.com/hytale/mods/hyshade) (search summary)

### Inferences
- Shader language follows the graphics stack: OpenGL means GLSL; wgpu means WGSL (naga also accepts GLSL and SPIR-V input); SDL_GPU means HLSL through shadercross, or anything that emits SPIR-V; Vulkan accepts GLSL, HLSL or Slang via SPIR-V; D3D means HLSL.
- Slang is the only language with first-party momentum across Vulkan, D3D12 and (experimentally) Metal and WGSL, so it is the most future-proof choice for a Vulkan or SDL_GPU engine; its Metal and WGSL back ends should be verified before depending on them.
- A voxel game's shaders are small (unpack vertex, sample array texture, apply light, AO and fog), so shader language choice matters less than for a general engine and is cheap to change later.
- Hot reload in a custom engine is typically: watch the shader directory; on change, recompile on a worker thread; if it compiles, build a new pipeline or program object and swap it at a frame boundary, destroying the old one after the GPU is done with it; if not, log the error and keep the old one. In OpenGL this is re-linking a program object; in Vulkan/D3D12/wgpu/SDL_GPU it means recreating the pipeline state object, which is why engines keep pipeline creation data-driven.

### Gaps
- No Slang-specific hot reload example was found.
- Whether SDL_shadercross accepts Slang input directly was not established; Slang can reach SDL_GPU through its SPIR-V or HLSL output (inference).
- Current stability labels for Slang's Metal and WGSL targets in the 2026 releases were not confirmed from the primary repository.
- Results of the Khronos 2026 shading survey were not read.
- Status of the plan for HLSL/DXC to adopt SPIR-V as a D3D interchange format was not retrieved.

## 8. Learning paths the major tutorials assume

### Takeaway
learnopengl.com remains the reference beginner course and assumes no graphics knowledge, but it teaches OpenGL 3.3 style. The Vulkan material has been substantially refreshed in 2026 (Khronos tutorial on 1.4, "How to Vulkan in 2026" on 1.3), and vkguide explicitly assumes prior OpenGL or DirectX experience.

### Cited Findings
- learnopengl.com: still described in 2026 as the best graphics learning resource by multiple experienced commenters; the thread about it reached 270 points. — [Hacker News](https://news.ycombinator.com/item?id=49022634)
- Vintage Story ships on OpenGL 3.3, the same version learnopengl.com teaches. — [OpenTK: Projects using OpenTK](https://opentk.net/resources.html) (search summary)
- vkguide.dev: targets Vulkan 1.3 (a legacy edition targets 1.1). Chapters: setup; initialisation and render loop; compute-shader drawing; mesh drawing with the graphics pipeline; textures and descriptor management; glTF scene loading; plus GPU-driven rendering articles and "Project Ascendant", which covers high-performance voxel and mesh rendering. It is aimed at readers who know 3D graphics basics and have used OpenGL or DirectX, and does not teach linear algebra. No update date is shown; it calls itself a work in progress. — [vkguide.dev](https://vkguide.dev/)
- Khronos Vulkan Tutorial (docs.vulkan.org, the maintained successor to vulkan-tutorial.com): targets a Vulkan 1.4 baseline with dynamic rendering instead of render passes, timeline semaphores, and Slang; includes a "Building a Simple Engine" section and a SIGGRAPH 2026 course using shader objects, dynamic rendering and descriptor heaps. — [Khronos Vulkan Tutorial introduction](https://docs.vulkan.org/tutorial/latest/00_Introduction.html); [SIGGRAPH 2026 course](https://docs.vulkan.org/tutorial/latest/courses/siggraph2026_vk_tutorial/00_Overview.html) (search summaries)
- "How to Vulkan in 2026" (Sascha Willems, howtovulkan.com, January 2026): single page, single source file, C-style code with C headers, Vulkan 1.3 baseline with dynamic rendering, buffer device address and descriptor indexing; renders multiple lit textured models. The author warns that many other Vulkan tutorials are still 2016-style. — [saschawillems.de](https://saschawillems.de/blog/2026/01/03/new-how-to-vulkan-in-2026-tutorial/)
- Khronos Vulkan-Samples include "Hello Triangle with Vulkan 1.3 Features". — [Vulkan Samples](https://docs.vulkan.org/samples/latest/samples/api/hello_triangle_1_3/README.html) (search result)
- A 2026 commercial WebGPU guide exists, and Chrome's developer blog publishes per-release "New in WebGPU" posts (145 in January 2026, 146 after). — [Chrome: New in WebGPU 145](https://developer.chrome.com/blog/new-in-webgpu-145); [Chrome: New in WebGPU 146](https://developer.chrome.com/blog/new-in-webgpu-146) (search summaries)

### Inferences
- Dated or at risk of being dated: the original vulkan-tutorial.com (Vulkan 1.0 style with render passes and framebuffers; superseded by the Khronos-hosted version), vkguide's legacy 1.1 edition, and any Vulkan material that predates dynamic rendering. learnopengl.com is dated only in API style (3.3 bind-to-edit rather than 4.5 direct state access); its rendering concepts are not dated.
- A sensible sequence that matches what the tutorials assume: learnopengl.com through the "Getting started" and "Lighting" sections for concepts, then either stay on OpenGL 4.5/4.6 for the voxel engine or move to vkguide/Khronos tutorial/How to Vulkan with those concepts in hand. vkguide's own prerequisites make this the path its author intends.
- For the wgpu route the equivalents are Learn Wgpu (Rust, by sotrh) and WebGPU Fundamentals (JavaScript/WGSL, by the WebGL Fundamentals author); given wgpu's quarterly breaking releases, any Rust tutorial is likely to be one or more major versions behind and will need small API fixes while following it (inference; not verified).
- For SDL_GPU the learning material is thinner: the official wiki, the SDL_gpu examples repository and community blog posts. It assumes the reader already understands pipelines and passes, which makes it a better second API than a first.
- For D3D11, rastertek's tutorials and the DirectXTK wiki are the usual recommendations; the HN thread's point that D3D11 lacks a LearnOpenGL-quality resource still stands.

### Gaps
- Not verified this session: which wgpu version Learn Wgpu currently targets; whether WebGPU Fundamentals is up to date; the state of rastertek's D3D11/D3D12 series; the state of the SDL_gpu examples repository; whether learnopengl.com has had any content updates.
- Whether vulkan-tutorial.com itself now redirects to or mirrors the Khronos version was not checked.
- No voxel-specific tutorial series was evaluated for currency.
