# Programming language options for a custom voxel game engine (client + dedicated server), state as of December 2026

Reader profile assumed throughout: solo developer, Windows-first, professional in Flutter/Dart, TypeScript and some Go, new to systems programming and game dev, multi-year horizon.

Verification convention: every bullet under "Cited Findings" comes from a source opened or returned by search in this session (December 2026). Search-result summaries were used for many items; where only a secondary or low-quality source was found, the bullet says so. Anything from background knowledge that was not re-verified is confined to "Inferences" or "Gaps" and labelled.

Version snapshot verified this session:

| Item | Latest found | Date | Confidence |
|---|---|---|---|
| Zig | 0.17.0 (still pre-1.0) | Oct 2026 | Medium (secondary sources agree; official notes not opened) |
| Zig 0.16.0 | released | 13/14 Apr 2026 | High (official release notes) |
| .NET | 11 (STS), C# 15 | 10 Nov 2026 | High (Microsoft blog) |
| .NET LTS | 10 | Nov 2025 | High |
| Java | JDK 27 released; JDK 28 in development | Sep 2026 | High (InfoQ, InfoWorld) |
| Go | 1.26 (Feb 2026) confirmed; 1.27 not confirmed | - | 1.26 high; 1.27 unverified |
| Rust | 1.96.0 confirmed (28 May 2026); a wgpu doc example references stable 1.97 | - | Current December stable NOT verified |
| Bevy | 0.20 | 8 Oct 2026 | High (bevy.org) |
| wgpu | 31.0.1 indexed on docs.rs; 30.0.0 dated 1 Jul 2026 | - | Medium |
| CMake | 4.3 (per May 2026 post); 4.4 docs exist | - | Medium |
| Conan | 2.34.0 | 28 Oct 2026 | Medium (changelog via search) |
| xmake | 3.0.9 | undated | Medium |
| Visual Studio | 2026 (v18, MSVC toolset v145) | - | High (Microsoft Learn) |
| LWJGL | 3.4.3 | undated | Medium |
| Luanti | 5.17.0 | 21 Aug 2026 | High |
| Odin | monthly dev-2026-xx releases, no 1.0 | - | High for cadence |
| Jai | closed beta 0.2.026 (Feb 2026) | - | Medium; public release unconfirmed |

---

## C++: actual state of build and dependency tooling in late 2026, and how much of the traditional pain remains

### Takeaway
The "one supported happy path" on Windows now exists and is short: Visual Studio 2026 + CMake presets + vcpkg manifest mode needs three small files and no manual include/lib paths. What has not gone away is the conceptual surface behind it (toolchain files, triplets, CRT linkage, Debug/Release mismatch linker errors), and C++20 modules are still not a beginner-safe default: `import std` remains experimental in CMake and IDE tooling for modules is still labelled experimental.

### Cited Findings

