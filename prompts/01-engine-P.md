# Engine prompts (P01-P14)

Repo: https://github.com/ljrseals-dev/game-engine-docs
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
