# Vulkan and other explicit graphics APIs from Rust, compared with wgpu (December 2026)

Research date: 2026-12-09. Versions and dates were checked in this session against crates.io's API, GitHub, docs.rs or project pages unless a line says otherwise.

How to read the labels:

- **Verified** means I read it on the linked page in this session.
- **Search summary** means I saw it only in a search-engine digest of the page and did not open the page. It is weaker evidence.
- **Measured (by me)** means I downloaded the source file and counted lines myself.
- **Inference**, **Opinion**, **Anecdote** and **Estimate** are marked where they occur.

A few terms are used throughout:

- **Explicit (or "modern") graphics API**: Vulkan, Direct3D 12 and Metal. In these APIs the program, not the driver, manages GPU memory, synchronisation and resource state.
- **Binding** (in Rust): a crate that exposes a C library's functions to Rust. A *raw* or *thin* binding keeps the C API's shape, and every call is `unsafe`.
- **`unsafe`** (in Rust): a block where the compiler stops guaranteeing memory safety and the programmer takes over. A mistake there can crash the program or the GPU driver instead of producing a compile error.
- **Validation layers**: optional Vulkan debugging layers from the Vulkan SDK. They check every call while you develop and print errors. They are the main way to find mistakes in raw Vulkan.

## Summary

- **ash** (the standard thin Vulkan binding) is actively developed but has not *released* since April 2024. The latest crates.io version is 0.38.0, which carries Vulkan 1.3.281 headers. The master branch is on Vulkan 1.4.352 and had commits as recently as 8 December 2026. A "0.39 with Vulkan 1.4" milestone has been open since then, with a placeholder due date. wgpu itself depends on ash 0.38, so ash is not going away. Almost everything in an ash renderer is `unsafe`: ash's own examples wrap the whole of `main` in one `unsafe` block.
- **vulkano** (a safe, higher-level Vulkan wrapper) is maintained by a small group, and most recent commits come from one person. Its last release was 0.35 (February 2025, with a 0.35.2 dependency patch in August 2025). Master has had large breaking changes since then. Its official guide covers only the basics, and its history is one of repeated API rewrites. It is usable, but it is the riskiest of the three for a multi-year solo project.
- **Other routes**: vulkanalia (an ash-like Vulkan binding with a full Rust port of vulkan-tutorial.com) is alive. erupt is in maintenance mode and its author points people to ash. The `metal` crate is deprecated in favour of `objc2-metal`. `windows-rs` gives raw Direct3D 12 and is very active. `sdl3` (the Rust SDL3 bindings) has a `gpu` module and frequent releases, but its README says the bindings are still mid-migration.
- **Learning**: wgpu has one maintained, complete Rust tutorial (Learn Wgpu, updated 5 December 2026). For Vulkan in Rust, the best maintained resource is the vulkanalia tutorial, a port of vulkan-tutorial.com. It uses the older render-pass style and the vulkanalia crate, not ash. The ash-based ports of the same tutorial were last pushed between 2021 and 2025. There is no Rust port of vkguide, and none of the official Khronos "Vulkan in 2026" material. Learning Vulkan from Rust in practice means following a C++ tutorial and translating it.
- **Effort, measured by me**: a wgpu window-plus-triangle example is about 300 lines of code. ash's triangle example is about 430 lines plus about 560 lines of shared setup, so roughly 1,000. vulkano's triangle is about 460 lines, or about 300 with its utility crate. For a textured, depth-tested scene: ash's texture example is about 770 lines plus the same 560 of setup. Learn Wgpu's depth-buffer chapter is about 750 lines plus a 160-line texture module, and that includes optional browser support and the tutorial's camera and instancing code.
- **What wgpu hides**: memory allocation, synchronisation, image layout transitions, swapchain (presentation) details, descriptor pools and pipeline barriers. Synchronisation and memory are real concepts. The rest is mostly bookkeeping.
- **Missing from wgpu, as of v31.0.1**: mesh shaders, ray tracing and bindless-style texture arrays are present but experimental or native-only. There is no direct control of multiple queues. Sparse resources were not found in the feature list. Multi-draw indirect (one call that issues many draws) is broadly available, and its count variant is native-only. Push constants have been renamed "immediates" and are now available on web and native, which corrects the earlier research pass.
- **Recommendation (opinion)**: start on wgpu. Revisit raw Vulkan (ash or vulkanalia) as a deliberate second project after the first milestone, once the learner knows Rust and the rendering concepts. The main reason: this person is learning Rust, 3D maths and GPU concepts at once, and wgpu is the only option with a current, complete Rust tutorial. The one thing that would tip it the other way is if learning Vulkan itself, rather than rendering, is the goal.
- **Performance at scale (inference backed by some measurements)**: for a blocky voxel game, the engine's own design (meshing, culling, chunk management, upload batching and threading) sets the performance ceiling before the wgpu layer does. wgpu's overhead is CPU-side and is estimated at 5 to 10 percent typically, worst case about 2x on state-change-heavy loops. A GPU-driven renderer (one multi-draw call per frame, compute culling) runs on wgpu today. Player count is mainly a server and networking concern.

## 1. ash

**Verified facts**

