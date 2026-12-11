# Prompt Links — ljrseals-dev/game-engine-docs

Index of enhancement prompts for offline LLMs / coding agents. Each prompt links the files the agent must read first.

**Base URL:** `https://github.com/ljrseals-dev/game-engine-docs/blob/main/`

## Shared preamble (prepend to every prompt)
> Read [AGENTS.md](https://github.com/ljrseals-dev/game-engine-docs/blob/main/AGENTS.md), [ARCHITECTURE.md](https://github.com/ljrseals-dev/game-engine-docs/blob/main/docs/ARCHITECTURE.md), [HEURISTICS.md](https://github.com/ljrseals-dev/game-engine-docs/blob/main/docs/HEURISTICS.md), [IMPLEMENTATION_STATUS.md](https://github.com/ljrseals-dev/game-engine-docs/blob/main/docs/IMPLEMENTATION_STATUS.md), the target module's public headers, and its tests. C++20, right-handed Y-up, column-major, depth [0,1]. No stubs, no TODOs, no telemetry, no network calls, no new heavy dependencies. Report each change as written / built / tested / not run. Add tests for behavior, boundaries, malformed input, and failure paths. Update `llms.txt` and `IMPLEMENTATION_STATUS.md` if facts change.

---

| # | Prompt artifact | Module | Read first |
|---|---|---|---|
| P01 | Math hardening & SIMD-safe fallbacks | core | [math.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-core/include/engine/core/math.hpp) · [test_math.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/tests/test_math.cpp) |
| P02 | Allocator OOM/alignment edge cases | core | [allocator.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-core/include/engine/core/allocator.hpp) · [test_allocator.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/tests/test_allocator.cpp) |
| P03 | Job system determinism & shutdown | core | [job_system.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-core/include/engine/core/job_system.hpp) · [clock.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-core/include/engine/core/clock.hpp) |
| P04 | ECS stale-handle & generation tests | ecs | [entity.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-ecs/include/engine/ecs/entity.hpp) · [registry.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-ecs/include/engine/ecs/registry.hpp) · [test_ecs.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/tests/test_ecs.cpp) |
| P05 | Transform hierarchy propagation | ecs | [transform.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-ecs/include/engine/ecs/transform.hpp) |
| P06 | Second RHI backend design doc (no code until reviewed) | rhi | [rhi.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-rhi/include/engine/rhi/rhi.hpp) |
| P07 | Render-graph pass validation & cycle detection | renderer | [renderer.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-renderer/include/engine/renderer/renderer.hpp) |
| P08 | Narrow-phase collision (AABB→contact manifold) | physics | [physics.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-physics/include/engine/physics/physics.hpp) · [test_modules.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/tests/test_modules.cpp) |
| P09 | Mesh format fuzz/malformed-input tests | assets | [assets.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-assets/include/engine/assets/assets.hpp) |
| P10 | Editor undo/redo command stack | editor | [editor.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-editor/include/engine/editor/editor.hpp) |
| P11 | Sprite palette-cycle & Indexed4 bounds | sprites | [sprite.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-sprites/include/engine/sprites/sprite.hpp) · [test_sprites.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/tests/test_sprites.cpp) |
| P12 | Scene integration: make diagnostic CSV opt-in & local-only | samples | [scene_integration.cpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/samples/scene_integration.cpp) |
| P13 | CI: sanitizers (ASan/UBSan) preset | build | [CMakePresets.json](https://github.com/ljrseals-dev/game-engine-docs/blob/main/CMakePresets.json) · [engine-build.yml](https://github.com/ljrseals-dev/game-engine-docs/blob/main/.github/workflows/engine-build.yml) |
| P14 | Docs sync audit (llms.txt ↔ repo facts) | docs | [llms.txt](https://github.com/ljrseals-dev/game-engine-docs/blob/main/llms.txt) · [README.md](https://github.com/ljrseals-dev/game-engine-docs/blob/main/README.md) |

---

## Companion skill repo — MengTo/Skills

Repo: https://github.com/MengTo/Skills/tree/main/agent-skills/game-development

> ⚠️ These skills target **Three.js / web**. Use them as *design specs* to port into this C++20 engine — not as code to copy. Each port prompt = Shared preamble + "Read SKILL.md at <link>, extract the gameplay/data design, implement it engine-natively in <module> with tests. Ignore Three.js/WebGL/npm specifics."

### Featured (driving-town demo)
| # | Skill | Port target in engine |
|---|---|---|
| S01 | [build-japanese-driving-towns](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-japanese-driving-towns) | ECS scene layout + physics AABB for buildings/roads; samples/ town scene |
| S02 | [build-custom-car-garages](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-custom-car-garages) | editor state model: paint/wheel/suspension config + undo (pairs with P10) |
| S03 | [animate-chrome-wordmarks](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/animate-chrome-wordmarks) | renderer pass spec (shader design doc until a real RHI backend exists — see P06) |

### Other good fits
| # | Skill | Port target |
|---|---|---|
| S04 | [model-procedural-3d-cars](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/model-procedural-3d-cars) | assets: procedural mesh → versioned binary mesh |
| S05 | [build-game-camera-controls](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-game-camera-controls) | ecs/transform: chase camera (Y-up, column-major) |
| S06 | [build-game-map-editor](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-game-map-editor) | editor state layer |
| S07 | [build-game-inventory](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-game-inventory) | new ECS components + tests |
| S08 | [tune-enemy-ai](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/tune-enemy-ai) · [build-threejs-enemy-systems](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-threejs-enemy-systems) | ECS systems driven by job_system |
| S09 | [design-action-combat](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/design-action-combat) · [design-game-encounters](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/design-game-encounters) | design docs → ECS data |
| S10 | [author-game-levels](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/author-game-levels) | assets/editor level format |
| S11 | [texture-3d-game-landscapes](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/texture-3d-game-landscapes) | sprites CPU compositing / palette |
| S12 | [create-game-vfx](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/create-game-vfx) | renderer graph passes |
| S13 | [build-game-audio-feedback](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-game-audio-feedback) · [author-game-foley](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/author-game-foley) | design only — no audio module yet |
| S14 | [optimize-threejs-games](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/optimize-threejs-games) | principles → allocator/job_system perf tests |
| S15 | [test-playable-web-games](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/test-playable-web-games) | ideas for headless scene tests (samples/) |

**Skip / adapt carefully:** `ship-web-games`, `build-mobile-threejs-games` (web-only), and any skill that pulls analytics/telemetry or network services — conflicts with the offline, no-telemetry rule.

---

## Your related repos

| Repo | Role | Notes |
|---|---|---|
| [Fight-Game](https://github.com/ljrseals-dev/Fight-Game) | Engine (earlier snapshot) | README says Phase 2 done, Phases 3–5 pending; no `engine-sprites`. game-engine-docs is further along. License "TBD" vs MIT. |
| [The-City-of-the-Eye](https://github.com/ljrseals-dev/The-City-of-the-Eye) | Game built on Fight-Game + game-engine-docs + ParallaxForge-V2 | Has `narrative/`, `parallax/`, `game/systems/`, `engine-notes/INTEGRATION.md`. README says C++ systems are **stubs**. |
| [ParallaxForge-V2](https://github.com/ljrseals-dev/ParallaxForge-V2) | 7-layer parallax contracts | Referenced by City of the Eye (not yet reviewed). |
| [engine-cinema](https://github.com/ljrseals-dev/engine-cinema) | Cinematic rendering workspace | Standalone C++20/CMake engine workspace; includes a nine-stage CPU Modern Cinema pipeline and procedural plates. Headless/reference output only; no GPU shader backend or native presentation. Treat as a candidate source/reference module, not a drop-in replacement for the canonical engine. |

### Prompts
| # | Prompt | Read first |
|---|---|---|
| G01 | **Sync engines:** diff Fight-Game vs game-engine-docs; list which is canonical; point City's submodule at the canonical one | [Fight-Game README](https://github.com/ljrseals-dev/Fight-Game/blob/main/README.md) · [docs IMPLEMENTATION_STATUS](https://github.com/ljrseals-dev/game-engine-docs/blob/main/docs/IMPLEMENTATION_STATUS.md) |
| G02 | **Resolve license:** pick one license for Fight-Game to match game-engine-docs (MIT) so City's "follows upstream" clause is valid | both LICENSE files |
| G03 | **Replace stubs:** implement each `game/systems/` stub one at a time with tests (no-stubs rule) | [game/](https://github.com/ljrseals-dev/The-City-of-the-Eye/tree/main/game) · [INTEGRATION.md](https://github.com/ljrseals-dev/The-City-of-the-Eye/blob/main/engine-notes/INTEGRATION.md) |
| G04 | **ReciprocalDamage system:** ECS component + system where each calibration damages host and player asymmetrically; deterministic tests | [narrative/](https://github.com/ljrseals-dev/The-City-of-the-Eye/tree/main/narrative) + S09 combat skills |
| G05 | **Six world modules → levels:** turn `game/modules/` tiles into versioned level assets + headless load test | [parallax/MODULES.md](https://github.com/ljrseals-dev/The-City-of-the-Eye/blob/main/parallax/MODULES.md) + S10 |
| G06 | **7-layer parallax on sprites:** map LAYERS.md onto engine-sprites CPU compositing | [parallax/LAYERS.md](https://github.com/ljrseals-dev/The-City-of-the-Eye/blob/main/parallax/LAYERS.md) · [sprite.hpp](https://github.com/ljrseals-dev/game-engine-docs/blob/main/engine-sprites/include/engine/sprites/sprite.hpp) |
| G07 | **Enemies from narrative:** convert `narrative/enemies/` into ECS data + AI behavior | [narrative/](https://github.com/ljrseals-dev/The-City-of-the-Eye/tree/main/narrative) + S08 |
| G08 | **Tone-contract lint:** check content against the locked tone list (cold · clinical · oddly vibrant; banned: sentimental warmth, pure nostalgia, costless triumph) | [README](https://github.com/ljrseals-dev/The-City-of-the-Eye/blob/main/README.md) |
| G09 | **Add llms.txt + AGENTS.md** to City of the Eye with read order and the same hardening rules | game-engine-docs [llms.txt](https://github.com/ljrseals-dev/game-engine-docs/blob/main/llms.txt) |
| G14 | **Engine Cinema integration audit:** compare module ownership, public APIs, CMake targets, image/buffer formats, stage order, coordinate/depth conventions, dependencies, and tests against the canonical engine; propose a narrow adapter plan. No code copy, submodule, or merge until the comparison is reviewed. | [AGENTS.md](https://github.com/ljrseals-dev/engine-cinema/blob/main/AGENTS.md) · [ARCHITECTURE.md](https://github.com/ljrseals-dev/engine-cinema/blob/main/docs/ARCHITECTURE.md) · [IMPLEMENTATION_STATUS.md](https://github.com/ljrseals-dev/engine-cinema/blob/main/docs/IMPLEMENTATION_STATUS.md) · [CINEMA.md](https://github.com/ljrseals-dev/engine-cinema/blob/main/docs/CINEMA.md) · [cinema.hpp](https://github.com/ljrseals-dev/engine-cinema/blob/main/engine-cinema/include/engine/cinema/cinema.hpp) · [test_cinema.cpp](https://github.com/ljrseals-dev/engine-cinema/blob/main/tests/test_cinema.cpp) |

Order to run: **G01 → G02 → G09 → G03**, then G04–G08.

> Deep links inside City of the Eye assume the `main` branch and paths shown in its README; not individually verified.

---

## More links

### ParallaxForge-V2 (verified)
Offline C++23 parallax painter — 7 planes in 2D + ray-marched 3D, no network, no third-party libs. Has `include/parallaxforge`, `prompts/`, `godot/` (shader not yet run), `docs/FORMULA_REFERENCE.md`.

| # | Prompt | Link |
|---|---|---|
| G10 | Wrap ParallaxForge's 7-plane output as an engine-sprites layer source for City of the Eye | [repo](https://github.com/ljrseals-dev/ParallaxForge-V2) · [include/](https://github.com/ljrseals-dev/ParallaxForge-V2/tree/main/include/parallaxforge) |
| G11 | C++23 (PF) vs C++20 (engine) — isolate PF behind a C++20-clean header or bump engine standard (decide in ARCHITECTURE.md) | [CMakeLists.txt](https://github.com/ljrseals-dev/ParallaxForge-V2/blob/main/CMakeLists.txt) |
| G12 | Verify the two formula corrections with tests | [FORMULA_REFERENCE.md](https://github.com/ljrseals-dev/ParallaxForge-V2/blob/main/docs/FORMULA_REFERENCE.md) |
| G13 | Reuse PF `prompts/` style for City of the Eye mood presets (cold/clinical palettes) | [prompts/](https://github.com/ljrseals-dev/ParallaxForge-V2/tree/main/prompts) |

### MengTo/Skills — game-combat (fits Fight-Game / City of the Eye)
| # | Skill | Port target |
|---|---|---|
| S16 | [game-dev-combat-animation](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/game-dev-combat-animation) | ECS anim state + hit frames |
| S17 | [game-dev-combat-skill-polish](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/game-dev-combat-skill-polish) | hitstop, feedback timing |
| S18 | [build-elemental-spells](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/build-elemental-spells) | Calibration Lance abilities |
| S19 | [lightning-energy-skill-vfx](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/lightning-energy-skill-vfx) · [ice-frost-skill-vfx](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/ice-frost-skill-vfx) · [fire-smoke-skill-vfx](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/fire-smoke-skill-vfx) · [water-crystal-skill-vfx](https://github.com/MengTo/Skills/tree/main/agent-skills/game-combat/water-crystal-skill-vfx) | renderer VFX pass specs |

### MengTo/Skills — 3d (world & look)
| # | Skill | Port target |
|---|---|---|
| S20 | [endless-riding-parallax](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/endless-riding-parallax) | City's 6 endless modules + ParallaxForge |
| S21 | [3d-modular-buildings](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/3d-modular-buildings) | SoC-city districts as asset kits |
| S22 | [rig-modular-characters](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/rig-modular-characters) | Calibrator / enemies |
| S23 | [control-camera-lenses](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/control-camera-lenses) | "Eye" optical theme, lens/FOV |
| S24 | [3d-sky-background](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/3d-sky-background) · [3d-sky-rays](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/3d-sky-rays) | far parallax planes |
| S25 | [3d-metal-material](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/3d-metal-material) | cold chrome city surfaces |
| S26 | [hover-particle-dissolve](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/hover-particle-dissolve) | calibration / damage effect |
| S27 | [3d-construction-sequence](https://github.com/MengTo/Skills/tree/main/agent-skills/3d/3d-construction-sequence) | city "rewrite" on calibration |

### MengTo/Skills — procedural-film (cutscenes)
| # | Skill | Port target |
|---|---|---|
| S28 | [direct-procedural-short-films](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/direct-procedural-short-films) | chapter intros |
| S29 | [design-motion-for-shot-transitions](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/design-motion-for-shot-transitions) | scene transitions |
| S30 | [render-eyewear-and-lens-distortion](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/render-eyewear-and-lens-distortion) | Eye-of-Horus lens post-FX |
| S31 | [design-spatial-ar-readouts](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/design-spatial-ar-readouts) | clinical calibration HUD (+ [design-glass-game-hud](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/design-glass-game-hud)) |

Other MengTo folders to browse: [ui](https://github.com/MengTo/Skills/tree/main/agent-skills/ui) · [illustration](https://github.com/MengTo/Skills/tree/main/agent-skills/illustration) · [media](https://github.com/MengTo/Skills/tree/main/agent-skills/media) · [workflow](https://github.com/MengTo/Skills/tree/main/agent-skills/workflow)

---

## game-maths — Pixel Transformers (verified)

[ljrseals-dev/game-maths](https://github.com/ljrseals-dev/game-maths) · MIT · C++17 paper-with-code: reachability-preserving level operators, Brute Genius symbolic search, camera-envelope calculus.
Key files: [paper](https://github.com/ljrseals-dev/game-maths/blob/main/paper/pixel_transformers.md) · [header](https://github.com/ljrseals-dev/game-maths/blob/main/include/pixel_transformers.hpp) · [src/](https://github.com/ljrseals-dev/game-maths/tree/main/src) · [interface_notes.md](https://github.com/ljrseals-dev/game-maths/blob/main/docs/interface_notes.md)
Upstream substrates it names: Offline-World-Builder, Brute_genius_plan, [5-Senses](https://github.com/ljrseals-dev/5-Senses).

| # | Prompt | Port target |
|---|---|---|
| M01 | **Reachability → physics:** port `reachability.cpp` (gravity + variable jump) into engine-physics as a query API; property tests that every certified level stays solvable | engine-physics + S10 levels |
| M02 | **Certified level operators:** structural transformers carry a solvability certificate; reject any edit that breaks it | City's 6 modules (G05) · editor (P10) |
| M03 | **Threat budget:** decorative transformers (enemies/hazards) must keep P(path) ≥ P_min; deterministic Monte-Carlo test | enemies (G07, S08) |
| M04 | **Camera envelope:** port `camera_envelope.cpp`; reject camera laws that let reachable states leave the frustum (Y-up, depth [0,1]) | camera (S05, S23) |
| M05 | **Extend to 3D:** implement the paper's line-of-sight + NDC constraints (repo ships 2D only) | renderer/ecs transform |
| M06 | **Brute Genius skeleton → real:** replace symbolic-search skeleton with fixed-seed, bounded search + tests (no-stubs rule) | engine-core job_system |
| M07 | **Standard alignment:** C++17 (maths) vs C++20 (engine) vs C++23 (ParallaxForge) — pick a policy | ARCHITECTURE.md (with G11) |
| M08 | **Claims audit:** check each paper claim vs code; tag written/built/tested/not run | paper + src |

Fight-Game's About text says "Demo to Game Maths" — G01 should decide if game-maths is a module, a submodule, or stays separate.

---

## Prompt bodies

**P01** — Audit `math.hpp` for NaN/denormal handling, near-zero normalize, and inverse of singular matrices. Add explicit failure returns and tests. Keep column-major.

**P02** — Add tests for zero-size, max-alignment, exhaustion, and double-free detection. Make failure paths deterministic.

**P03** — Ensure jobs finish or cancel cleanly on shutdown; add a fixed-seed determinism test and a clock monotonicity test.

**P04** — Verify destroyed-entity handles are rejected after slot reuse; test generation wraparound.

**P05** — Implement parent/child world-matrix propagation with cycle rejection and dirty flags; test 3-level hierarchy.

**P06** — Write `docs/RHI_BACKEND_PROPOSAL.md` comparing Vulkan vs. software rasterizer: license, dependency weight, test strategy against Null RHI. No implementation.

**P07** — Reject cyclic or dangling-resource pass graphs at compile time of the graph; add failure-path tests.

**P08** — Add SAT-based box contact generation feeding the existing broad-phase; tests for touching, separated, and deep overlap.

**P09** — Add truncated/oversized/bad-version/bad-checksum mesh inputs; every one must fail safely without UB.

**P10** — Add a bounded command stack (do/undo/redo) to the editor state model; test redo invalidation after new edits.

**P11** — Test out-of-range palette indices, cycle wraparound, and zero-size sprites.

**P12** — Gate CSV diagnostics behind an explicit flag, default off, write locally only, no identifiers.

**P13** — Add `asan` / `ubsan` presets and a CI job; document in `BUILD_CONFIGURATION.md`.

**P14** — Diff every claim in `llms.txt` and `README.md` against code/tests; list mismatches and fix docs only.

**G14** — Audit `engine-cinema` as a candidate cinematic subsystem for the canonical engine. Compare APIs, ownership, build graph, pixel formats, stage contracts, coordinate/depth conventions, dependency provenance, and tests. Produce an integration design and explicit incompatibility list; do not copy code, add a submodule, or merge repositories before review.


---

## MCP server registry

Specialized services for the game-engine workflow. Repository links identify the projects; the one-line purposes below describe their intended roles and are not a claim that every listed capability has been independently verified.

| Server | Repository | Intended responsibility |
|---|---|---|
| Unreal MCP — editor control | [ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) | Unreal Editor integration and editor-side project control |
| Map MCP — map server | [ljrseals-dev/Mcp-server](https://github.com/ljrseals-dev/Mcp-server) | Map and geospatial data services for terrain, roads, buildings, and spatial scene workflows |
| Camera Prompts — shot/look prompts | [ljrseals-dev/camera-prompts](https://github.com/ljrseals-dev/camera-prompts) | Reusable camera-shot, composition, movement, and visual-look prompt specifications |
| Brute Genius — exhaustive search | [ljrseals-dev/redesigned-fiesta](https://github.com/ljrseals-dev/redesigned-fiesta) | Exhaustive candidate search and discovery for game-design and parameter-space exploration |

Keep responsibilities separated. Orchestration should use explicit per-server permissions, preserve source provenance, and avoid granting editor or filesystem write access to services that only need to search or provide prompts.
