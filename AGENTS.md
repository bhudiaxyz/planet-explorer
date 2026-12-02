# AGENTS

Instructions for coding agents working in this repository. Explicit user instructions take priority.

## Project facts

- First-person explorer on a procedurally generated polygonal planet: TypeScript, Vite, three.js, lil-gui for panels, nipplejs for touch. Package manager npm. `CONTRIBUTING.md` is the developer reference (conventions, architecture, every subsystem, tier tables); `README.md` is player-facing.
- Commands:
  - `npm run dev`: dev server at `http://localhost:5173/planet-explorer/` (`vite.config.ts`).
  - `npm run build`: `tsc --noEmit` type-check plus production bundle to `dist/`. This is the only type-check.
  - `npm run preview`: serves `dist/`.
  - `npm run test:tiers`: GPU tier classifier against real renderer strings (`scripts/gputier.test.mts`).
  - `npm run test:lakeclip`: river-into-lake clipping (`scripts/lakeclip.test.mts`).
  - Tests are plain `node:assert` scripts run with `--experimental-strip-types`; there is no test framework. Prettier config is in `.prettierrc` (4 spaces, width 120) but there is no format script; format only the files you touch.
- Layout (`src/`, details in CONTRIBUTING.md §1): `core/` settings `S` and constants `CFG`, noise, palettes, seed words, geometry math; `render/` GPU tier, shared uniforms, bakes, terrain and tree materials, post-processing, shadows; `world/` planet, chunks, rivers, trees, ground cover, landmarks, sky, weather, night, life, collision, spots; `player/` walk/drone/fly controller and touch input; `ui/` settings and Locations panels, planet map. `main.ts` is the entry point, startup sequence and frame loop.
- Read CONTRIBUTING.md §0 before changing code; every file assumes its conventions.
- **The world is a sphere.** Positions are a unit direction `d` plus a height; up is `d`, ground radius is `planet.radiusAt(d)`. There is no global up or heightmap. Ground lattices use the cube-face frame (`frame` / `basisFromCode` in `core/utilgeo.ts`, `basis()` in GLSL).
- **One terrain function.** `core/noise.ts` (CPU) and `render/terrain.ts` (GLSL) implement the same `e3()` with the same permutation table. Change both together or physics, collision and rivers drift from what is drawn.
- **Bake once, read every frame.** Anything that needs `e3()` is rendered once to a texture (`render/bake.ts`, `bakePoints()` for CPU queries). Per-frame shaders never evaluate the terrain noise.
- **Shared state** (CONTRIBUTING.md §0): `S` live settings, `CFG` engineering constants (`as const`, put new magic numbers here), `T` terrain uniforms, `U` per-frame uniforms. Materials share the same uniform objects, never copies; `ShaderPass` and `UniformsUtils.clone` copy and freeze them.
- **Shaders are injected into stock materials** with `onBeforeCompile`. Declare every GLSL identifier in that shader's own header, read `vColor` only inside `#ifdef USE_COLOR` (depth passes), keep backticks out of shader strings, and include every source switch in `customProgramCacheKey`.
- **GPU quality comes only from `render/gputier.ts`** (`high`, `medium`, `low`, plus `isTouchDevice`). New quality features are `#ifdef` defines enabled per tier, so lower tiers compile byte-identical shaders. Classifier changes need a case in `scripts/gputier.test.mts`. The tier table is CONTRIBUTING.md §3; update it with any gating change.
- **Generation is deterministic per seed word** (`?seed=`, CONTRIBUTING.md §12). Systems use separate RNG streams (for example `S.seed + 9999` in rivers) so adding a feature doesn't move existing output. Keep random draw order stable: append tree species to `SPECIES`, never insert (§13a).
- Startup order in `main.ts` is deliberate (CONTRIBUTING.md §2): bake precompile, terrain, rivers and spots in parallel, `compileAsync`, warm-up render, animation loop, then splash. Rebuilds are debounced and chained on one promise. Don't reorder without reading §2.
- How-tos: adding a plant kind (§13), adding a tree species (§13a).
- Debug: `?seed=` picks the world; `renderer.debug.checkShaderErrors` is on in dev only.
- Pushes to `main` deploy to GitHub Pages (`.github/workflows/deploy-pages.yml`, Node 24).

## Working

- Read the files the user names first, then expand only as far as needed (callers, consumers, the related test). Use `rg` and targeted globs; skip `node_modules`, `dist` and lockfiles.
- Make the smallest change that fully solves the task. No unrelated refactors, cleanup, dependency changes or formatting.
- Follow existing conventions and reuse existing helpers before adding new ones (`world/geoutil.ts` for procedural geometry, `core/utilgeo.ts` for sphere and lattice math, `Planet` terrain queries). Avoid abstractions for a single use.
- No new `any`, `@ts-ignore` or loosened compiler settings to make code compile. Use assertions only where the invariant is real.
- Code imported by the Node test scripts must not touch the DOM at module load and must avoid TypeScript-only runtime syntax (parameter properties, enums, namespaces) that type stripping can't run.
- Browser code: clean up listeners, timers and GPU resources (`geometry.dispose()`, materials, render targets) when their lifecycle ends; `planet.build()` frees only the materials it created. Avoid allocation and DOM queries in the frame loop.
- Guard `localStorage` / `sessionStorage` access if you add any; it throws in blocked or private modes.
- Insert names and labels with `textContent`, never raw HTML.
- Don't add, remove or upgrade dependencies unless the task needs it.
- Names, landmarks and art are original. Don't copy layouts, names or assets from existing games.

## Comments and docs

- Every source file opens with a JSDoc header: one-line summary, then Purpose, Operations, Usage, Important. Keep it accurate when the file changes.
- Inline comments explain non-obvious constraints, invariants and browser or GPU quirks, never what the code plainly does. No diary notes or instructions to agents in source.
- When a change invalidates documentation, update it in the same change: technical detail and tier tables in `CONTRIBUTING.md`, player-facing features and controls in `README.md`.

## Testing and verification

- Tier classification changes get a case in `scripts/gputier.test.mts`; new pure logic that can run under Node gets a small `scripts/*.test.mts` and an npm script. Keep tests deterministic. Never weaken an assert to make it pass.
- After a change, run `npm run build` and the relevant `npm run test:*`.
- `npm run build` can't see GLSL errors. For shader or visual changes, load the app on each affected tier and watch the console for `WebGLProgram` errors (a spoofed `WEBGL_debug_renderer_info` selects a tier; SwiftShader classifies as `low`). Check a desktop viewport and a touch phone in both orientations.
- If something can't be verified, say exactly what and why. Don't claim it works.

## Safety

- Preserve user changes unrelated to the task. Don't revert code because it differs from what you expected.
- Never commit, push, change branches, rewrite history or delete files unless asked. Pushing to `main` publishes the site.
- Don't bypass hooks or checks (`--no-verify`, disabled asserts).
- Never expose secrets. Browser-exposed env values are public.

## Reporting

- Be concise. Give the root cause first on failures, and state what was verified and what wasn't.
- Keep post-change summaries short (about five bullets). Reviews, plans and explanations the user asks for can be as long as they need.