- **Latest release**: `ash` 0.38.0+1.3.281, published 1 April 2024, which is still the newest version on crates.io on 9 December 2026. Before that came 0.37.3 (May 2023) and 0.37.0 (March 2022). Sources: [crates.io API: ash](https://crates.io/api/v1/crates/ash); [ash releases](https://github.com/ash-rs/ash/releases)
- **Cadence**: the 0.38.0 notes say it came after "over two years of collecting breaking changes". Breaking releases are rare, roughly every two years. Source: [ash 0.38.0 release](https://github.com/ash-rs/ash/releases)
- **Master is active and ahead of the release.** Recent commits: 8 December 2026 (VK_KHR_fragment_shading_rate), 21 November, 28 October, 23 October and 27 July 2026. On 20 May 2026 it updated to Vulkan-Headers 1.4.352. In May 2026 it added VK_EXT_descriptor_heap, VK_EXT_device_generated_commands and helper wrappers for Vulkan 1.4 core functions. Source: [ash commits](https://github.com/ash-rs/ash/commits/master)
- **Next release**: a GitHub milestone "Ash 0.39 with Vulkan 1.4" says "Release the next (breaking) version of Ash now that Vulkan 1.4 is out". It has 21 open items, including a pending update to Vulkan-Headers 1.4.370 (last touched 4 December 2026). The due date is a placeholder (6 December 2100). Source: [ash milestone 2](https://github.com/ash-rs/ash/milestone/2)
- **Vulkan versions**: the README says ash supports Vulkan 1.1, 1.2, 1.3 and 1.4. The released 0.38 crate is generated from 1.3.281 headers; the 1.4 bindings are on master. Sources: [ash README](https://github.com/ash-rs/ash); [crates.io](https://crates.io/api/v1/crates/ash)
- **Safety model**: the README says "No validation, everything is **unsafe**". It does add type safety, builder structs with lifetime checking, and loading of function pointers. Source: [ash README](https://github.com/ash-rs/ash)
- **Measured (by me): how much is `unsafe`.** ash's own `triangle.rs` and `texture.rs` examples open a single `unsafe {` block near the top of `main` and keep the whole program inside it. Sources: [ash-examples triangle.rs](https://github.com/ash-rs/ash/blob/master/ash-examples/src/bin/triangle.rs); [texture.rs](https://github.com/ash-rs/ash/blob/master/ash-examples/src/bin/texture.rs)
- **Runtime loading**: the default `loaded` feature finds the Vulkan library at runtime, so building does not need Vulkan development packages. `linked` links it at build time instead. Source: [ash README (raw)](https://raw.githubusercontent.com/ash-rs/ash/master/README.md)
- **Who depends on it**: wgpu's workspace pins `ash = "0.38"`, so every wgpu Vulkan user also pulls in ash. This explains ash's 25.7 million downloads in the last 90 days. Sources: [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml); [crates.io](https://crates.io/api/v1/crates/ash)
- **Forks with newer headers exist**: `jay-ash` 0.2.0+1.4.341 is described as ash 0.38 with Vulkan 1.4.341 bindings. `tracel-ash` 0.39.x is a separate crate. Sources: [jay-ash on lib.rs](https://lib.rs/crates/jay-ash); [tracel-ash on lib.rs](https://lib.rs/crates/tracel-ash) (search summaries)

**Companion crates (verified on crates.io unless noted)**

| Job | Crate | Latest version (date) | Notes |
|---|---|---|---|
| GPU memory allocation | `gpu-allocator` | 0.28.0 (26 Sep 2025); repo pushed 23 Nov 2026 | Pure-Rust allocator for Vulkan, D3D12 and Metal. wgpu itself uses it. — [crates.io](https://crates.io/api/v1/crates/gpu-allocator); [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml) |
| GPU memory allocation | `vk-mem` (bindings to AMD's Vulkan Memory Allocator, "VMA") | 0.5.0 (12 Aug 2025); repo pushed 8 Jul 2026 | Wraps the industry-standard C++ allocator. — [crates.io](https://crates.io/api/v1/crates/vk-mem) |
| Window surface | `ash-window` | 0.13.0 (1 Apr 2024) | Creates the Vulkan surface (the object that links Vulkan to a window) from a `raw-window-handle`. A pending PR updates its winit dev-dependency from 0.29 to 0.30. — [crates.io](https://crates.io/api/v1/crates/ash-window); [milestone](https://github.com/ash-rs/ash/milestone/2) |
| Windowing and input | `winit` | 0.30.13 stable (2 Mar 2026); 0.31.0-beta.5 (8 Dec 2026) | Same crate wgpu users use. — [crates.io](https://crates.io/api/v1/crates/winit) |
| Shader compilation | `shaderc` (Google's GLSL/HLSL compiler) | 0.10.1 (6 Sep 2025) | Compiles GLSL to SPIR-V (Vulkan's shader bytecode). Needs a C++ build or a prebuilt library. — [crates.io](https://crates.io/api/v1/crates/shaderc) |
| Shader compilation | `naga` | 31.0.1 (5 Dec 2026) | wgpu's shader translator. It can output SPIR-V from WGSL or GLSL and can be used without wgpu. — crates.io API (checked by curl) |
| Shader compilation | Slang (`shader-slang`) | 0.1.0 (Jul 2025) | Rust bindings for the Slang compiler that the Khronos tutorial now uses. Young. — crates.io API (checked by curl) |
| Shaders in Rust | `spirv-builder` (rust-gpu) | 0.11.0 (13 Oct 2026) | Writes shaders in Rust itself. — crates.io API (checked by curl); [Rust GPU blog](https://rust-gpu.github.io/blog/2025/07/25/rust-on-every-gpu/) (search summary) |

**Inference**

- ash is healthy as a codebase, but its release process is slow. A beginner starting today on the crates.io release gets Vulkan 1.3.281 bindings. These are enough for dynamic rendering, synchronization2 and buffer device address, which are the main features that make Vulkan easier, so the lag matters little for learning. Expect one large breaking upgrade when 0.39 ships.

## 2. vulkano

**Verified facts**

- **Latest release**: 0.35.0 on 7 February 2025, 0.35.1 on 9 February 2025, and 0.35.2 on 16 August 2025. The August release also patched 0.33.1 and 0.34.2 to fix a `bytemuck` dependency, and crates.io shows 0.35.0, 0.35.1, 0.34.0, 0.34.1 and 0.33.0 as yanked. Nothing has been released since August 2025. Sources: [crates.io API: vulkano](https://crates.io/api/v1/crates/vulkano); [vulkano CHANGELOG](https://raw.githubusercontent.com/vulkano-rs/vulkano/master/CHANGELOG.md)
- **Stated cadence**: the README says minor releases "typically" come every 1 to 3 months. The actual gap is now 16 months since 0.35.2 and 22 months since 0.35.0. Sources: [vulkano README](https://github.com/vulkano-rs/vulkano); [crates.io](https://crates.io/api/v1/crates/vulkano)
- **Contributor activity**: of the 25 most recent master commits (10 September to 30 November 2026), most are by marc0246, with changelog commits by AustinJ235 and single contributions from Cyborus04 and angli66. The repo was last pushed 30 November 2026. It has 5.2k stars and 87 open issues. Sources: [vulkano commits](https://github.com/vulkano-rs/vulkano/commits/master); [GitHub API](https://api.github.com/repos/vulkano-rs/vulkano)
- **Self-description**: vulkano aims to make invalid Vulkan usage impossible in safe code, through compile-time and runtime checks, and handles GPU synchronisation automatically. The README says no project in the Rust Vulkan ecosystem has a stable release, that APIs change in breaking ways, and that its guide is "a little" outdated. Source: [vulkano README](https://github.com/vulkano-rs/vulkano)
- **What 0.35 hides compared with ash**: memory allocation (built-in allocators), command-buffer and descriptor-set allocators, and automatic synchronisation. There is also `vulkano-taskgraph`, which builds a dependency graph of GPU tasks and synchronises them automatically. In 0.35, draw and dispatch commands became `unsafe`. 0.35 depends on ash 0.38 (Vulkan 1.3.281), winit 0.30 and Rust 1.75. Sources: [CHANGELOG](https://raw.githubusercontent.com/vulkano-rs/vulkano/master/CHANGELOG.md); [vulkano-taskgraph docs](https://docs.rs/vulkano-taskgraph) (search summary)
- **API churn**: every release from 0.31 to 0.35 contains broad renames and reworks, including buffer types merged, allocators reworked twice, command buffer types merged and `Surface` changed. The unreleased master section lists many more breaking changes: the `shader!` macro now generates `unsafe` functions to fix "a long-standing soundness issue", `shaderc` is removed and `glslc` must be on PATH, allocator traits are renamed, a `Pipeline` trait has become an enum, and the minimum Rust version is now 1.88. A recent allocator bug could alias resources on the same memory page. Sources: [vulkano releases](https://github.com/vulkano-rs/vulkano/releases); [CHANGELOG](https://raw.githubusercontent.com/vulkano-rs/vulkano/master/CHANGELOG.md)
- **Learning material**: the official guide at vulkano.rs covers initialisation, buffers, compute, images, the graphics pipeline with render passes, and windowing/swapchain. It stops before depth buffers, textures on 3D meshes and model loading. Source: [vulkano.rs](https://vulkano.rs/). One search digest says the guide tells readers to use vulkano 0.34.0 (search summary of [vulkano.rs](https://vulkano.rs/06-graphics-pipeline/05-pipeline-creation.html)).
- **Compile times and overhead**: I found no current measurements. The only compile-time figure found is from 2016: about 10 s debug and 30 s release for the triangle. Source: [Rust forum, 2016](https://users.rust-lang.org/t/presentation-of-the-vulkano-library/5642) (search summary, very old). One numerical-computing guide warns that the CPU-side state tracking behind automatic barriers can cause performance problems that are hard to fix later. Source: [numerical-rust-gpu guide](https://numerical-rust-gpu-96deb7.pages.in2p3.fr/05-execution.html) (search summary)

**Opinion and anecdote**

- **Anecdote**: a University of Liège master's thesis, "Minecraft Clone in Rust and Vulkan" (Henry Leclipteur, defended January 2025), chose vulkano because the author was a beginner in both Rust and Vulkan. It contrasted vulkano with ash, "a thin wrapper". Sources: [MatheO record](https://matheo.uliege.be/handle/2268.2/22449); [thesis PDF](https://matheo.uliege.be/bitstream/2268.2/22449/7/Minecraft_Clone_thesis.pdf) (search summaries; the PDF server refused my connection, so I could not read the thesis's findings)
- **Anecdote**: Minceraft, a small active hobby voxel game (pushed 29 November 2026), uses vulkano with GPU-driven indirect drawing and frustum culling. Source: [pingpong74/Minceraft](https://github.com/pingpong74/Minceraft) (search summary)

**Inference: is it reasonable in late 2026?** It works, and it is the gentlest way to see real Vulkan objects from safe Rust. Three things count against it for this person. Development depends mainly on one committer. There has been no release for 16 months, while master has already broken much of the API. Its guide is thin and versioned behind the crate. A learner would either use a 2025 release that will soon be obsolete, or track git master. Neither is good for a multi-year solo project. vulkano also hides synchronisation and memory, the two Vulkan topics that would most justify leaving wgpu.

## 3. Other Rust routes to an explicit API

| Route | Status | Evidence |
|---|---|---|
| **vulkanalia** (Vulkan binding, "heavily inspired by" ash) | **Alive.** 0.35.0 on 15 Feb 2026, roughly monthly releases through late 2025; repo pushed 4 Dec 2026. Includes `vulkanalia-vma` (VMA integration). Hosts the best-maintained Rust Vulkan tutorial (section 4). | [crates.io](https://crates.io/api/v1/crates/vulkanalia); [README](https://github.com/KyleMayes/vulkanalia); [GitHub API](https://api.github.com/repos/KyleMayes/vulkanalia) |
| **erupt** (Vulkan binding) | **Maintenance mode.** Last release 0.23.0 in Nov 2022. README: "It is not recommended to use erupt for new projects, use ash instead." | [crates.io](https://crates.io/api/v1/crates/erupt); [README](https://gitlab.com/Friz64/erupt/-/raw/main/README.md) |
| **`metal`** crate (gfx-rs/metal-rs) | **Deprecated.** README: "Use of this crate is deprecated… For new development, please use objc2 and objc2-metal instead." Last release 0.33.0, Dec 2025. | [metal-rs README](https://github.com/gfx-rs/metal-rs); [crates.io](https://crates.io/api/v1/crates/metal) |
| **`objc2-metal`** (Metal bindings, part of objc2) | **Alive.** 0.3.2 (Oct 2025); objc2 repo pushed 21 Nov 2026. wgpu's Metal backend uses it. | [crates.io](https://crates.io/api/v1/crates/objc2-metal); [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml) |
| **`windows`** crate (windows-rs, Microsoft) for Direct3D 12 | **Alive and very active** (repo pushed 9 Dec 2026). wgpu's D3D12 backend uses `windows = "0.62"`. Windows-only, so it rules out Linux and macOS. | [GitHub API](https://api.github.com/repos/microsoft/windows-rs); [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml) |
| **`sdl3`** crate (Rust bindings to SDL3, which includes SDL_GPU) | **Alive but immature.** 0.23.0 on 28 Nov 2026, with six releases since September 2026. docs.rs shows a `sdl3::gpu` module with Device, pipelines, buffers, textures, render/copy/compute passes. The README calls the bindings mid-migration from SDL2, warns of bugs and missing features, and marks SDL_shadercross unsupported. I could not confirm indirect-draw coverage. | [crates.io](https://crates.io/api/v1/crates/sdl3); [docs.rs sdl3::gpu](https://docs.rs/sdl3/latest/sdl3/gpu/index.html); [sdl3-rs README](https://github.com/vhspace/sdl3-rs) |
| **wgpu-hal** (wgpu's unsafe lower layer) | Alive and released with wgpu. See section 10. | [wgpu-hal README](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/wgpu-hal/README.md) |
| Higher-level renderers on these | Bevy's renderer is on wgpu; Veloren is on wgpu (section 7). One commenter (Animats, Aug 2025) says the few standalone Rust Vulkan renderers outside game engines are "mostly abandoned or unfinished". | [HN comment](https://news.ycombinator.com/item?id=44822720) (anecdote) |

**Inference**: the only real alternatives to ash for Vulkan are vulkano and vulkanalia. For Direct3D 12 or Metal directly, the crates exist (`windows`, `objc2-metal`), but each covers one platform and has almost no Rust learning material. Rust SDL_GPU is promising but not yet a safe bet for a beginner.

## 4. Learning resources for Vulkan in Rust

**Verified**

| Resource | API / crate | Style | Currency |
|---|---|---|---|
| **vulkanalia tutorial** (Kyle Mayes) | vulkanalia | Port of vulkan-tutorial.com: 38 chapters from setup through textures, depth, model loading, mipmaps, multisampling, push constants, command-buffer recycling and secondary command buffers. Uses **render passes** and does not mention dynamic rendering. Assumes "experience with Rust" and some 3D graphics knowledge; requires Rust 1.88. | Repo pushed 4 Dec 2026; tracks crate releases. — [tutorial](https://kylemayes.github.io/vulkanalia/); [README](https://github.com/KyleMayes/vulkanalia) |
| **adrien-ben/vulkan-tutorial-rs** | ash | Code-only port of vulkan-tutorial.com through multisampling, one commit per chapter. Not prose. | Last pushed 22 Sep 2025. — [repo](https://github.com/adrien-ben/vulkan-tutorial-rs); [GitHub API](https://api.github.com/repos/adrien-ben/vulkan-tutorial-rs) |
| **unknownue/vulkan-tutorial-rust** | ash | Code port of the same tutorial. | Last pushed Jun 2023. — [GitHub API](https://api.github.com/repos/unknownue/vulkan-tutorial-rust) |
| **bwasty/vulkan-tutorial-rs** | vulkano 0.11 | Partial port (triangle, vertex buffers). | Last pushed Sep 2023; on an ancient vulkano. — [repo](https://github.com/bwasty/vulkan-tutorial-rs) (search summary); [GitHub API](https://api.github.com/repos/bwasty/vulkan-tutorial-rs) |
| **taidaesal vulkano tutorial** | vulkano | Lesson series. | Last pushed Aug 2023. — [GitHub API](https://api.github.com/repos/taidaesal/vulkano_tutorial) |
| **Ashen Aetna** | ash | Prose tutorial by a hobbyist. | Last pushed Jun 2022. — [preface](https://hoj-senna.github.io/ashen-aetna/text/000_Preface.html); [GitHub API](https://api.github.com/repos/hoj-senna/ashen-aetna) |
| **vulkano.rs guide** | vulkano | Basics up to the swapchain. | See section 2. — [vulkano.rs](https://vulkano.rs/) |
| **ash-examples** | ash | Two examples: triangle and texture. | On master. — [ash README](https://github.com/ash-rs/ash) |
| **Learn Wgpu** (for comparison) | wgpu 31 | Full prose tutorial: surface, pipeline, buffers, textures, camera, instancing, depth, models, lighting, compute and more. | Last commit 5 Dec 2026; code pins `wgpu = "31.0"` and winit 0.30. — [GitHub API](https://api.github.com/repos/sotrh/learn-wgpu); [tutorial3 Cargo.toml](https://raw.githubusercontent.com/sotrh/learn-wgpu/master/code/beginner/tutorial3-pipeline/Cargo.toml) |

- **No Rust port of vkguide found.** A search found ash ports of vulkan-tutorial.com and of Brendan Galea's tutorial, but no vkguide port. Sources (search summaries): [adrien-ben](https://github.com/adrien-ben/vulkan-tutorial-rs), [Galea ash port](https://rustrepo.com/repo/TomSimpsonNZ-Rust-Light-Vulkan-Engine-rust-miscellaneous)
- **The modern C++ material** is Sascha Willems' "How to Vulkan in 2026" (dynamic rendering, buffer device address, descriptor indexing) and the official Khronos tutorial, which targets Vulkan 1.4 with Slang. Both are C++. Sources, from the previous research pass: [saschawillems.de](https://saschawillems.de/blog/2026/01/03/new-how-to-vulkan-in-2026-tutorial/); [Khronos tutorial](https://docs.vulkan.org/tutorial/latest/00_Introduction.html)

**How painful is translating C++ tutorials?**

- **Anecdote**: one translator of a C++ Vulkan tutorial into ash reports that "a lot of the functions that were void in the tutorial now return things", and that some restructuring was needed because Rust refuses code that might be unsafe. Source: [Galea tutorial ash port](https://rustrepo.com/repo/TomSimpsonNZ-Rust-Light-Vulkan-Engine-rust-miscellaneous) (search summary)
- **Verified**: ash itself has open issues about `p_next` chains and struct lifetimes. One is titled "Struct lifetimes make ash 'unusable' in FFI crates". (`p_next` is the linked list Vulkan uses to attach optional extension structs to a call.) Source: [ash milestone](https://github.com/ash-rs/ash/milestone/2)
- I found no first-hand write-up from a Rust *beginner* on translating vkguide or vulkan-tutorial into ash.

**Inference**: translation itself is mostly mechanical, because ash keeps Vulkan's names and struct shapes. A Rust beginner would struggle more with the code around the calls: deciding who owns which Vulkan handles, destroying them in the right order (Rust's `Drop` does not do this for raw handles), storing objects that must outlive each other in one struct, and reading compiler errors and validation-layer errors at the same time. A learner would also have to translate the modern C++ material (dynamic rendering, Slang) to ash themselves, or follow the older render-pass style in the vulkanalia tutorial.

## 5. Effort comparison

**Measured (by me), counting non-blank, non-comment lines of Rust; shaders excluded.**

| Milestone | ash | vulkano | wgpu |
|---|---|---|---|
| Window + triangle | `triangle.rs` 426 + shared `lib.rs` setup 556 = **~980** — [triangle.rs](https://github.com/ash-rs/ash/blob/master/ash-examples/src/bin/triangle.rs), [lib.rs](https://github.com/ash-rs/ash/blob/master/ash-examples/src/lib.rs) | `examples/triangle` **458** (heavily commented: 935 total lines); `triangle-util` with helper crate **296** — [triangle](https://github.com/vulkano-rs/vulkano/tree/master/examples/triangle), [triangle-util](https://github.com/vulkano-rs/vulkano/tree/master/examples/triangle-util) | wgpu `hello_triangle` **302**; Learn Wgpu tutorial 3 (pipeline) **347**, both including web/wasm support — [hello_triangle](https://github.com/gfx-rs/wgpu/tree/trunk/examples/features/src/hello_triangle), [tutorial3](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial3-pipeline) |
| Textured (and depth-tested) geometry | `texture.rs` 772 + `lib.rs` 556 = **~1,330**. Draws a textured quad; `lib.rs` already sets up a depth image | `examples/image` **552** (textured quad, no depth) — [image](https://github.com/vulkano-rs/vulkano/tree/master/examples/image) | Learn Wgpu tutorial 8 (textures, camera, instancing, depth) `lib.rs` **746** + `texture.rs` **160** = **~900** — [tutorial8](https://github.com/sotrh/learn-wgpu/tree/master/code/beginner/tutorial8-depth) |

Caveats: the examples differ in scope, and Learn Wgpu carries about 20 lines of browser-specific code per file. A secondary source reports that the C++ vulkan-tutorial triangle is about 950 lines and its vulkano port about 600. Source: [bwasty/vulkan-tutorial-rs](https://github.com/bwasty/vulkan-tutorial-rs) (search summary)

**Estimates (mine, not measured)**, for this person: a professional developer, new to Rust, new to graphics, a few evenings a week.

- **wgpu**: first triangle in 1 to 2 weeks, most of it spent learning Rust and the tutorial's structure. A textured, depth-tested chunk of cubes with a fly camera in about 4 to 8 weeks, following Learn Wgpu and then writing chunk meshing.
- **vulkano**: triangle in 2 to 4 weeks. The guide runs out before depth and textures, and version drift between the guide, the examples and the crate adds friction. Chunk of cubes in about 2 to 3 months.
- **ash**: triangle in 3 to 6 weeks, using the vulkanalia tutorial or a C++ tutorial and translating. Chunk of cubes in about 3 to 4 months, including writing your own buffer and image upload helpers and adding an allocator.

These are estimates only. The previous research pass also found no citable measurements of time to first chunk.

**Inference**: line counts are 2 to 3 times higher for ash at the triangle stage, but the gap narrows later. Once the per-frame setup (instance, device, swapchain, sync objects) is written, adding meshes and textures costs a similar amount in each API. Most of the extra Vulkan effort is a fixed setup cost plus ongoing debugging.

## 6. What wgpu hides compared with raw Vulkan

| Hidden in wgpu | What it is | Concept or bookkeeping? (opinion) |
|---|---|---|
| **Memory allocation** | Vulkan gives you a few large memory heaps. You must sub-allocate buffers and images from them yourself or with an allocator such as VMA or gpu-allocator. wgpu does this internally with gpu-allocator. — [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml) | **Concept worth learning**: the split between GPU-only and CPU-visible memory, and why many small allocations are bad. The allocator code itself is bookkeeping, and almost everyone uses VMA. |
| **Synchronisation** | Barriers, semaphores and fences that tell the GPU when one piece of work must wait for another. wgpu tracks every resource and inserts these for you; this tracking cannot be switched off (see section 10). — [wgpu discussion #2080](https://github.com/gfx-rs/wgpu/issues/2080) | **Core concept.** This is the biggest thing raw Vulkan teaches, and the biggest source of bugs. |
| **Image layout transitions** | Vulkan images must be moved between "layouts" (render target, shader-readable, transfer destination). wgpu does it automatically. | Mostly bookkeeping, but it explains how GPUs compress and cache images. |
| **Swapchain management** | The queue of images shown on screen; recreating it when the window resizes, frames in flight. wgpu wraps it as `Surface`. | Half and half. Frames in flight is a real concept; recreation code is boilerplate. |
| **Descriptor management** | Descriptor pools, sets and layouts: how shaders find buffers and textures. wgpu exposes bind groups and manages pools. | **Concept** (binding model); pool management is bookkeeping. |
| **Render pass / framebuffer setup** | Old-style Vulkan render pass objects. Modern Vulkan 1.3 dynamic rendering removes most of this, and wgpu's render passes resemble it. | Mostly bookkeeping now. |
| **Pipeline caching** | Saving compiled pipelines to disk. wgpu has `PIPELINE_CACHE`, Vulkan only. — [wgpu Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html) | Optimisation, not a concept. |
| **Physical device / queue selection** | wgpu's adapter and device request hide queue families. | Bookkeeping, until you want async compute (see below). |

**What wgpu 31.0.1 can and cannot do, for a voxel renderer.** Verified on the `Features` page unless noted. Source: [docs.rs wgpu::Features (31.0.1)](https://docs.rs/wgpu/latest/wgpu/struct.Features.html)

| Technique | wgpu status |
|---|---|
| Multi-draw indirect (many draws from one GPU buffer, CPU-known count) | **Available** wherever the device has `DownlevelFlags::INDIRECT_EXECUTION`; no feature flag. — [RenderPass docs](https://docs.rs/wgpu/latest/wgpu/struct.RenderPass.html). On Metal it was a CPU loop until a PR merged on 5 Nov 2026 that switches to GPU-side Metal indirect command buffers for 512 or more draws. — [wgpu PR #9640](https://github.com/gfx-rs/wgpu/pull/9640) |
| Multi-draw indirect **count** (the GPU decides how many draws) | **Native only**: `MULTI_DRAW_INDIRECT_COUNT`, DX12 and Vulkan 1.2+. Not listed for Metal. |
| `draw_id` shader built-in (which draw of a multi-draw is running) | Merged 11 Feb 2026 for Vulkan, DX12 deferred. — [PR #8883](https://github.com/gfx-rs/wgpu/pull/8883); tracking [issue #6823](https://github.com/gfx-rs/wgpu/issues/6823) is still open. |
| Push constants | Renamed **`IMMEDIATES`**. Now listed for DX12, Vulkan, Metal, OpenGL (emulated) and WebGPU (proposal), **web and native**. This corrects the earlier note that push constants are native-only. |
| Texture arrays (`texture_2d_array`) | Core WebGPU, available everywhere. |
| "Bindless" (arrays of separate textures, indexed per object) | **Native only**: `TEXTURE_BINDING_ARRAY`, `SAMPLED_TEXTURE_AND_STORAGE_BUFFER_ARRAY_NON_UNIFORM_INDEXING` (DX12, Metal, Vulkan), `PARTIALLY_BOUND_BINDING_ARRAY` (Vulkan, DX12), `BUFFER_BINDING_ARRAY` (Vulkan only). No equivalent of Vulkan's new descriptor heaps was found. |
| Mesh shaders | **Experimental**, behind an unsafe opt-in: `EXPERIMENTAL_MESH_SHADER` on Vulkan, DX12 and Metal. naga can only compile them for Vulkan; other backends need passthrough shaders. — [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html); [mesh shading docs](https://wgpu.rs/doc/wgpu/documentation/extensions/mesh_shading/index.html) (search summary) |
| Ray tracing | **Experimental**: `EXPERIMENTAL_RAY_QUERY` (Vulkan only); ray-tracing pipelines behind further experimental flags. |
| Sparse resources (partially resident buffers and images) | **Not found** in the feature list. Treat as unavailable. |
| Multiple queues / async compute | Not exposed in the safe API (v31 added a `default_queue` field to `DeviceDescriptor`, but I found no multi-queue API). One developer (jms55, a Bevy contributor) lists bindless, multi-queue and mesh shaders/ray tracing as missing as of June 2024. — [v31 release notes](https://github.com/gfx-rs/wgpu/releases); [HN, June 2024](https://news.ycombinator.com/item?id=40609889) |
| 64-bit atomics, subgroups, timestamp queries | Available as features with per-backend notes. |

**Inference**: everything a Minecraft-style renderer needs through the GPU-driven stage is available in wgpu on Windows and Linux: multi-draw indirect, compute culling, a GPU draw count, and texture arrays. Mesh shaders and ray tracing are experimental. Sparse resources and multi-queue are absent, and neither is needed for a blocky voxel game.

## 7. Evidence from Rust voxel and game projects

**Verified or search-summary facts**

- **Veloren** (largest Rust voxel game) moved from gfx to wgpu around June 2021. Its devblog says this improved performance, "especially for Windows users with decent graphics cards", and gave GPU timing tools on Vulkan and DX12. Source: [This Week in Veloren 125](https://veloren.net/devblog-125/). Its `voxygen` crate today pins `wgpu = "27"` (with `spirv` and `glsl` features), four major versions behind the current 31. Source: [Veloren voxygen/Cargo.toml](https://gitlab.com/veloren/veloren/-/raw/master/voxygen/Cargo.toml)
- **Veloren pain points** (from devblogs): sprites caused "a large number of draw calls and significant CPU overhead" at long sprite view distances, and were fixed by merging sprite models into one buffer. Another analysis found that about a third of rendered chunks were off-screen. These are engine-design problems, not wgpu limits. Sources: [devblog 125](https://veloren.net/devblog-125/); [search summaries of devblogs 75, 100](https://veloren.net/devblog-75)
- **paavohuhtala/voxel-engine** (wgpu, pushed 7 Dec 2026): greedy meshing into 6-byte faces, instanced quads expanded in the vertex shader, compute-shader frustum culling and draw generation, and "one CPU-side draw call per frame" via multi-draw indirect, with custom GPU heap and pool allocators. Source: [README](https://github.com/paavohuhtala/voxel-engine)
- **Minerust** (wgpu): claims GPU indirect rendering, compute culling and "200+ FPS on mid-range hardware". This is the project's own claim, with no methodology. Source: [repo](https://github.com/B4rtekk1/Minerust) (search summary)
- **Vulkan-direct voxel projects** are small hobby repos: Minceraft (vulkano), voxel-adventure (ash, early stage), oreqizer/minecraft and nickonos/Minecraft_Clone (Vulkan). Sources: search summaries of [Minceraft](https://github.com/pingpong74/Minceraft), [voxel-adventure](https://github.com/Makoli-Den/voxel-adventure)
- **Developer statements about leaving wgpu** (anecdote/opinion):
  - simonask (HN, Aug 2025): writing a Vulkan renderer in Rust and "decided against wgpu" because its "synchronization story is too blunt"; uses a render graph to place barriers. Source: [HN](https://news.ycombinator.com/item?id=44822720)
  - jms55 (Bevy contributor, HN, June 2024): "wgpu does not have enough funding"; bindless, multi-queue and mesh shaders/ray tracing missing; "CPU-overhead is fairly high". (Mesh shaders and ray tracing have since arrived as experimental features, section 6.) Source: [HN](https://news.ycombinator.com/item?id=40609889)
  - The kooch engine has an open *proposal* to replace wgpu with an ash-based layer, citing wgpu's limits for a "next-gen" engine. It is a proposal, not a completed switch. Source: [kooch issue #163](https://github.com/lobinuxsoft/kooch/issues/163) (search summary)
  - Eliah-Lakhin (Rust forum, Jan 2025): with ash, "profiling and fine-tuning could be much easier" if Vulkan is your main target. Source: [Rust forum](https://users.rust-lang.org/t/game-dev-in-rust-a-year-later/123522?page=3)
- **The opposite decision, with measurements**: Orbis (a map renderer on wgpu) studied writing native Metal/Vulkan/D3D12 backends in November 2026 and decided against it (details in section 10). Source: [orbis issue #158](https://github.com/sargunv/orbis/issues/158)

**Inference**: I found no Rust voxel game that switched from wgpu to raw Vulkan and wrote up why. The people who leave wgpu are building general-purpose or cutting-edge renderers (Bevy contributors, render-graph authors) and want bindless, multi-queue or finer synchronisation. The serious Rust voxel projects found (Veloren, paavohuhtala's engine, Minerust) are on wgpu.

## 8. Platform notes

**macOS**

- **wgpu**: native Metal backend through `objc2-metal`. No Vulkan layer is needed. Source: [wgpu Cargo.toml](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/Cargo.toml). Caveat: `MULTI_DRAW_INDIRECT_COUNT` is not listed for Metal, and naga cannot compile mesh shaders for Metal. Source: [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html)
- **ash / vulkano / vulkanalia**: need a Vulkan implementation layered on Metal.
  - KosmicKrisp (LunarG, Mesa-based) is Khronos-conformant Vulkan 1.4 on Apple Silicon, requires macOS 26 / Metal 4, and is now Khronos's recommended path.
  - MoltenVK is deprecated in that role but still works and covers Intel Macs and older macOS.
  - Sources: [Khronos blog](https://khronos.org/blog/from-portability-to-conformance-a-new-chapter-for-layered-vulkan-on-apple); [Phoronix: KosmicKrisp go-to](https://phoronix.com/news/Vulkan-Macs-Go-KosmicKrisp) (search summaries; see also the previous research pass)
- **The portability flag**: with MoltenVK, a Vulkan app must enable `VK_KHR_portability_enumeration` and set the matching instance flag, or the loader hides the device. A LunarG presentation says the loader will see only KosmicKrisp if you leave these out. Source: [LunarG presentation (Feb 2026)](https://www.lunarg.com/wp-content/uploads/2026/02/Richard-Wright-LunarG.pdf) (search summary)
- **ash on macOS**: ash's README tells macOS users to install the LunarG SDK and set `VK_ICD_FILENAMES`, `DYLD_FALLBACK_LIBRARY_PATH` and related variables to point at MoltenVK. Source: [ash README](https://raw.githubusercontent.com/ash-rs/ash/master/README.md). The adrien-ben ash tutorial compiles on macOS but is untested there. Source: [repo](https://github.com/adrien-ben/vulkan-tutorial-rs)

**Windows and Linux**

- wgpu on Windows has both Vulkan and DX12 backends. v31 added an opt-in mode where the Vulkan backend presents through a DXGI (Direct3D) swapchain. Source: [v31 release notes](https://github.com/gfx-rs/wgpu/releases). I could not confirm which backend wgpu prefers by default on Windows.
- Raw Vulkan on Windows depends on each GPU vendor's Vulkan driver. Mojang reverted Minecraft Java's default from Vulkan to OpenGL during 26.2 snapshots over stability on some systems. Source: [previous research pass](../Custom%20voxel%20engine%20feasibility/graphics_apis_and_libraries.md), citing [minecraft.net 26.2 Snapshot 8](https://www.minecraft.net/en-us/article/minecraft-26-2-snapshot-8)
- Orbis reports shader miscompiles on Qualcomm Adreno (Windows-on-ARM) that were fixed in naga and Tint, and argues a direct backend would face the same compiler risk. Source: [orbis #158](https://github.com/sargunv/orbis/issues/158)
- **Headless dedicated servers** (inference): no option forces a GPU on the server, as long as rendering lives in a client-only crate. ash loads Vulkan at runtime by default (`loaded` feature), so even a shared binary does not need a Vulkan library unless it creates an instance. Source: [ash README](https://raw.githubusercontent.com/ash-rs/ash/master/README.md)

## 9. Migration between wgpu and raw Vulkan

**Verified**: wgpu's Vulkan backend is implemented on ash, with `vk::Image`, `ash::Device` and so on underneath. Source: [wgpu-hal Vulkan module (search summary)](https://docs.rs/crate/wgpu-hal/29.0.2/source/src/vulkan/mod.rs)

**What carries over (inference, consistent with the opinions cited)**

- **Concepts that carry over almost one-to-one**:
  - buffers and textures
  - render pipelines with fixed vertex layouts, blend, depth and cull state
  - bind groups ≈ descriptor sets
  - command encoders ≈ command buffers
  - render passes ≈ dynamic rendering
  - compute passes and indirect draws
  - Forum posters describe WebGPU as "near a 1:1 in concepts" with Vulkan. Source: [search summary of Rust forum and HN](https://news.ycombinator.com/item?id=30601541) (opinion)
- **Code that carries over**: everything that is not rendering, such as chunk storage, meshing, noise terrain, camera maths, the vertex formats you design and the culling logic. For a voxel engine this is most of the code. Shaders carry over in logic. WGSL would need rewriting in GLSL, HLSL or Slang, or can be compiled to SPIR-V with naga.
- **What does not carry over**: the wgpu-specific renderer layer (device setup, resource creation, per-frame encoding). In a raw Vulkan port you would rewrite that layer and add allocation, synchronisation and swapchain code.
- **Reverse direction (Vulkan to wgpu)**: easy conceptually, but you lose features (section 6).

**Is "wgpu first, Vulkan later" recommended?**

- Practitioners commonly advise learning rendering on a simpler API first. vkguide's author, AMD's GPUOpen guide and others say so (see the previous pass's section 2, which centred on OpenGL). Applied to Rust, the same reasoning puts wgpu first. Source: [previous research pass](../Custom%20voxel%20engine%20feasibility/graphics_apis_and_libraries.md)
- Opinion from the HN wgpu-for-beginners thread: Vulkan needs "a significant amount of boilerplate just to establish a connection to the GPU", while WebGPU makes it "a line or two". The same commenter says a determined learner can start with Vulkan. Source: [HN](https://news.ycombinator.com/item?id=30601541) (search summary)
- I found no experienced developer arguing specifically *against* wgpu first, then Vulkan. The counter-arguments found are about wgpu as a long-term production layer (missing features, synchronisation too coarse), not as a learning step.

## 10. Escape hatches if wgpu's abstraction becomes a burden

**a) Reaching the backend objects (`as_hal` and `*_from_hal`)**

- **Verified**: wgpu-core defines `unsafe` `as_hal` accessors for Buffer, Texture, TextureView, Adapter, Device, the device fence, Surface, Queue, and ray-tracing acceleration structures (Blas, Tlas). Each one requires that you do not destroy the raw handle. Source: [wgpu-core as_hal.rs](https://wgpu.rs/doc/src/wgpu_core/as_hal.rs.html)
- **Verified**: `CommandEncoder::as_hal_mut` gives a raw backend command encoder through a callback, and **panics if the encoder has already been used with the wgpu encoding API**. You cannot interleave raw and wgpu commands on one encoder. Source: [as_hal.rs](https://wgpu.rs/doc/src/wgpu_core/as_hal.rs.html). A third-party PR reports that in wgpu 30, once `as_hal_mut` runs, later wgpu operations on that encoder panic. Source: [cherenkov PR #217](https://github.com/water-rs/cherenkov/pull/217) (search summary, unverified)
- **Verified**: `Device::create_texture_from_hal` and `create_buffer_from_hal` wrap externally created Vulkan, D3D12 or Metal resources as wgpu resources. The caller must declare the resource's current state and whether it is initialised; a wrong answer can expose uninitialised memory. `create_shader_module_passthrough` takes raw backend shader code with no validation. All are available only on the native (`wgpu_core`) path, not in browsers. Source: [wgpu::Device docs](https://docs.rs/wgpu/latest/wgpu/struct.Device.html)
- **Verified**: external Vulkan semaphores. A merged PR added a way to signal an external `vk::Semaphore` on `Queue::submit` (for Firefox). An open issue (#8996) asks for the matching wait. The wgpu-hal Vulkan `Queue` now lists `add_signal_semaphore` and `add_wait_semaphore`. Sources: [PR #6813](https://github.com/gfx-rs/wgpu/pull/6813); [issue #8996](https://github.com/gfx-rs/wgpu/issues/8996); [wgpu-hal vulkan::Queue](https://wgpu.rs/doc/wgpu_hal/vulkan/struct.Queue.html) (search summaries)
- **Stability**: `as_hal.rs` has no stability notes. Because these functions expose wgpu-hal types, they change whenever wgpu-hal changes, which can happen in any quarterly major release. Search results show the wgpu-hal Vulkan module's layout differing between versions. Sources: [as_hal.rs](https://wgpu.rs/doc/src/wgpu_core/as_hal.rs.html); [search summary](https://docs.rs/crate/wgpu-hal/29.0.2/source/src/vulkan/mod.rs). Inference: plan to re-check this code at every wgpu upgrade.

**b) Using wgpu-hal or wgpu-core directly**

- **Verified**: the wgpu-hal README says it "can be used for resource-demanding applications and engines", "has no overhead for validation or tracking", and that "incorrect use will often cause undefined behavior". It also admits its "safety requirements are not fully documented". Source: [wgpu-hal README](https://raw.githubusercontent.com/gfx-rs/wgpu/trunk/wgpu-hal/README.md)
- **Verified**: wgpu-core's resource tracking also generates the Vulkan barriers and D3D12 transitions, so it cannot be turned off. kvark (wgpu maintainer, 2021): "No, this is integral to wgpu-core". A later commenter suggests using wgpu-hal directly if you don't want that tracking. Source: [discussion #2080](https://github.com/gfx-rs/wgpu/issues/2080)
- **Not found**: any shipping game or engine built on wgpu-hal alone. lib.rs counts 8 crates depending on wgpu-hal directly, but that does not show which skip wgpu-core. Source: [lib.rs wgpu-hal](https://lib.rs/crates/wgpu-hal) (search summary)
- **Inference**: wgpu-hal gives you Vulkan-like responsibility (you insert barriers and manage lifetimes) through an interface that has less documentation, fewer users and more churn than ash. For a learner wanting to remove the abstraction, ash is the better-supported step.

**c) Measured overhead of wgpu compared with raw APIs**

- **Maintainer estimate (CPU side)**: kvark expects 5 to 10 percent overhead "in a real app", with a worst case of about twice the CPU usage, shown by comparing wgpu's bunnymark (through wgpu) with halmark (the same workload on wgpu-hal). Source: [discussion #2080](https://github.com/gfx-rs/wgpu/issues/2080)
- **State-change cost (CPU side)**: Bevy users reported that tight loops of bare draws are fast, but binding vertex and index buffers per draw "tanks" performance compared with wgpu-hal or raw Vulkan. No benchmark numbers were posted. The issue was closed as "not planned" on 21 November 2025 as "basically unactionable", with other issues covering the optimisations. Source: [wgpu issue #6357](https://github.com/gfx-rs/wgpu/issues/6357)
- **Real profiling (Nov 2026, Orbis map renderer on wgpu, Apple M-series)**:
  - About 20 percent of submit-time samples were in wgpu-core itself.
  - Most of the cost was one copy command per small buffer write, which would exist on any API. Merging writes cut copies from 790 to 150 per frame and submit p99 from 2.04 ms to 0.84 ms.
  - The author estimated that a native backend could save at most about 8 percent of frame CPU, and chose not to build one.
  - Turning off shader bounds checks changed GPU time by −1.1 to +1.2 percent, which the author judged to be noise.
  - Source: [orbis issue #158](https://github.com/sargunv/orbis/issues/158)
- **Compute dispatch cost**: a 2026 arXiv paper measured per-dispatch overhead of WebGPU implementations on Vulkan at 23.8 µs (Dawn) to 35.8 µs (wgpu). This is per compute dispatch, not per draw call. Source: [arXiv 2604.02344](https://arxiv.org/html/2604.02344v1) (search summary)
- **Can validation be reduced?** wgpu-core's tracking cannot be disabled (above). Shader runtime bounds checks can be removed with `create_shader_module_trusted` and `ShaderRuntimeChecks::unchecked()`. Orbis measured that as noise on the GPU. Backend validation layers are off unless you request them. Sources: [orbis #158](https://github.com/sargunv/orbis/issues/158); [#2080](https://github.com/gfx-rs/wgpu/issues/2080)
- **Where the overhead is**: almost entirely **CPU-side**, in recording and submitting commands. GPU-side differences come from wgpu's choices: barriers it places conservatively, lazy clearing of new resources, and shader bounds checks. The measurements found show these as small. For voxels, the CPU cost scales with draw calls and binding changes per frame. A renderer that issues one draw per chunk with its own buffers pays it thousands of times. A renderer that packs chunks into shared buffers and uses multi-draw indirect pays it a handful of times (see section 11).

**d) Mixing wgpu and raw Vulkan in one frame**

- **Verified pieces**:
  - the raw `ash::Device`, `vk::Queue` and command encoder are reachable through `as_hal`
  - external images and buffers can be wrapped with `*_from_hal`
  - external semaphores can be signalled, and waited on in wgpu-hal
  - Sources: listed in (a).
- **Documented in practice**: a wgpu discussion shows importing external Vulkan memory and wrapping it with `create_buffer_from_hal::<Vulkan>()` (for CUDA interop). Third-party crates `wgpu-dmabuf` and `wgpu-native-texture-interop` follow the same pattern. `wgpu-dmabuf` notes that the extensions it needs are not enabled by the stock `request_device`, so it builds the `VkDevice` itself and hands it to wgpu. Sources: [wgpu discussion #7988](https://github.com/gfx-rs/wgpu/discussions/7988); [wgpu_dmabuf docs](https://docs.rs/wgpu-dmabuf/latest/wgpu_dmabuf/) (search summaries)
- **Not found**: a write-up of a game using wgpu for most passes and a raw ash pass for one hot path in the same frame.
- **Inference**: it is possible on Vulkan. Run the raw pass on a separate command encoder, or use your own `vk::CommandBuffer` submitted on wgpu's queue, ordered by semaphores. You become responsible for barriers and image layouts at the boundary, because wgpu's tracker cannot see your raw commands. It is fragile, Vulkan-only (so it breaks the Metal path on macOS), and needs rechecking at each wgpu major release. Reserve it for a narrow, proven bottleneck.

## 11. Performance at scale: "massive worlds" and "20 players"

### 11a. Massive worlds and long view distances

**Which bottlenecks depend on the graphics API?**

| Bottleneck | Sensitive to API layer? | wgpu today | Evidence |
|---|---|---|---|
| **Draw-call CPU cost** (thousands of chunk draws) | **Yes**, the main place wgpu adds overhead (per-call validation and tracking) | Available, with overhead. Avoid it by batching with multi-draw indirect | [#2080](https://github.com/gfx-rs/wgpu/issues/2080), [#6357](https://github.com/gfx-rs/wgpu/issues/6357) |
| **Binding changes per chunk** | **Yes**, worse than plain draws in wgpu | Avoid by putting all chunk vertex data in a few big buffers | [#6357](https://github.com/gfx-rs/wgpu/issues/6357) |
| **Multi-draw indirect** | Removes most of the above | **Available**. Metal now generates the draws on the GPU at ≥512 draws (merged Nov 2026). `draw_id` merged for Vulkan in Feb 2026 | [RenderPass docs](https://docs.rs/wgpu/latest/wgpu/struct.RenderPass.html), [PR #9640](https://github.com/gfx-rs/wgpu/pull/9640), [PR #8883](https://github.com/gfx-rs/wgpu/pull/8883) |
| **GPU-driven culling with compute + GPU draw count** | Slightly: needs the count variant | Compute is core. `MULTI_DRAW_INDIRECT_COUNT` is **native only** (DX12, Vulkan), not listed for Metal. A compute shader can also write a fixed-size indirect buffer with zero-count entries, which works everywhere (inference) | [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html); working example: [paavohuhtala/voxel-engine](https://github.com/paavohuhtala/voxel-engine) |
| **Buffer upload paths (meshes streaming in)** | **Somewhat**. Raw Vulkan lets you write straight into mapped GPU-visible memory and pick memory types; wgpu uses staging copies | `Queue::write_buffer` and `util::StagingBelt` (a ring of reusable staging buffers for many small writes) | [StagingBelt source](https://docs.rs/crate/wgpu/29.0.0/source/src/util/belt.rs) (search summary). A Firefox bug says `writeBuffer` created and destroyed a staging buffer per call — [Mozilla bug 1968102](https://bugzilla.mozilla.org/show_bug.cgi?id=1968102) (search summary; fix status unknown). Orbis cut per-write copy cost by merging writes — [orbis #158](https://github.com/sargunv/orbis/issues/158) |
| **Memory allocation strategy** (many meshes created and freed) | **Mainly engine design.** Creating thousands of small buffers is slow in any API | wgpu allocates each buffer through gpu-allocator. The standard fix is your own sub-allocator inside a few large buffers, which works the same in wgpu | [paavohuhtala/voxel-engine](https://github.com/paavohuhtala/voxel-engine) (`GpuHeap`/`GpuPool`) |
| **Large vertex data in GPU memory** | **No.** Set by vertex format and meshing | Same as Vulkan | 6-byte faces in [paavohuhtala](https://github.com/paavohuhtala/voxel-engine); 4-byte packed vertices in the previous pass |
| **Texture arrays** | No | Core | [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html) |
| **Bindless textures** | Slightly | Native only (binding arrays) | [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html) |
| **Mesh shaders** | Yes, if you want them | Experimental, unsafe opt-in | [Features](https://docs.rs/wgpu/latest/wgpu/struct.Features.html) |
| **Level of detail for distant terrain** | **No.** A CPU or compute meshing problem; LOD meshes are ordinary meshes | Same as Vulkan | Distant Horizons example in the previous pass |
| **Chunk meshing and generation threads** | **No** | Same | — |
| **Async compute / transfer queues** (uploads in parallel with rendering) | **Yes**, raw Vulkan only | Not exposed | [HN jms55](https://news.ycombinator.com/item?id=40609889) |

**Measured comparisons**: none were found for a voxel renderer on wgpu versus raw Vulkan. The closest real data:

- kvark's 5 to 10 percent typical CPU overhead, with a worst case of about 2x. Source: [#2080](https://github.com/gfx-rs/wgpu/issues/2080)
- Orbis's 2026 profile, where the recoverable wgpu-core share was at most about 8 percent of frame CPU. Source: [#158](https://github.com/sargunv/orbis/issues/158)
- Veloren's 2021 report that moving *to* wgpu improved performance on Windows. Source: [devblog 125](https://veloren.net/devblog-125/)
- Veloren's devblogs show their scaling problems were draw-call count and off-screen chunks, both fixed in engine code. Source: [devblog 125](https://veloren.net/devblog-125/)

**Inference**:

- **Naive design** (one wgpu draw call and one buffer per chunk): at Minecraft-like distances, with roughly 10,000 to 30,000 visible chunk sections at render distance 32, wgpu's per-draw CPU cost becomes significant. Raw Vulkan would cut that per-draw cost but not remove it, and the same design is slow in any API.
- **Better design**: pack chunks into large shared buffers, draw with multi-draw indirect, and cull on the GPU with compute. That makes the CPU cost per frame almost independent of chunk count. Then wgpu's overhead applies to a few dozen calls per frame and stops mattering. The limits move to GPU memory, vertex throughput (fixed by greedy meshing and LOD) and meshing speed, which no API choice changes.
- **Where wgpu itself would limit a voxel game**: wanting async-compute or transfer queues for streaming, true bindless or descriptor heaps, sparse memory for huge virtual buffers, or mesh shaders without experimental flags. These matter for very large, long-distance renderers in the style of Distant Horizons or Nvidium at the far end of the hobby range, years into the project. Even then, the measured CPU gap is around 10 percent, not a multiple.

### 11b. 20 players

**Inference, backed by the sources below.** Player count is mainly a **server simulation and networking** concern, not a rendering-API concern:

- Each player keeps a ring of chunks loaded and simulated on the server and streamed to them. Minecraft hosting guides describe view distance (chunks sent to each player) and simulation distance (chunks ticked around each player) as the main CPU and RAM costs, and note that the vanilla server's main loop is single-threaded. Sources: [space-node guide](https://space-node.net/blog/minecraft-view-distance-simulation-distance-guide-2026); [xgamingserver docs](https://xgamingserver.com/docs/minecraft/optimize-server) (search summaries, vendor guides, no benchmarks)
- On a *client*, 20 other players add about 20 animated character models: a few draw calls each, or one instanced draw, with a few thousand triangles and some bone matrices. That is small next to thousands of chunks, and the same in wgpu and Vulkan.
- Their block edits cause chunk re-meshing and re-uploads. That is the same meshing and upload path as section 11a. The cost depends on how fast the engine re-meshes and uploads a 16³ or 32³ section, and is CPU-side.
- If 20 players spread out, the **server** holds 20 separate loaded areas. The **client** still renders only its own view.

### 11c. Performance conclusions

- **Measured evidence**: wgpu's overhead over raw backends is CPU-side, around 5 to 10 percent in typical apps and up to about 2x in draw-and-bind-heavy microbenchmarks. One 2026 production profile found at most about 8 percent recoverable. No voxel-specific comparison exists.
- **Inference**: for a Minecraft-style game, the engine's own design sets the performance ceiling: meshing quality, culling, chunk storage, upload batching, threading, and server tick design for multiplayer. wgpu would become the limiting factor only after the renderer is already GPU-driven, and the remaining wins need async queues, sparse or bindless resources, or stable mesh shaders. A solo learner is unlikely to reach that point before the second or third rewrite of their renderer. If they do, section 10's escape hatches or a port of the renderer layer to ash are both open.

## Comparison table

| | **ash** | **vulkano** | **wgpu** |
|---|---|---|---|
| **Maturity / maintenance** | Released 0.38.0 (Apr 2024, Vulkan 1.3.281); active master on Vulkan 1.4.352, commits to 8 Dec 2026; 0.39 milestone open. Used inside wgpu. | Released 0.35.2 (Aug 2025); active master with large breaking changes; mostly one core committer. | v31.0.1 (5 Dec 2026); breaking major release about every 3 months; large contributor base; used by Firefox, Bevy, Veloren. |
| **Safety** | Everything `unsafe`; validation only through Vulkan layers. | Mostly safe, with runtime checks; draws and shader loading `unsafe`. | Safe API with full validation; `unsafe` only for escape hatches and experimental features. |
| **Learning resources** | No maintained prose tutorial for ash. vulkanalia's maintained port of vulkan-tutorial (render-pass style) is close. Ash code ports from 2021 to 2025. Otherwise translate C++ material. | Official guide stops before depth and textures; third-party tutorials 2023 and older. | Learn Wgpu, complete and updated 5 Dec 2026 for v31; official examples. |
| **Code to first triangle** (measured) | ~980 lines | ~460 (~300 with utils) | ~300 |
| **Effort to first textured chunk** (estimate) | ~3–4 months part-time | ~2–3 months | ~1–2 months |
| **What it hides** | Nothing except function loading and struct builders. | Memory allocation, synchronisation, layout transitions, descriptor pools. | All of vulkano's list plus the swapchain details, queue selection and backend differences. |
| **macOS story** | Through KosmicKrisp (macOS 26+, Apple Silicon) or MoltenVK; needs the portability extension and SDK setup. | Same as ash (built on ash). | Native Metal backend; some native-only features missing on Metal. |
| **Main risk** | Effort and debugging load for a Rust and graphics beginner; slow crate releases. | Single-maintainer dependence, release gap, API churn, thin docs. | Quarterly breaking upgrades; abstraction ceiling for advanced features (multi-queue, sparse, full bindless). |

Sources for every cell are in sections 1 to 8.

## Recommendation for this person (opinion)

**Start with wgpu (v31) and Learn Wgpu for the first milestone. Plan raw Vulkan through ash as a deliberate, separate learning project after it.** Rewriting the renderer layer onto ash, or building a small standalone ash renderer, are both valid ways to do that.

**Main reason**: this person is learning three things at once: Rust, 3D graphics concepts and an explicit GPU API. wgpu is the only option with a current, complete, Rust-native tutorial. Its concepts map almost directly to Vulkan's, so the learning carries forward. The Vulkan-only topics it hides (synchronisation, memory allocation) are best learned after the person can already put a textured, depth-tested chunk on screen and knows what a correct frame looks like. Starting on ash means writing roughly three times the setup code inside a big `unsafe` block, while reading C++ tutorials and Rust compiler errors at the same time. For a voxel game the performance argument for raw Vulkan is weak (section 11), and wgpu's native Metal backend handles the macOS nice-to-have.

**Secondary reasons**:

- wgpu's escape hatches (`as_hal`, `*_from_hal`, wgpu-hal) and its ash foundation mean a later move to Vulkan is a rewrite of one layer, not of the engine.
- vulkano is not recommended. It hides the same things wgpu does, without wgpu's documentation, stability or user base.

**What would tip it the other way**:

- If the person's real goal is to *understand Vulkan specifically*, including synchronisation, memory and how drivers work, rather than "how rendering works", go to Vulkan directly. In that case use the vulkanalia tutorial, or ash with Sascha Willems' or the Khronos 2026 C++ tutorials, Vulkan 1.3 dynamic rendering and VMA, and accept a slower first milestone.
- If they become comfortable with Rust first (for example, after a few months of non-graphics Rust), the beginner penalty of ash shrinks a lot.
- If quarterly wgpu breaking releases prove too disruptive, pinning a version (as Veloren does, on 27) is the usual answer, not switching API.

## Gaps and unverified claims

- **The Liège thesis** ("Minecraft Clone in Rust and Vulkan", 2025) could not be read; the server refused connections. Its findings on vulkano are unknown beyond the choice itself.
- **No measured time to first triangle or first chunk** exists for ash, vulkano or wgpu. All calendar estimates in section 5 are mine.
- **Line counts** are my own counts of example files of different scope. They indicate size, not equal-scope comparisons.
- **vulkano compile times and runtime overhead**: no current data found.
- **No first-hand Rust-beginner report** on translating vkguide or vulkan-tutorial C++ into ash was found.
- **No Rust voxel game** was found that switched between wgpu and ash/vulkano and documented why.
- **No wgpu-hal-only shipping project** was found.
- **No documented example** of mixing wgpu passes with a raw ash pass in the same frame. The feasibility statement in section 10d is inference.
- **Release membership**: whether the Metal multi-draw indirect PR #9640 (merged 5 Nov 2026) shipped in v31.0.0 is not confirmed. The `draw_id` built-in (merged Feb 2026) is not confirmed for any release or for DX12 and Metal.
- **wgpu default backend on Windows** (Vulkan or DX12) not confirmed.
- **Sparse resources and multi-queue in wgpu**: absence is inferred from the feature list and an older developer comment. A truncated part of the docs page might list more.
- **`sdl3::gpu`**: indirect-draw coverage and how much of it is safe were not verified.
- **Firefox `writeBuffer` staging churn** (Mozilla bug 1968102): fix status unknown, and whether it affects native wgpu `Queue::write_buffer` in v31 was not checked.
- **KosmicKrisp Vulkan 1.4 conformance date**: the conflict noted in the previous pass (September 2025 vs September 2026) is unresolved. The Phoronix article returned HTTP 403.
- **Per-dispatch overhead figures** from arXiv 2604.02344 are from a search summary only.
- **Minecraft server per-player costs** come from hosting-vendor guides without methodology.
- **Chunk-count arithmetic** in section 11a ("10,000 to 30,000 visible chunk sections at render distance 32") is my own rough calculation, not sourced.
- **`windows` crate**: its current version number was not reliably read.
- **`vulkano.rs` guide version**: the claim that it pins vulkano 0.34 comes from a search summary; the fetched page did not show a version.
