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

## MCP server registry

- **Unreal MCP — editor control:** https://github.com/ChiR24/Unreal_mcp  
  Intended role: Unreal Editor integration and editor-side project control.
- **Map MCP — map server:** https://github.com/ljrseals-dev/Mcp-server  
  Intended role: Map and geospatial data services for terrain, roads, buildings, and spatial scene workflows.
- **Camera Prompts — shot/look prompts:** https://github.com/ljrseals-dev/camera-prompts  
  Intended role: Reusable camera-shot, composition, movement, and visual-look prompt specifications.
- **Brute Genius — exhaustive search:** https://github.com/ljrseals-dev/redesigned-fiesta  
  Intended role: Exhaustive candidate search and discovery for game-design and parameter-space exploration.

These are intended roles, not verified feature inventories. Keep server permissions narrow and preserve provenance when orchestrating them.
