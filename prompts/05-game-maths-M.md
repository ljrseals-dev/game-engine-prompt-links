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
