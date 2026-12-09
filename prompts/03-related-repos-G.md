## Your related repos

| Repo | Role | Notes |
|---|---|---|
| [Fight-Game](https://github.com/ljrseals-dev/Fight-Game) | Engine (earlier snapshot) | README says Phase 2 done, Phases 3–5 pending; no `engine-sprites`. game-engine-docs is further along. License "TBD" vs MIT. |
| [The-City-of-the-Eye](https://github.com/ljrseals-dev/The-City-of-the-Eye) | Game built on Fight-Game + game-engine-docs + ParallaxForge-V2 | Has `narrative/`, `parallax/`, `game/systems/`, `engine-notes/INTEGRATION.md`. README says C++ systems are **stubs**. |
| [ParallaxForge-V2](https://github.com/ljrseals-dev/ParallaxForge-V2) | 7-layer parallax contracts | Referenced by City of the Eye (not yet reviewed). |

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

Order to run: **G01 → G02 → G09 → G03**, then G04–G08.

> Deep links inside City of the Eye assume the `main` branch and paths shown in its README; not individually verified.
