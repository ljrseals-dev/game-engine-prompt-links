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
