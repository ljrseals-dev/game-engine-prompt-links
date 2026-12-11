# game-engine-prompt-links

Prompt index + link hub for the ljrseals-dev game stack:
game-engine-docs · Fight-Game · The-City-of-the-Eye · ParallaxForge-V2 · game-maths, plus companion design skills from MengTo/Skills.

- Full index: [PROMPT_LINKS.md](PROMPT_LINKS.md)
- One file per section: [prompts/](prompts/)
- Agent read order: [llms.txt](llms.txt) · rules: [AGENTS.md](AGENTS.md)

Prompt IDs: P = engine, S = MengTo skills (port as design specs), G = City of the Eye / Fight-Game / ParallaxForge, M = game-maths.

Suggested order: G01 → G02 → G09 → G03 → M07 → rest.

## MCP server registry

Specialized services for the game-engine workflow. Repository links identify the projects; the one-line purposes below describe their intended roles and are not a claim that every listed capability has been independently verified.

- **Unreal MCP — editor control:** [ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) — Unreal Editor integration and editor-side project control.
- **Map MCP — map server:** [ljrseals-dev/Mcp-server](https://github.com/ljrseals-dev/Mcp-server) — map and geospatial data services for terrain, roads, buildings, and spatial scene workflows.
- **Camera Prompts — shot/look prompts:** [ljrseals-dev/camera-prompts](https://github.com/ljrseals-dev/camera-prompts) — reusable camera-shot, composition, movement, and visual-look prompt specifications.
- **Brute Genius — exhaustive search:** [ljrseals-dev/redesigned-fiesta](https://github.com/ljrseals-dev/redesigned-fiesta) — exhaustive candidate search and discovery for game-design and parameter-space exploration.

Keep these responsibilities separated. Orchestration should use explicit per-server permissions, preserve source provenance, and avoid granting editor or filesystem write access to services that only need to search or provide prompts.

Docs only. No code, no telemetry, no network calls.