Minimal setup today (vcpkg + CMake + Visual Studio)
- Microsoft's official tutorial (page updated 5 Aug 2026) needs: Visual Studio with the C++ workload and CMake component, Git, a `git clone` of vcpkg plus `bootstrap-vcpkg.bat`, a `VCPKG_ROOT` environment variable, then `vcpkg new --application` and `vcpkg add port fmt`, which generate `vcpkg.json` and `vcpkg-configuration.json` — [Microsoft Learn: vcpkg with CMake in Visual Studio](https://learn.microsoft.com/vcpkg/get_started/get-started-vs)
- The complete build description in that tutorial is a 5-line `CMakeLists.txt` (`find_package(fmt CONFIG REQUIRED)`, `add_executable`, `target_link_libraries(HelloWorld PRIVATE fmt::fmt)`), a `CMakePresets.json` with one preset that sets `CMAKE_TOOLCHAIN_FILE` to `$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake` using the Ninja generator, and a `CMakeUserPresets.json` holding the local vcpkg path — [Microsoft Learn: vcpkg with CMake in Visual Studio](https://learn.microsoft.com/vcpkg/get_started/get-started-vs)
- No header search paths or `.lib` paths are written by hand in that flow; linking is done by naming an imported target (`fmt::fmt`) — [Microsoft Learn: vcpkg with CMake in Visual Studio](https://learn.microsoft.com/vcpkg/get_started/get-started-vs)
- vcpkg's curated registry is "over 2,000 open-source libraries", validated together by vcpkg CI — [Microsoft Learn: vcpkg with CMake in Visual Studio](https://learn.microsoft.com/vcpkg/get_started/get-started-vs)
- Microsoft recommends manifest mode (`vcpkg.json`) for most users, and recommends CMake Presets in both Visual Studio and VS Code; Visual Studio generates a default `CMakePresets.json` if none exists — [vcpkg manifest mode](https://learn.microsoft.com/vcpkg/consume/manifest-mode); [CMake presets in Visual Studio](https://learn.microsoft.com/cpp/build/cmake-presets-vs)
- Manifest mode defaults on when a `vcpkg.json` is in the source root; in MSBuild (non-CMake) projects a "Use Vcpkg Manifest" property must be set to Yes — [vcpkg CMake integration](https://learn.microsoft.com/vcpkg/users/buildsystems/cmake-integration)
- A Microsoft blog post titled "vcpkg is Now Included with Visual Studio" exists, but the official August 2026 tutorial still instructs a separate git clone and bootstrap — [C++ Team Blog](https://devblogs.microsoft.com/cppblog/vcpkg-is-now-included-with-visual-studio); [Microsoft Learn tutorial](https://learn.microsoft.com/vcpkg/get_started/get-started-vs)
- Classic mode was never removed when manifest mode arrived in 2021, so beginner guides differ depending on which mode they assume (2026 tutorial series, secondary source) — [iThome tutorial series](https://ithelp.ithome.com.tw/articles/10411603)

What still bites on Windows
- A 2026 CMake Discourse thread shows a user with a "Visual Studio 18 2026" generator preset plus the vcpkg toolchain still asking how to select Release builds, i.e. single-config vs multi-config generator confusion persists — [CMake Discourse](https://discourse.cmake.org/t/how-to-set-release-mode-directly-in-cmakelists-txt-cmakepresets-json-visual-studio-18-2026-vcpkg-case-example-with-library-google-benchmark/15635)
- LNK2038 ("mismatch detected") remains a documented error class: runtime library and iterator-debug-level settings must be consistent across the project and every library linked — [Microsoft Learn: LNK2038](https://learn.microsoft.com/en-us/cpp/error-messages/tool-errors/linker-tools-error-lnk2038)
- A real vcpkg user report: `LNK2038 mismatch detected for '_ITERATOR_DEBUG_LEVEL': value '2' doesn't match value '0'` when linking a static release VTK from vcpkg, with CMake policy CMP0091 suspected — [VTK Discourse](https://discourse.vtk.org/t/compile-error-when-ling-static-release-config-of-vrk-9-3-0-via-vcpkg/15863)
- CRT linkage is selected by the vcpkg triplet: `x64-windows-static-md` uses the DLL runtime, `x64-windows-static` uses the static runtime — [vcpkg Windows platform docs](https://learn.microsoft.com/vcpkg/users/platforms/windows)
- ABI across MSVC versions is the part that is genuinely solved: toolsets v140 (VS 2015) through v145 (VS 2026) are binary compatible and libraries need not be recompiled to match the IDE version — [Microsoft Learn: binary compatibility](https://learn.microsoft.com/cpp/porting/binary-compat-2015-2017)

C++20/23 modules
- CMake scans named modules with MSVC toolset 14.34+ (VS 17.4+), Clang 16+, GCC 14+ — [CMake cxxmodules manual](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html)
- `import std` in CMake requires Clang 18.1.2+, MSVC toolset 14.36+, or GCC 15+; only Ninja generators support it because Visual Studio generators cannot build BMIs for imported targets — [CMake cxxmodules manual](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html)
- As of CMake 4.3, `import std` is still gated behind `CMAKE_EXPERIMENTAL_CXX_IMPORT_STD` with a GUID that changes between CMake releases; header units are unsupported — [WrocPP, "C++ modules in 2026" (6 Jun 2026, updated Sep 2026)](https://wrocpp.github.io/posts/modules-2026/)
- Compiler status per the same post: GCC 16.1 works, Clang 18+ works, MSVC in VS 2026 works and is the default for new C++20 projects; MSVC has had `import std` since VS 2022 17.5 — [WrocPP](https://wrocpp.github.io/posts/modules-2026/)
- Editor support is the weak point: VS 2026 IntelliSense for modules is still labelled experimental; clangd module support is experimental and requires a rebuild after editing a module interface; CLion 2026.1 has partial support; VS Code cpptools flags `import std;` as an error with GCC 15+ — [WrocPP](https://wrocpp.github.io/posts/modules-2026/)
- Library adoption is thin: Boost 1.92 added modules to six libraries; {fmt} 12.2.0 added a `FMT_MODULE` CMake option; Abseil, Folly, ranges-v3 and Catch2 have no module support — [WrocPP](https://wrocpp.github.io/posts/modules-2026/)
- Build-time results are mixed: Alibaba measured `import std` ~40x faster than `#include <iostream>` for hello world; an Asio server saw ~45% build-time reduction; but a GCC 16.1 reflection benchmark had modules ~2.2x slower than plain includes, and the post recommends precompiled headers for now — [WrocPP](https://wrocpp.github.io/posts/modules-2026/)

Other build/package tools
- Conan 2 is actively released; newest found is 2.34.0 with a changelog dated 28 Oct 2026 — [Conan changelog](https://docs.conan.io/2/changelog.html)
- xmake is on the 3.0.x line (3.0.9 newest found); it is a Lua-scripted build system with a built-in package repository (xmake-repo) that can also consume vcpkg and Conan packages, and its C++ modules implementation was refactored during 3.0.x — [xmake blog](https://xmake.io/blog/); [DZone: Xmake and C/C++ package management](https://dzone.com/articles/xmake-and-cc-package-management)
- Dated package counts from xmake's author: vcpkg 1859, Conan 1218, xmake-repo 651 (old figures; vcpkg now states 2,000+) — [DZone](https://dzone.com/articles/xmake-and-cc-package-management)

Evidence from shipped C++ voxel engines
- Luanti (formerly Minetest), an open-source voxel engine with a Lua modding API, shipped 5.16 (24 May 2026) and 5.17.0 (21 Aug 2026) — [Luanti blog 5.17.0](https://blog.luanti.org/2026/08/21/5.17.0-released/); [Luanti changelog](https://docs.luanti.org/about/changelog/)
- Teardown runs on a fully custom engine and its creator is building a new voxel engine (language not stated in the source) — [80.lv](https://80.lv/articles/teardown-creator-is-working-on-a-new-voxel-engine)
- Hypixel Studios spent years rewriting Hytale's engine in C++ (announced in an official 2024 post as a switch "from a Java server and C# client to building both in C++"), and that rewrite was abandoned in 2025 in favour of the original C#/Java build — [Hytale official 2024 explainer](https://hytale.com/news/2024/6/summer-2024-technical-explainer-hytale-s-entity-component-system-oPwpCAMdI); [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale)

### Inferences
- For this user's stated roadblock (linker, build system, no package manager), the specific items "where do headers and .lib files go" and "how do I get a library" are largely handled by vcpkg manifest mode plus imported CMake targets. The items that remain are (a) understanding enough CMake to read errors, (b) Debug/Release and static/dynamic CRT consistency, and (c) the fragmentation of advice, because half the tutorials online predate presets and manifest mode.
- Modules should be treated as optional and deferred. A newcomer following LearnOpenGL or vkguide will be writing headers and `#include`, which is also what every library and tutorial assumes.
- The Hytale C++ rewrite failing is evidence about a large team's rewrite risk, not about C++ unsuitability for voxel engines; Luanti and (by background knowledge, not verified this session) Minecraft Bedrock are long-lived C++ voxel engines.
- xmake is the closest thing in C++ to a Cargo-like single tool, but it is a minority choice, so tutorials and library READMEs will almost always give CMake instructions that have to be translated.

### Gaps
- Not researched this session, no current sources: Meson, Premake, build2, CMake `FetchContent` and CPM.cmake current status. Background knowledge (unverified): FetchContent is widely used for small header-style game libraries (GLFW, glm, Dear ImGui) and avoids a package manager entirely; Premake remains common in hobby engine tutorials; Meson and build2 are niche in games.
- Could not confirm whether VS 2026 bundles a vcpkg that removes the manual clone step for CMake projects; the blog title says included, the tutorial still clones.
- No 2026 survey data found (JetBrains C++ ecosystem survey or ISO C++ survey) on build system / package manager shares.
- CLion and VS Code + CMake Tools newcomer experience on Windows in 2026 was not independently verified beyond the modules post.
- Minecraft Bedrock's implementation language was not confirmed by any source found (search returned only RenderDragon descriptions).

---

## Rust: state of Rust for game development in late 2026

### Takeaway
Rust's build and dependency story (Cargo) is the opposite of the user's C++ pain, and the graphics stack (wgpu, winit, Bevy) is alive with quarterly releases. The evidence against it is specific and well documented: slow iteration, immature hot reload, borrow-checker friction on shared mutable game state, constant breaking releases in the core crates, and very few shipped commercial games. Bevy still has no editor at 0.20.

### Cited Findings

Versions and cadence
- Bevy 0.20 was released 8 Oct 2026; Bevy 0.19 in June 2026 (261 contributors) — [Bevy 0.20](https://bevy.org/news/bevy-0-20/); [Bevy 0.19](https://bevy.org/news/bevy-0-19/)
- Bevy 0.20 ships no editor; the BSN scene syntax changed again this cycle and the hot-reloadable `.bsn` file format is still future work; a 0.19 to 0.20 migration guide is required — [Bevy 0.20](https://bevy.org/news/bevy-0-20/)
- Bevy 0.20 notes mesh shaders as usable for voxel rendering (citing the Minecraft mod nvidium) but ships nothing voxel-specific — [Bevy 0.20](https://bevy.org/news/bevy-0-20/)
- wgpu 30.0.0 is dated 1 Jul 2026 and 31.0.1 is indexed on docs.rs; wgpu states it releases a breaking major version every three months — [wgpu 30.0.0](https://sourceforge.net/projects/wgpu.mirror/files/v30.0.0/); [wgpu 31.0.1](https://docs.rs/crate/wgpu/31.0.1)
- Rust 1.95.0 shipped 16 Apr 2026 and 1.96.0 on 28 May 2026 (six-week cadence) — [Rust 1.95.0](https://blog.rust-lang.org/2026/04/16/Rust-1.95.0/); [Rust 1.96.0](https://blog.rust-lang.org/2026/05/28/Rust-1.96.0/)

Compile times, iteration, hot reload
- The Rust project's 2026 goals include a "Fast Builds" roadmap: faster incremental codegen via the Cranelift backend (target 2x within that backend) and "Relink, Don't Rebuild" to avoid rebuilding downstream crates when only function bodies change. These are goals, not shipped defaults — [Rust 2026 goals: Fast Builds](https://rust-lang.github.io/goals/2026/roadmap-fast-builds.html); [cg_clif goal](https://goals.rust-lang.org/2026/improve-cg_clif-performance.html)
- Dioxus's Subsecond hot-patching is integrated into Bevy; a 2025 commenter reported ~130 ms patch times on an M4 Mac, and a Bevy community crate reported ~500 ms — [Hacker News thread](https://news.ycombinator.com/item?id=44369642); [Dioxus hot reload docs](https://www.mintlify.com/DioxusLabs/dioxus/cli/hot-reload)
- Documented limits of Rust hot reload approaches: hot-reloaded functions cannot be generic, and changing code in the crate that defines components can change TypeIds so queries silently return nothing — [Hot Reloading for Rust Gamedev](https://blog-8fw.pages.dev/posts/hot-reloading-rust)

Critique: LogLog Games, "Leaving Rust gamedev after 3 years" (26 Apr 2024)
- Author background: two-person indie studio, ~3 years and 100k+ lines of Rust game code, shipped games on Steam, wrote their own 2D engine (Comfy), used Bevy and Macroquad — [LogLog Games](https://loglog.games/blog/leaving-rust-gamedev/)
- Core claim: "the borrow checker forces a refactor at the most inconvenient times", which blocks throwaway prototyping; workarounds (events, command buffers) scatter simple logic — [LogLog Games](https://loglog.games/blog/leaving-rust-gamedev/)
- ECS is often adopted in Rust as a borrow-checker workaround rather than for composition or performance — [LogLog Games](https://loglog.games/blog/leaving-rust-gamedev/)
- Hot reloading was the number one reason for returning to Unity; `hot-lib-reloader` was unreliable for them — [LogLog Games](https://loglog.games/blog/leaving-rust-gamedev/)
- Other points: slow incremental builds especially on Windows, proc macros and serde adding rebuild time, no compile-time reflection, weak options for stylised game UI, orphan rule too strict for application code, global-state workarounds (`AtomicRefCell`) producing runtime double-borrow crashes, and ecosystem hype outrunning practical quality (Rapier instability cited) — [LogLog Games](https://loglog.games/blog/leaving-rust-gamedev/)

Responses and counter-evidence
- Bevy's own maintainers concede part of it: Alice Cecile wrote in Sept 2024 that Bevy has "a critical technical limitation: our UI solution sucks" — [Bevy: dream job post](https://bevy.org/news/dream-job/)
- Tiny Glade shipped on Steam in Sept 2024, written in Rust using a modified/partial Bevy, and is commonly cited as the counterexample — [80.lv interview](https://80.lv/articles/exclusive-tiny-glade-developers-discuss-bevy-proceduralism-publishers-cozy-games/); [GamingOnLinux](https://www.gamingonlinux.com/2024/09/chill-diorama-builder-tiny-glade-is-out-now)

Borrow checker vs voxel architectures
- Neighbour access across chunks is a known friction point: the borrow checker cannot reason about disjoint indices at run time, so voxel light propagation that reads neighbouring chunks while writing one needs restructuring or locks — [Rust users forum](https://users.rust-lang.org/t/grid-based-compile-error-for-surrounding-neighbours/98065)
- A solo Rust + wgpu voxel engine author describes the rendering boilerplate as not clean or concise, and the project is paused — [mcrs](https://github.com/dannowilby/mcrs)

Veloren (largest Rust voxel game)
- Open-source multiplayer voxel RPG written entirely in Rust, GPL-3.0; building from source requires a nightly Rust toolchain — [rustutils: Veloren](https://rustutils.com/tools/veloren/)
- Workspace layout: `voxygen` (3D client frontend), `server-cli`, headless `server` and `client` libraries, `world` (worldgen and simulation usable standalone), `network`, and `common`, which "implements behaviour and contains definitions that are common to both client and server" — [Veloren book: codebase structure](https://book.veloren.net/contributors/developers/codebase-structure.html)
- Plugins compile to WebAssembly, are sandboxed, are intended to be sent to clients on connect, and Rust is the only officially supported plugin language; the API is described as unstable and inter-plugin dependencies are unsupported — [Veloren book: codebase structure](https://book.veloren.net/contributors/developers/codebase-structure.html); [Veloren book: writing a plugin](https://book.veloren.net/contributors/modders/writing-a-plugin.html)
- A devblog reports plugins can define new items but "sending plugins from the server to the client is still missing" (post date not captured) — [This Week in Veloren 219](https://veloren.net/blog/devblog-219)

Learning resources
- "Learn Wgpu" is the standard Rust-language tutorial for the WebGPU API — [gamedev.net graphics resources collection](https://gamedev.net/recommends/collections/graphics-programming-resources/)

### Inferences
- The LogLog critique is mostly about gameplay iteration speed in a small commercial studio. A voxel engine is weighted toward systems work (meshing, storage, threading, networking), where Rust's strengths (data-race freedom for chunk jobs, Cargo, cross-compiling a headless Linux server) apply more directly. Both things are true at once: engine internals suit Rust, gameplay scripting on top of it is where the pain concentrates.
- Three core dependencies (Bevy, wgpu, winit) ship breaking releases roughly quarterly. Over a multi-year solo project that is a recurring migration tax unless versions are pinned for long stretches.
- For this user, Rust removes the exact C++ obstacles named (linker, build system, packages) and replaces them with a different learning cost (ownership model) that the user has only lightly sampled.
- Using wgpu + winit directly without Bevy is the common path for custom voxel engines, which sidesteps Bevy churn but means every tutorial outside "Learn Wgpu" (LearnOpenGL, vkguide) must be translated from C++.

### Gaps
- Current stable Rust in December 2026 not verified (1.96 confirmed; a wgpu doc example mentions 1.97; by cadence it should be around 1.99 to 1.100, unverified).
- Which wgpu version Bevy 0.20 pins was not found.
- No direct maintainer rebuttal to the LogLog post was found; no 2026 Rust gamedev survey results were found.
- No Veloren developer statements on compile times or hot reloading were found; Veloren's ECS (specs, by background knowledge) and renderer (wgpu, by background knowledge) were not confirmed by the page fetched.
- glam, rapier, and networking crates (renet, quinn, lightyear, etc.) current versions and health were not checked this session.
- Windows debugging experience for Rust (VS debugger / natvis, RustRover, Tracy integration) not verified.

---

## Zig: maturity, breaking changes, build system, C interop, Cubyz. Stable enough for a multi-year project?

### Takeaway
Zig has not shipped 1.0 and has no date for it. 2026 brought two releases (0.16 in April, 0.17 in October), each with sweeping breaking changes to I/O, the build system, C import, and core builtins. Cubyz proves a Minecraft-style voxel game can be built in it, but the project carries a pinned compiler and Windows is only a Tier 2 target.

### Cited Findings
- Zig 0.16.0 was released 13/14 April 2026 (eight months of work, 244 contributors, 1,183 commits per secondary reports) — [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html); [WebProNews](https://www.webpronews.com/zigs-long-wait-for-1-0-andrew-kelley-demands-perfection-over-speed/)
- 0.16 breaking changes: all I/O now requires passing an `Io` instance (e.g. `file.close()` became `file.close(io)`), all `fs` APIs migrated, `GenericWriter`, `AnyWriter`, `Thread.Pool` and the thread-safe allocator wrapper removed, `@Type` replaced by per-kind builtins, async reintroduced as `io.async` / `io.concurrent` — [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)
- 0.16 deprecated `@cImport`; C translation moves into the build system via `b.addTranslateC` — [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)
- `x86_64-windows` is listed as a Tier 2 target in the 0.16 support table; 0.16 uses LLVM 21 — [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)
- Zig 0.17.0 shipped in October 2026 (one guide says 1 October) with a reworked build system split into a "configurer" and a "maker", LLVM 22, and incremental compilation on x86_64-linux — [Linuxiac](https://linuxiac.com/zig-0-17-programming-language-lands-with-reworked-build-system/); [byteiota upgrade guide](https://byteiota.com/zig-0-17-upgrade-guide/)
- 0.17 fully removed `@cImport`, redefined `@bitCast` semantics, and ZLS (the language server) was broken against 0.17.0 at launch (secondary source) — [byteiota upgrade guide](https://byteiota.com/zig-0-17-upgrade-guide/)
- No 1.0 date exists; Andrew Kelley describes the delay as intentional — [WebProNews](https://www.webpronews.com/zigs-long-wait-for-1-0-andrew-kelley-demands-perfection-over-speed/)
- Cubyz: voxel sandbox written in Zig (rewritten from Java starting August 2022), 3.8k GitHub stars, 2,267 commits, GPL-3.0, Windows and Linux only ("Mac is not supported, as it does not have OpenGL 4.3"), run scripts fetch a compatible compiler rather than relying on an installed one — [Cubyz GitHub](https://github.com/PixelGuys/Cubyz)
- Zig was 4th most admired language (64%) in the 2025 Stack Overflow survey, behind Rust (72%), Gleam and Elixir — [Stack Overflow Survey 2025](https://survey.stackoverflow.co/2025/technology/)

### Inferences
- Stability verdict from the evidence: the language and standard library broke core APIs twice in 2026 (I/O interface, C import mechanism, build system architecture, a cast builtin). A multi-year project must either pin a compiler version for long periods (as Cubyz's scripts effectively do) or budget a migration every six to eight months.
- Zig's C interop is its main ecosystem answer: GLFW, SDL, Vulkan, and C audio/physics libraries are usable without bindings generators, but the mechanism for doing so changed in both 2026 releases, so tutorials older than a year will not compile as written.
- Incremental compilation landing first on x86_64-linux suggests the fastest edit-compile loop is not yet available on Windows; combined with Tier 2 status this makes Windows a second-class development host relative to Linux.
- A newcomer to systems programming gets manual memory management without Rust's compile-time safety net and without C++'s volume of learning material.

### Gaps
- The JetBrains article "Why Zig isn't 1.0 yet" (June 2026) returned HTTP 403 and was not read.
- The roadmap section of the 0.16 notes and the incremental/self-hosted backend status on Windows were truncated and not read; the official 0.17 release notes were not opened.
- Cubyz's exact pinned Zig version, release cadence, and developer commentary on upgrade pain were not found.
- Debugger experience on Windows (PDB quality, Visual Studio / RAD Debugger usability) not verified.
- Mach engine and zig-gamedev library status not checked.

---

## C#: performance for voxel workloads, Native AOT, GC, graphics bindings, and evidence from Vintage Story, Terraria, Hytale

### Takeaway
C# has the strongest shipped evidence in this exact genre after Java: Vintage Story (custom C#/OpenGL engine via OpenTK, now on .NET 10) and Hytale's client (C#) are both live voxel games. Tooling is frictionless on Windows and modding via managed assemblies is proven. The weak spots are a thinner, partly unmaintained set of low-level graphics bindings and the need for allocation discipline to keep the GC quiet.

### Cited Findings

Platform
- .NET 11 shipped 10 Nov 2026 with C# 15 as a Standard Term Support release (two years); .NET 10 remains the LTS; .NET 8 and 9 reached end of support the same day — [.NET blog](https://devblogs.microsoft.com/dotnet/?p=61205); [InfoQ](https://infoq.com/news/2026/11/dotnet-11-release)
- .NET 11 Native AOT: interface dispatch now uses a shared helper that reduces code size and improves throughput for interface-heavy workloads — [.NET blog](https://devblogs.microsoft.com/dotnet/?p=61205)
- Stephen Toub's annual "Performance Improvements in .NET 11" post documents hundreds of runtime and library optimisations — [.NET blog](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-11/)
- Structs are stored inline in their container or on the stack, which is the basis of the standard guidance for allocation-free hot paths with `Span<T>` — [Microsoft Learn: write safe, efficient code](https://learn.microsoft.com/dotnet/csharp/write-safe-efficient-code)
- Zero allocations in one method does not guarantee zero GC pauses process-wide, since any thread can allocate; pooling is recommended for large buffers — [HackerNoon](https://hackernoon.com/designing-zero-gc-hot-paths-in-net-with-explicit-memory-ownership)

Vintage Story
- Written in C# with OpenTK (OpenGL 3.3) on a fork of the ManicDigger engine; the studio describes "our own cross-platform game engine written in C# and OpenGL"; engine development began February 2016 — [OpenTK: projects using OpenTK](https://opentk.net/resources.html); [Vintage Story: about](https://www.vintagestory.at/aboutus.html/)
- Requires the .NET 10 Desktop Runtime from version 1.22 (it moved to .NET 7 at 1.18.8) — [Vintage Story 1.22 notes](https://info.vintagestory.at/v1dot22)
- Engine code lives in `VintageStoryLib.dll` and `VintageStoryApi.dll`; game content is separated into mods as far as possible, i.e. the base game is itself built on the mod API — [VS wiki: Understanding the VS Engine](https://wiki.vintagestory.at/index.php/Modding:Understanding_the_VS_Engine)
- Code mods are C# assemblies; runtime patching through Harmony is officially documented, and a mod "starts once for the server and once for the client" in the same process in single-player — [VS wiki: Monkey patching](https://wiki.vintagestory.at/index.php/Monkey_patching)

Hytale (verified language split)
- An official 2024 Hytale post describes the original architecture as "a Java server and C# client" that was being rebuilt in C++ — [Hytale official explainer](https://hytale.com/news/2024/6/summer-2024-technical-explainer-hytale-s-entity-component-system-oPwpCAMdI)
- The C++ rewrite was dropped; the game entered early access on 13 Jan 2026 on the legacy C# client + Java server build (secondary sources and Wikipedia agree) — [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale); [Hostinger explainer](https://www.hostinger.com/tutorials/what-is-hytale/)
- The official server requires Java 25 and at least 4 GB of memory — [Hytale support](https://support.hytale.com/hc/en-us/articles/45326769420827)
- Modding is server-side first: Java JAR plugins hosted on the server, nothing installed by players, and single-player runs a local server instance; founder Simon said "I'm not sure I'll actively support client side mods" — [Hytale Modding docs](https://hytalemodding.dev/en/docs/established-information/server/content-categories/plugin); [CurseForge FAQ with Simon and Slikey](https://blog.curseforge.com/hytale-faq-answered-by-simon-and-slikey-from-hypixel-studios/)
- A community project (Shard, July 2026) is reimplementing the server in C#; it is unofficial — [Hytale Modding: Introducing Shard](https://hytalemodding.dev/news/2026/07/introducing-shard)

Terraria / tModLoader
- tModLoader runs on the .NET 8 runtime, uses FNA in place of XNA on clients, and uses MonoMod for runtime hooks — [tModLoader on Steam](https://store.steampowered.com/app/1281930/tModLoader/); [MonoMod](https://github.com/MonoMod/MonoMod)
- Harmony patches .NET methods at run time without modifying DLLs on disk — [Harmony](https://github.com/pardeike/harmony)

Graphics bindings
- Silk.NET 3.0 is still in preview (roadmap calls Preview 4 "production-ready"; adds SDL3 and combined OpenGL bindings); the README asks for help maintaining 2.x — [Silk.NET v3 changelog](https://dotnet.github.io/Silk.NET/docs/v3/CHANGELOG); [Silk.NET repo](https://github.com/dotnet/Silk.NET)
- Veldrid's original maintainer stopped sharing public updates in February 2023; a maintained fork, NeoVeldrid (1.3.1), replaces its native bindings with Silk.NET — [Veldrid](https://github.com/mellinoe/veldrid); [NeoVeldrid on NuGet](https://feed.nuget.org/packages/NeoVeldrid/)

### Inferences
- For this user C# is the lowest-friction path that still has direct genre proof: NuGet and `dotnet build` remove the build-system problem entirely, the Visual Studio debugger and profilers are first-party on Windows, and the language is close to Dart/TypeScript in feel.
- Vintage Story's design (engine DLLs plus a public API DLL, base game implemented as mods, same assembly loaded on both sides) is a concrete template for both the single-language client/server question and the modding question.
- Hytale's history cuts both ways: the C#/Java build was good enough to ship after a C++ rewrite failed, but the two-language split is a legacy of its origin rather than a design recommendation, and the community is now writing a C# server.
- The binding layer is the real risk: OpenTK is proven by Vintage Story, but the modern-API options (Silk.NET 3 in long preview, Veldrid abandoned and forked) are less settled than the equivalents in C++ or Rust.
- Native AOT helps a headless Linux server's startup and footprint but conflicts with loading mod assemblies at run time, so an AOT build and managed-assembly mods are in tension (background knowledge on AOT restrictions; not verified this session).

### Gaps
- No source found on Vintage Story's GC behaviour, stutter, or how its developers manage allocations; no benchmarks for voxel meshing in .NET 11 vs C++/Rust.
- OpenTK current version (5.x) and maintenance status not found; MonoGame, FNA, and wgpu .NET bindings status not checked.
- Satori GC / other low-pause .NET GC work: nothing found.
- Could not find an official Hytale statement on the reversion; the C# client claim for the shipping build rests on the 2024 official post plus secondary sources. The "closed-source C# client acting purely as renderer and input processor" description comes from one commercial blog only.
- How tModLoader loads and isolates mod assemblies (AssemblyLoadContext) was not confirmed.

---

## Java: is there a real case beyond "Minecraft did it"?

### Takeaway
Yes, on evidence, though narrower than the modding ecosystem suggests. Two shipping voxel products run Java 25 today (Minecraft Java Edition and Hytale's server), native interop is now a finished platform feature (FFM) that LWJGL uses by default, and Mojang is moving the client to Vulkan. Against it: value types (Valhalla) are still not usable in a release JDK in December 2026, so cache-friendly data layout remains manual, and the cubic-chunks performance story has relied on community rewrites like Sodium.

### Cited Findings
- Minecraft Java Edition 26.1 uses Java 25 and ships unobfuscated; NeoForge requires Gradle 9.1+; Fabric moved to Mojang's official names — [NeoForge 26.1](https://neoforged.net/news/26.1release/); [Fabric porting guide](https://docs.fabricmc.net/develop/porting/)
- No mod built for 1.21.11 or earlier works on 26.1, even as a compile-only dependency — [Fabric porting guide](https://docs.fabricmc.net/develop/porting/)
- Mojang is replacing OpenGL with a Vulkan renderer in Java Edition, with a user-selectable switch during the transition and OpenGL to be removed later; Mojang promises eventual performance gains without a timeline — [Minecraft.net](https://www.minecraft.net/en-us/article/another-step-towards-vibrant-visuals-for-java-edition); [GamingOnLinux](https://gamingonlinux.com/2026/02/minecraft-java-is-switching-from-opengl-to-vulkan-for-the-vibrant-visuals-update)
- Sodium is a rendering-only optimisation mod ("By design, Sodium only optimizes the rendering code"); 0.7.0 (Sept 2025) added frame-rate-independent chunk meshing scheduling and draw batch caching; 0.9.1 for Minecraft 26.1.2 (July 2026) added asynchronous occlusion culling — [Sodium](https://github.com/CaffeineMC/sodium); [Sodium changelog](https://modrinth.com/mod/sodium/changelog)
- Sodium's team reported performance regressions introduced by vanilla 1.21.5 that they were still investigating — [Sodium changelog](https://modrinth.com/mod/sodium/changelog)
- The Foreign Function & Memory API (Panama) has been final since JDK 22 (JEP 454) — [JEP 454](https://openjdk.org/jeps/454)
- LWJGL 3.4.0 added an FFM-based backend for downcalls, upcalls and off-heap memory, enabled by default on JDK 25+; 3.4.3 is the newest release found — [LWJGL releases](https://github.com/lwjgl/lwjgl3/releases)
- Valhalla did not ship in JDK 27 (Sept 2026); JEP 401 Value Classes and Objects (Preview) is targeted at JDK 28 — [InfoWorld: JDK 27](https://www.infoworld.com/article/4229750/jdk-27-the-quiet-before-the-storm.html); [The Register](https://theregister.com/devops/2026/06/15/javas-project-valhalla-finally-lands-a-preview-in-jdk-28/5255557)
- InfoQ (Aug 2026) reports JEP 401 integrated into JDK 28 as a preview; the JEP page showed "Submitted" when searched (possible stale cache) — [InfoQ](https://infoq.com/news/2026/08/jep401-value-objects-preview); conflicting status at [JEP 401](https://openjdk.org/jeps/401)
- A community Vulkan modpack recommends Java 25 with `-XX:+UseZGC -XX:+UseCompactObjectHeaders` (community advice, not Mojang's) — [Modrinth](https://modrinth.com/modpack/fov/)
- Hytale's server is Java 25, minimum 4 GB — [Hytale support](https://support.hytale.com/hc/en-us/articles/45326769420827)
- Cubyz was originally written in Java and was rewritten in Zig from 2022 — [Cubyz GitHub](https://github.com/PixelGuys/Cubyz)

### Inferences
- The case for Java is: mature cross-platform runtime, trivial headless Linux server deployment, the largest body of voxel-specific prior art and readable reference code (Minecraft itself is now unobfuscated; Sodium, Lithium-style mods and server forks document real optimisation techniques), and the best-known mod-loading model.
- The case against: without Valhalla in a release, arrays of small objects (vectors, block positions, vertex data) still need manual flattening into primitive arrays or off-heap memory, which is the same discipline C# offers natively through structs and `Span`. Value classes arrive at earliest as a preview in JDK 28 (March 2027) and are expected to remain preview for some time.
- Sodium's existence is double-edged evidence: it shows Java can render voxel worlds much faster than vanilla does, and it shows the performance came from deliberate low-level engineering rather than the default idioms.
- For this user specifically Java has no tooling friction (Gradle, IntelliJ), but it is the stated least-preferred option and C# covers the same niche with value types and comparable genre evidence.

### Gaps
- No source found this session for ZGC / Shenandoah pause times in Minecraft or other games on JDK 25; generational ZGC's status (background knowledge: default ZGC mode since JDK 23) not re-verified.
- No quantitative Sodium vs vanilla figures from an independent source.
- NeoForge vs Fabric ecosystem sizes and whether 26.1 has become the stable modding target were not confirmed.
- No shipped non-Minecraft Java voxel engine besides Hytale's server was verified (Terasology and others not checked).

---

## Go: viable for the client and/or the dedicated server?

### Takeaway
There is working evidence for Go as a voxel game server (Dragonfly, a Bedrock-protocol server library used in production) and essentially none for a shipped 3D voxel client. The client side depends on cgo bindings to OpenGL/GLFW with per-call overhead, and Go's 3D ecosystem is small and largely hobby-grade.

### Cited Findings
- Go 1.26 (Feb 2026) made the Green Tea garbage collector the default and reduced baseline cgo call overhead by about 30% — [Go 1.26 release notes](https://go.dev/doc/go1.26)
- Earlier measurements put a trivial cgo call at roughly 60 ns, most of it runtime bookkeeping — [Go issue 42469](https://go.dev/issue/42469)
- G3N, the main Go OpenGL 3D engine, requires a GCC-compatible C compiler and an OpenGL driver to build — [G3N engine](https://github.com/g3n/engine)
- The author of Tetra3D (a 3D renderer on Ebitengine) states that Ebitengine has little native 3D support and that Go's 3D options are limited to g3n, go-gl and raylib-go — [Tetra3D](https://github.com/solarlune/tetra3d)
- Go voxel clients found are proofs of concept or under development: CaveExplorer (on G3N) and Lapis (go-gl + GLFW) — [CaveExplorer](https://github.com/lquesada/CaveExplorer); [Lapis](https://pkg.go.dev/github.com/mergenthedev/lapis)
- Dragonfly is "a heavily asynchronous server software for Minecraft: Bedrock Edition written in Go", used as a library, and a third-party guide says production Bedrock servers run on it — [Dragonfly on pkg.go.dev](https://pkg.go.dev/github.com/df-mc/dragonfly@v0.3.0); [Dragonfly guide](https://minecraft.how/blog/post/dragonfly-bedrock-server-guide)
- Go's collector is a concurrent mark-sweep design tuned through GOGC and a memory limit — [Go GC guide](https://go.dev/doc/gc-guide)

### Inferences
- Go is defensible for a server-only role: goroutines suit per-connection and per-chunk work, cross-compiling a static Linux binary from Windows is trivial, and the user already knows it. Dragonfly demonstrates the architecture works for a Minecraft-protocol server.
- Go for the client is the weakest option surveyed: a cgo toolchain on Windows reintroduces a C compiler dependency (the thing the user wanted to avoid), draw-call-level cgo overhead must be batched around, there are no value-type generics specialised for math the way Rust/C#/C++ have, and there is no shipped 3D game evidence.
- Choosing Go for the server forces a different language for the client, which triggers the duplication cost discussed in the client/server section.

### Gaps
- Go 1.27 (expected August 2026 by Go's cadence) was not confirmed.
- No published Dragonfly performance, tick-time or GC-pause data found.
- No commercially shipped 3D game in Go was found; this is absence of evidence from a limited search, not proof of absence.
- purego / WebGPU-without-cgo bindings (go-webgpu/goffi appeared in results) were not evaluated.

---

## Odin and others (Jai, C, D, Nim, Kotlin): maturity, bundled libraries, shipped games, community

### Takeaway
Odin is the most "batteries included" option for raw graphics access (official vendor bindings for SDL, raylib, Vulkan, OpenGL ship with the compiler) and now has a visible list of small Steam releases, but it has no 1.0, no package manager by design, and a small community. Jai is still closed beta. D, Nim and Kotlin have hobby voxel projects but no shipped evidence found.

### Cited Findings

Odin
- The official `vendor` collection ships bindings for common C libraries including OpenGL, Vulkan, SDL and raylib with the compiler; raylib was updated to major version 6 in 2026 — [Odin vendor collection](https://pkg.odin-lang.org/vendor/); [Odin 2026 Spring & Summer newsletter](https://odin-lang.org/news/newsletter-2026-spring-summer/)
- Odin ships monthly `dev-YYYY-MM` releases rather than numbered versions; dev-2026-03 contained a breaking change, and a "new core:os" overhaul landed in early 2026 — [Odin releases](https://github.com/odin-lang/Odin/releases); [Odin Q1 2026 newsletter](https://odin-lang.org/news/newsletter-2026-q1/)
- The official games page lists 19 Steam titles (11 marked released, the rest upcoming or in development) and 22 itch.io/jam projects; libraries named are mostly raylib, Sokol and SDL2, with one upcoming title on a custom Vulkan ray-tracing engine — [Odin games showcase](https://odin-lang.org/games)
- The released Steam titles listed are small-scope games (e.g. Zombies Aren't Real, Cosmo Piercers, Volt Deck, Solar Storm, CAT & ONION) — [Odin games showcase](https://odin-lang.org/games)

Jai
- As of 24 Feb 2026 the compiler remained in invite-only closed beta (version 0.2.026, 21 Feb 2026), expected to stay so until shortly after Jonathan Blow's next game ships — [Wikipedia: Jai](https://en.wikipedia.org/wiki/Jai_(programming_language))
- One outlet reported a public release date of 8 October 2026; this was not corroborated by any other source found — [byteiota](https://byteiota.com/jai-programming-language-jonathan-blow-2026/)

D, Nim, Kotlin, custom languages
- D: Voxelman, a plugin-driven voxel engine, was highlighted by the D blog in 2016; no shipped game found — [D Blog](https://blog.dlang.org/archive/2016/12/30/project-highlight-voxelman/)
- Nim: Fog Frog Wars (custom engine, by Nim's creator) lists Early Access Q3 2026 — [nim-lang.org](https://nim-lang.org/araq/fogfrogwars.html)
- Kotlin: hobby voxel engines exist on libGDX/LWJGL (e.g. Chunk Stories); no shipped commercial title found — [Chunk Stories listing](https://relatedrepos.com/gh/Hugobros3/chunkstories)
- Voxile, a ray-traced voxel game, was built in its own engine and its own programming language — [Hacker News listing](https://hn.nuxt.dev/item/47239042)

### Inferences
- Odin's shipped-game list is real but consists of small 2D or jam-scale titles; nothing on it is comparable in scope to a networked voxel sandbox. EmberGen (a tool, by background knowledge) remains the usual large-scale proof point and was not re-verified here.
- Odin's bundled vendor libraries remove the dependency-setup problem for the common graphics stack more completely than any other native option, at the cost of having no ecosystem beyond what is vendored or hand-bound.
- Kotlin is best understood as a variant of the Java option (same JVM, LWJGL, GC, and mod-loading model) with nicer syntax, not as a separate evidence base.
- Jai cannot be planned around: no confirmed public availability.

### Gaps
- Odin 1.0 plans, community size (Discord/forum numbers), and Windows debugger workflow (RAD Debugger, RemedyBG, Visual Studio) returned nothing citable.
- Whether Jai went public in autumn 2026 is unresolved; whether Order of the Sinking Star shipped was not checked.
- Plain C (raylib/SDL3 + hand-rolled engine) was not researched beyond incidental hits; no shipped C voxel game was verified.
- An October 2026 claim of a 2.4x Odin compiler speed-up came from a low-quality source and was not confirmed.

---

## Is splitting languages (client in one, server in another) sensible in this genre?

### Takeaway
The shipped evidence leans toward one language with a shared "common" library. Veloren, Vintage Story and Luanti all run the same simulation code on both sides; Hytale is the one live split-language example and its split is inherited, with its singleplayer mode running a local Java server next to the C# client.

### Cited Findings
- Veloren keeps a `common` crate that "implements behaviour and contains definitions that are common to both client and server", plus a standalone `world` crate, with separate thin `client`/`server` libraries and frontends — [Veloren book](https://book.veloren.net/contributors/developers/codebase-structure.html)
- Vintage Story loads a code mod "once for the server and once for the client", in one process in single-player, against a shared API assembly — [VS wiki: Monkey patching](https://wiki.vintagestory.at/index.php/Monkey_patching); [VS wiki: engine](https://wiki.vintagestory.at/index.php/Modding:Understanding_the_VS_Engine)
- Hytale ships a C# client with a Java server; single-player runs a local server instance so server plugins work offline — [Hytale Modding docs](https://hytalemodding.dev/en/docs/established-information/server/content-categories/plugin)
- Hypixel's attempted fix for the split was a unified C++ codebase for both sides, which was later abandoned — [Hytale official 2024 explainer](https://hytale.com/news/2024/6/summer-2024-technical-explainer-hytale-s-entity-component-system-oPwpCAMdI); [Wikipedia: Hytale](https://en.wikipedia.org/wiki/Hytale)
- Luanti is adding server-sent client-side modding (SSCSM), including item/node definitions in 5.17, i.e. pushing shared logic to both sides of one engine — [GamingOnLinux on Luanti 5.17](https://www.gamingonlinux.com/2026/08/voxel-game-creation-platform-luanti-formerly-minetest-gets-basic-gamepad-support-security-fixes/)
- Dragonfly shows a server written in a different language from its client is feasible when the wire protocol is the contract — [Dragonfly](https://pkg.go.dev/github.com/df-mc/dragonfly@v0.3.0)

### Inferences
- In a voxel sandbox the client needs a large share of the server's logic: block and item definitions, chunk storage and serialisation, collision and movement for client-side prediction, and often world generation for single-player. A language split means writing and keeping in sync two implementations of each, or shipping two runtimes for single-player (Hytale's approach).
- For a solo developer the duplication cost is paid by one person, so the argument for one language is stronger than it is for a studio. A split (for example Go server, other-language client) is only attractive if the client is a pure renderer of server-authoritative state with no prediction, which hurts feel at real-world latency.
- All of C++, Rust, C#, Java, Zig and Odin can target a headless Linux server from the same codebase; the single-language constraint mainly eliminates "Go for the server" rather than any client candidate.

### Gaps
- No explicit developer postmortem was found that quantifies the cost of a split-language voxel codebase; Hytale's team has not published one that was found.
- Minecraft Java Edition's integrated-server design (background knowledge: single-player runs the server in-process) was not confirmed by a source this session.

---

## Which languages have the best learning resources for graphics and engine programming without translation?

### Takeaway
C++ has by far the deepest tutorial base (LearnOpenGL, Vulkan guides, most engine-architecture books and talks). Rust has one strong native path (Learn Wgpu). Every other language requires translating C/C++ material, with difficulty depending on how closely its bindings mirror the C API.

### Cited Findings
- LearnOpenGL is repeatedly named the top free graphics tutorial, taught in C++, taking a learner from a triangle through textures, lighting and shadows — [gamedev.net: beginner graphics programming study guide](https://gamedev.net/tutorials/programming/graphics/beginner-graphics-programming-study-guide-r6168); [graphics programmer roadmap 2026](https://braindetox.kr/en/posts/graphics_programmer_learning_2026.html)
- VkGuide (Victor Blanco) is listed among standard Vulkan learning resources — [gamedev.net: graphics programming resources](https://gamedev.net/recommends/collections/graphics-programming-resources/)
- Learn Wgpu is a WebGPU tutorial written in Rust for the wgpu library — [gamedev.net: graphics programming resources](https://gamedev.net/recommends/collections/graphics-programming-resources/)
- One roadmap suggests starting with software-renderer tutorials (tinyrenderer, tinyraytracer) to learn pipeline concepts before a GPU API — [graphics programmer roadmap 2026](https://braindetox.kr/en/posts/graphics_programmer_learning_2026.html)
- Odin and Zig expose the C APIs (OpenGL, Vulkan, SDL, raylib) nearly 1:1 through vendored bindings or C translation — [Odin vendor collection](https://pkg.odin-lang.org/vendor/); [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html)
- C# has OpenTK as a thin OpenGL binding, used by Vintage Story at OpenGL 3.3 — [OpenTK resources](https://opentk.net/resources.html)
- Java's LWJGL mirrors the C APIs and is what Minecraft uses; Minecraft Java Edition is now unobfuscated — [LWJGL releases](https://github.com/lwjgl/lwjgl3/releases); [Fabric porting guide](https://docs.fabricmc.net/develop/porting/)

### Inferences
- Ranking by "can follow tutorials verbatim": C++ first (nearly all material), Rust second (Learn Wgpu only, and wgpu's quarterly breaking releases age tutorials quickly), then C, Odin and Zig (API calls match C tutorials line for line, surrounding C++ code must be rewritten), then C# and Java (thin bindings with matching function names; OpenGL tutorials translate mechanically, Vulkan ones less so).
- Voxel-specific knowledge (greedy meshing, chunk palettes, light propagation, LOD) is mostly language-agnostic blog posts and talks, plus reference implementations in Java (Minecraft, Sodium), C++ (Luanti), Rust (Veloren), C# (Vintage Story's public API and mods) and Zig (Cubyz). No language has a monopoly here.
- For a beginner in graphics, OpenGL 3.3/4.x is the gentlest on-ramp and is what Vintage Story and Cubyz ship on; it is unavailable at 4.3+ on macOS, which is why Cubyz has no Mac build. wgpu or Vulkan avoid that but raise the learning curve.

### Gaps
- No source ranked tutorials by language for 2026; canonical tutorial URLs (learnopengl.com, vkguide.dev, sotrh.github.io/learn-wgpu, vulkan-tutorial.com) are from background knowledge and were not fetched to check currency.
- SDL3 GPU API tutorial availability was not found.
- C#-, Java-, Odin- and Zig-specific graphics tutorial quality was not assessed.

---

## How does each choice affect modding options later?

### Takeaway
Managed runtimes (C#, Java) give the richest proven modding with the least engine-side work: mods are ordinary assemblies/JARs and can patch engine code at run time. Native languages (C++, Rust, Zig, Odin) must design a modding boundary up front, with embedded Lua (Luanti) the proven route and WebAssembly (Veloren) promising but still unfinished after years.

### Cited Findings
- Java: Minecraft's ecosystem is built on loaders (NeoForge, Fabric) over JARs; Hytale's mods are Java JAR plugins on the server that clients need not install — [NeoForge 26.1](https://neoforged.net/news/26.1release/); [Hytale Modding docs](https://hytalemodding.dev/en/docs/established-information/server/content-categories/plugin)
- Java cost: every pre-26.1 Minecraft mod broke on 26.1 — [Fabric porting guide](https://docs.fabricmc.net/develop/porting/)
- C#: Vintage Story code mods are C# assemblies against a public API DLL with official Harmony patching docs and project templates; tModLoader uses MonoMod runtime hooks, whose docs recommend detours/hooks because they were "built with multiple mod support in mind" — [VS wiki: Monkey patching](https://wiki.vintagestory.at/index.php/Monkey_patching); [VS mod templates](https://mods.vintagestory.at/dotnetmodtmplts); [MonoMod](https://github.com/MonoMod/MonoMod)
- C# cost: Vintage Story mods had to be retargeted when the game moved to .NET 10 at 1.22 — [Vintage Story forum](https://www.vintagestory.at/forums/topic/20770-what-all-did-you-have-to-do-to-make-your-121-mod-work-for-122/)
- C++ with embedded Lua: Luanti exposes a documented Lua modding API and is adding server-sent client-side mods — [Luanti Lua API](https://api.luanti.org/); [Luanti changelog](https://docs.luanti.org/about/changelog/)
- Rust with WebAssembly: Veloren plugins are sandboxed WASM with a WIT-defined interface, Rust-only bindings, an API described as unstable, and server-to-client plugin distribution still missing in the latest devblog found — [Veloren book: writing a plugin](https://book.veloren.net/contributors/modders/writing-a-plugin.html); [Veloren devblog 219](https://veloren.net/blog/devblog-219)
- Hytale's founder is unsure client-side mods will be actively supported at all — [CurseForge FAQ](https://blog.curseforge.com/hytale-faq-answered-by-simon-and-slikey-from-hypixel-studios/)

### Inferences
- Managed assemblies / JARs: full-power mods, runtime patching, mods written in the engine's own language with its own debugger. Costs are no sandbox (mods are arbitrary code) and coupling mods to runtime and engine internals. Native AOT builds of a C# engine would forfeit this.
- Embedded Lua: works from any of the native languages (C API), sandboxable, hot-reloadable, familiar to modders. Costs are a binding layer to maintain and a performance ceiling for heavy logic such as worldgen.
- WebAssembly: sandboxed and language-agnostic in principle, with good host libraries in Rust; Veloren's multi-year unfinished effort is the best evidence that it is substantial engine-side work. Usable from C#, C++ and Go hosts as well.
- Native plugins (DLLs): possible in C++/Rust/Zig/Odin but fragile (ABI, no sandbox); Rust has no stable ABI so native Rust mods effectively need a C interface.
- Data-driven content (JSON assets, as Vintage Story and Hytale do alongside code mods) is language-independent and covers a large share of modding demand regardless of engine language.

### Gaps
- No comparative source found on mod-API design effort across languages; the above trade-offs are assembled from individual project docs.
- Lua embedding libraries per language (sol2, mlua, MoonSharp/NLua, ziglua) and WASM hosts (wasmtime, wasmer) were not version-checked.
- Rust stable-ABI status and Native AOT plugin restrictions are background knowledge, not verified this session.

---

## Cross-language comparison for this user (synthesis of the sections above)

### Takeaway
No candidate wins every axis. On evidence, the realistic shortlist for a solo Windows developer new to systems programming is C++ (most learning material, most industry weight, build pain reduced but not gone), Rust (best tooling among native options, real iteration and churn costs), and C# (direct genre proof, easiest tooling and modding, thinner low-level bindings). Java is credible on evidence but offers this user little that C# does not. Zig and Odin are viable for people who accept pre-1.0 churn or a small ecosystem. Go fits only the server.

### Cited Findings
- Shipped or live voxel evidence by language: Java (Minecraft Java Edition on Java 25; Hytale server) — [NeoForge 26.1](https://neoforged.net/news/26.1release/), [Hytale support](https://support.hytale.com/hc/en-us/articles/45326769420827); C# (Vintage Story; Hytale client) — [OpenTK resources](https://opentk.net/resources.html), [Hytale official explainer](https://hytale.com/news/2024/6/summer-2024-technical-explainer-hytale-s-entity-component-system-oPwpCAMdI); C++ (Luanti) — [Luanti 5.17.0](https://blog.luanti.org/2026/08/21/5.17.0-released/); Rust (Veloren, open-source, ongoing) — [Veloren book](https://book.veloren.net/contributors/developers/codebase-structure.html); Zig (Cubyz, in development) — [Cubyz](https://github.com/PixelGuys/Cubyz); Go (Dragonfly server only) — [Dragonfly](https://pkg.go.dev/github.com/df-mc/dragonfly@v0.3.0); Odin (no voxel title on the official showcase) — [Odin games](https://odin-lang.org/games)
- Stability of the foundation in 2026: Zig broke core APIs in both 0.16 and 0.17 — [Zig 0.16 notes](https://ziglang.org/download/0.16.0/release-notes.html), [byteiota](https://byteiota.com/zig-0-17-upgrade-guide/); wgpu breaks every three months — [wgpu](https://sourceforge.net/projects/wgpu.mirror/files/v30.0.0/); Bevy needs a migration guide each release — [Bevy 0.20](https://bevy.org/news/bevy-0-20/); MSVC toolsets are ABI-compatible from 2015 through 2026 — [Microsoft Learn](https://learn.microsoft.com/cpp/porting/binary-compat-2015-2017); .NET 10 is LTS and .NET 11 STS — [.NET blog](https://devblogs.microsoft.com/dotnet/?p=61205)
- Developer sentiment: Rust was the most admired language (72%) and Zig fourth (64%) in the 2025 Stack Overflow survey; the 2026 survey (published 6 Oct 2026) reports Rust rising to 12th most used — [Stack Overflow Survey 2025](https://survey.stackoverflow.co/2025/technology/); [Stack Overflow blog 2026](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/)

### Inferences
- Build and dependency friction for a newcomer on Windows, least to most: C# (`dotnet` + NuGet) and Go, then Rust (Cargo) and Java (Gradle), then Odin (vendored libraries, nothing to manage), then Zig (`build.zig`, shifting APIs), then C++ (vcpkg + CMake presets: workable, most concepts to learn).
- Raw performance ceiling: C++, Rust, Zig and Odin are equivalent for practical purposes; C# with structs and spans is close for voxel workloads and is proven by Vintage Story; Java is proven but needs manual data-layout work until Valhalla; Go trails on the client because of cgo and limited SIMD/value-type ergonomics.
- Iteration speed, which the LogLog post argues matters most over years: C#, Java and Go compile fast and have mature hot reload or fast restart; Odin and Zig compile fast; C++ depends on project hygiene; Rust is the slowest of the group with active but unfinished remediation.
- Windows debugging and profiling: C++ and C# have first-party Visual Studio debuggers and profilers; Java has mature JVM tooling; Rust, Zig and Odin rely on PDB support in native debuggers with weaker type visualisation (background knowledge, not verified this session).
- Transferability of skills for someone "interested in C++ because of its dominance": only C++ transfers directly to industry engine work; Rust, Zig and Odin teach the same low-level concepts; C# transfers to Unity/Godot-C# ecosystems.

### Gaps
- No head-to-head benchmark of voxel meshing or chunk generation across these languages from a credible 2026 source was found.
- GDC State of the Industry 2026 and JetBrains ecosystem survey language figures were not retrieved.
- Windows debugger/profiler quality per language (Tracy, Superluminal, RenderDoc integration; Rust/Zig/Odin PDB quality) was not verified with sources.
- Audio and physics library ecosystems per language (miniaudio, FMOD, Jolt, Rapier, BepuPhysics) were not checked this session; a voxel game mostly needs custom AABB/voxel collision rather than a general physics engine, which reduces but does not remove this gap.
