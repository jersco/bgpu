# Wiring `bgpu` into Vein, Life, Osmosis + Zero-Python/JS/WGSL Migration Plan

**Audience:** implementation agents working on `vein/`, `life/`, `osmosis/`, and `protect-the-blood/`.
**Source of truth for the engine layer:** `bgpu/` (single pure-Blood package, `caps: []`, 13 batches, 292/292 tests, validated by `xcrun metal`, `glslangValidator`, `spirv-val`).
**Scope rule:** keep every core package pure Blood with zero external runtime tools. Runtime browser JS shims (e.g. Vein's WebGL2/WebGPU host files) are unavoidable for WASM and are **not** what this migration removes; this plan removes **build-time** `bnaga`, `glslc`, Python, Node art tools, C helpers and `.wgsl` sources.

---

## Part 1 — Natural Seams & Wiring Plan

### 1. Architecture at a glance

```text
                      ┌─────────────────────────────────────┐
                      │        protect-the-blood (game)     │
                      │  realm, realm.show, realm.scene     │
                      └───────┬──────────────┬──────────────┘
                              │              │
                ┌─────────────▼───┐   ┌──────▼──────────┐
                │  life           │   │  osmosis        │
                │  world + draw   │   │  pure physics   │
                │  Show → ui.Door │   │  no deps, no UI │
                └───────┬─────────┘   └──────┬──────────┘
                        │                    │ (adapter only at consumer)
                ┌───────▼────────────────────▼──────────┐
                │  vein  (ui, door, painters, cli)      │
                │  View.door ─► ui.Shader ─► platforms  │
                └───────┬───────────────────────────────┘
                        │ depends on (build + runtime)
                ┌───────▼───────────────────────────────┐
                │  bgpu  (single pure-Blood pkg)   │
                │  dsl │ anim │ scene3d │ graph │ mesh  │
                │  ir │ front │ check │ emit │ api      │
                │  shaders │ host (Vein Door adapter)   │
                └───────────────────────────────────────┘
```

**Dependency direction (never inverted):**
- `bgpu` → std only (`caps: []`). It **never** imports `vein`, `life`, `osmosis`, or `protect-the-blood`.
- `vein` (cli + ui) → `bgpu` (for compiling shaders, `HostAbi.vein_door()`, later `bgpu.Mat4`/`render_graph` types in `ui`).
- `life` → `ui`, `motion`, `abi`, **`bgpu`** (`gpu` DSL for its shaders, `anim` for gait/crowds, `scene3d`/`mesh`/`graph`/`shaders` for 3D mode).
- `osmosis` → **nothing** (keep zero deps pure simulation). Rendering adapters live in the consumer (`life` or game), never inside `osmosis`.
- `protect-the-blood` → `life`, `osmosis` (through its show adapter), `vein`, `bgpu`.

---

### 2. Vein — two seams

#### Seam V1: Shader build seam (`vein/cli/shaders.blood`, `parts.blood`, `session.blood`, `vein` script)
**Today:** `vein shaders` finds `.wgsl`/`.part.wgsl`, joins `#include`, spawns downloaded `bnaga`, string-rewrites block/slot names, writes `shaders.gen.blood` (`NAME_shader() -> ui.Shader`), plus `get-bnaga` in `vein` and CI cache steps.

**Target:** `vein shaders` calls `bgpu` in-process:
- Replace `translator()`/`Turn.out()`/`bnaga` spawn with:
  ```blood
  let files: Vec<bgpu.shader_front.SourceFile> = ... // prelude + part + shader files
  let (bundle, diags) = bgpu.compile_vein_door(files)   // HostAbi.vein_door() inside
  ```
- Keep `ui.Shader { id, record, shape, code }` **byte-compatible** in Phase 1:
  - `code` stays `record/shape/field/shape_field` + `--- vertex` (GLSL ES 300) + `--- fragment` + `--- metal` (MSL), FNV-1a `id`.
  - `model = HostAbi.vein_door()` already produces `door_vs/fs`, `numbers_vs/fs`, `picture<n>_vs/fs`, `gl_Position.z = 2.0*z - w`, Metal slots `buffer(2/3)`, `sampler(0/1)`, `texture(n)`, layout header + `\n` separator.
- **Shader file discovery:** stop scanning `.wgsl`; scan shader-tagged Blood files. Recommended convention: normal `.blood` modules in a package whose files carry `/// @vertex` / `/// @fragment` / `/// @compute` doc pragmas (front parser already ignores `test "..."` blocks and doc-pragmas are exact-token). `shader_folders` detects folders containing such files; helper/part files (no entry pragma) are included by reference (`bgpu`/`bgpu.front.parse_and_lower` resolves modules by namespace/package, not `#include` text). `shaders/common.blood` in `bgpu` is an example of a helper-only module.
- **Dev loop:** `vein/cli/watch.blood` + `cli/session.blood` + `cli/dev.blood`:
  - Watch shader-tagged `.blood` files and run `Session.shaders()` on save.
  - Prevent `swaps()` from hot-swapping shader entry files independently of `shaders.gen.blood` regeneration.
- **Diagnostics:** `bgpu` already emits `file:line:col` + source line; `vein` prints them directly (delete `shader_words`/`placed` remapping).
- **Cleanup:** delete `bnaga` download/build from `vein` (`get-bnaga`, `bnagaversion`), `cli/main.blood` help text, `.github/workflows/check.yml` `bnaga-*` cache/steps, `pkg/THIRD-PARTY-NOTICES.md` bgpu entry, `docs/design/door.md` bnaga notes.
- **Gate:** `vein test cli`, `sh scripts/test/door-test.sh web mac sim` (26-row pixel parity ≤10/255), `scripts/test/door/proof/` ported to pure-Blood shaders, zero `bnaga` references in repo/CI.

#### Seam V2: Render API seam (`vein/pkg/ui/ext/door.blood`, `door_engine.blood`, `pkg/gpu/`, platform painters)
**Phase A (no painter change):**
- `ui.Door`, `ui.Draw`, `View.door`, `ui.Shader` stay exactly as today. `bgpu`'s `compile_vein_door` replaces `bnaga` behind them.

**Phase B (multi-pass, offscreen targets, shadow maps, compute):**
Add a generic pass/target model to `ui` while keeping `ui.Door { draws, ... }` as sugar for one default pass:
- New value/kept types in `pkg/ui/ext/door.blood` + `door_engine.blood`:
  - `ui.Shader` optional binary/text stages: `spirv_vertex/fragment/compute: Vec<u32>`, `hlsl_vertex/fragment/compute: str`, `wgsl: str`, and `compute` entry points.
  - `ui.Target` (`wide, high, format: Rgba8|Rgba16F|R16F|R32F|Depth32F|Depth24, samples, external`), `ui.Buffer` (persistent storage/vertex/index/indirect bytes, kept via `ui.Kept`-like handles), `ui.Pass` (`Render { colors, depth, load/store/clear }`, `Compute { workgroup, storage binds }`, `Copy`), `ui.Door { passes: Vec<ui.Pass>, ... }`.
- **`bgpu.graph` is the planner:** build `bgpu.graph.RenderGraph` from `ui.Pass` list; `bgpu.graph.compile(g)` produces `order`, `culled`, `transitions`, `allocations`, `diagnostics`; Vein's `door_engine` forwards the compiled plan through new `door()` op codes to painters.
- Extend `pkg/gpu` (`Gpu` service + `Gpu.Sim`) for the new needs: depth attachment & MRT in `begin_render`, comparison sampler, `draw_indirect`/`dispatch_indirect`, storage access kind (`Uniform/StorageRead/StorageWrite`), texture arrays/layers, `Depth24Plus`/`Depth32Float`, viewport. Implement a `bgpu.graph.Driver` adapter over `Gpu` (or directly over each painter) and verify with `DriverSim`.
- **Backends:**
  - macOS/iOS: extend `metal_door.inc` (or new pure-Blood Metal driver via `pkg/objc`) with `MTLComputeCommandEncoder`, depth-only render passes, MRT, `MTLBuffer` storage, `MTLTexture` targets, `sampler_compare`.
  - Android: GLES 3.0 → GLES 3.1 context for compute/SSBO (`#version 310 es`) or Vulkan door using `bgpu` SPIR-V.
  - Web: keep WebGL2 path (fragment-pass fallback for clustered lighting, shadow-map via FBO); add WebGPU painter using WGSL for compute/SSBO.
  - **Linux & Windows (new):** Vulkan backend consuming `bgpu` binary SPIR-V 1.3 on both (one backend covers both OSes; `caps.reverse_z` = true, `Y-flip` handled in Vulkan projection/viewport per `bgpu.scene3d.DepthMode.ReverseZ`), plus optional D3D12 backend consuming `bgpu` HLSL SM 6.0. Expose `metal/vulkan/d3d12/webgl2/webgpu` as capability flags on `ui.quality`/`pkg/gpu`.
- **Order of landing:** shadow-map depth-only render pass first (works on all 3 current painters including WebGL2), then compute + storage (Metal + Vulkan + GLES 3.1), then WebGPU painter.

---

### 3. Life — two seams (keep `ui.Door` first, add 3D path second)

#### Seam L1: Shader + ABI seam (replace `.wgsl`, `numbers.part.wgsl`, `records.part.wgsl`)
**Today:** `life/` has 33 `.wgsl`/`.part.wgsl` files (5,302 lines), `shaders.gen.blood` with 15 entry shaders (`air`, `chunks`, `chunks_shade`, `clouds`, `flames`, `flares`, `fore`, `mixed`, `shade`, `shapes`, `shapes_cut`, `solids`, `sprites`, `surface`, `veil`, plus `example/hero`, `sheep`, `sheep_shadow`). `numbers.blood`/`records.blood` are the source of truth for ABI structs and generate `.wgsl` declarations; `numbers_tests.blood`/`records_tests.blood` keep them fresh.

**Target:**
- Add `Dep { name: "bgpu" }` to `life/package.blood`.
- Move every `.wgsl` to Blood shader modules in `life/` (e.g. `life/shader/air.blood`, `life/shader/light.blood`, `life/shader/lamps.blood`, `life/shader/bones.blood`, `life/shader/earth.blood`, etc., namespaces `life.shader.*` or `life.shaders.*`):
  - Shared modules replace `#include`: `light`, `lamps`, `bones`, `earth`, `crop`, `chunk`, `drift`, `blaze`, `spells`, `crisp`, `leaves`, `numbers`, `records`.
  - Entry shaders carry `/// @vertex` / `/// @fragment`; helpers are plain Blood functions with `bgpu.*` types.
- **ABI single source of truth:** delete `life.numbers_part()`/`life.records_part()` WGSL string emitters and replace with shared Blood shader structs (or `bgpu` `compute_layout`/`reflect` assertions) verifying:
  - `Life` `LandNumbers` = 4,032 B / `Lit` = 3,632 B / `Hour` 96 B / `GroundNumbers` offsets, `Figure`, `Flare`, `Chunk`, `Solid`, `Standing`, `Sprite`, `Piece`, `Flame`, etc. match `bgpu`'s `compute_layout(Std140)` / `Packed` results.
  - CPU record packing (`life.Record.put`, `life.told`) stays in `records.blood`/`numbers.blood`; add compile-time `assert`/test comparing packed bytes with `bgpu.shader_check.compute_layout` offsets.
- `life/shaders.gen.blood` is regenerated by `vein shaders` from the pure-Blood shaders (same `life.air_shader() -> ui.Shader` names, zero call-site changes in `life/land.blood`).
- Delete `.wgsl`/`.part.wgsl` after parity passes.
- **Gate:** `vein test life`; visual parity harness on Mac/Web (render sample land + `stills` before/after with pixel tolerance; `numbers_tests`/`records_tests` converted to `compute_layout` checks; `shaders.gen.blood` reproducible deterministically).
- **Same for game `scene/`:** port `protect-the-blood/scene/*.wgsl` (11 files, 1,874 lines: `figures`, `figures_cut`, `folk`, `folk_shadow`, `life`, `life_shadow`, `minimap`, `records.part`, `figures.part`, `folk.part`, `life.part`) to `scene/shader/*.blood`; delete `scene/*.wgsl` and `scene/records.blood`'s `records_part()` WGSL emitter.

#### Seam L2: 3D render + anim + mesh seam (new `life` path, optional on top of legacy `ui.Door`)
- **Legacy isometric path stays** (best for phones/web town scale). Add a sibling `life` 3D module (`life/view3d.blood` or `life3d/` package) built only on `bgpu`:
  - `life.Show` / world tiles → `bgpu.scene3d.Scene` nodes (`Transform3D`, `Aabb`) → `bgpu.scene3d.Camera3D` (perspective/orthographic; `OrbitCam` mirrors `ui.Zoom` pan/pinch/tilt) → `bgpu.scene3d.Frustum` visibility/`Ray` picking (replaces 2D tap math when in 3D mode).
  - Terrain: `life.Relief` / height fields → `bgpu.mesh.heightfield_mesh` (or `grid_mesh`).
  - Props/buildings/units: `bgpu.mesh.box_mesh`/`lathe_mesh`/`sphere_mesh`/`cylinder_mesh` or `.glb` loaded via `bgpu.mesh.load_glb`; `bgpu.mesh.pack_static`/`pack_skinned` into `ui.Kept`.
  - Frame graph via `bgpu.graph` + `bgpu/shaders`:
    1. `ShadowDepth` pass (depth-only 2048² `Depth32F`, sun `light_view_proj`).
    2. Main `Render` HDR (`Rgba16F` + `Depth32F`, reverse-Z on Metal/Vulkan; `ZeroToOne`/`NegOneToOne` on GL) using `pbr_lit.blood`.
    3. Optional `Compute` clustered lighting (`Storage<Lamp>` from `life.Lamps`, no 40-lamp cap).
    4. `TonemapPost` (AgX/ACES + exposure + vignette) → `Present`.
    5. `skybox.blood` background.
  - `life.Lamps`/`life.Sky`/`life.Fog` map to `FrameUbo` (`view_proj`, `light_view_proj`, `sun_dir`, `sun_color`, `fog_color`, `fog_density`, `time`) + `SurfaceFxUniform` (driven by `bgpu.anim.Machine<MaterialState, bgpu.anim.SurfaceFx>`).
  - **Crowds/gait:** `life.Gait`/`life.Crowd` adopt `bgpu.anim`:
    - Locomotion = `BlendSpace1D` (idle↔walk↔run by speed) with `BonePose`;
    - `Machine<Act, AnimPose>` for birth/swing/hit/fall/carry with cues → `life.Notice` / Sinew sounds;
    - `Inertializer` for turning/stopping; `PackedAnim` record for GPU crowd blending (replaces magic pose numbers in `figures.part`/`folk.part`).
    - `bgpu.anim.BonePose` ↔ `bgpu.BonePalette` via `bgpu.scene3d.Quat.from_bone_vec4` + `bgpu.scene3d.Mat4.to_gpu` → `skinned_pbr.blood`.
  - `life` `pkg` dep additions: `bgpu`, `abi` (already), `motion` (already), `ui` (already). `life` does not depend on `osmosis`.

---

### 4. Osmosis — zero-coupling seam (adapter lives in `life` or the game)

`osmosis` is pure physics with **no dependencies and no UI/GPU types** (`package.blood` unchanged, keep `caps: []`). Do **not** make `osmosis` depend on `bgpu`; put a thin value-only adapter at the consumer seam, e.g. `protect-the-blood/show/physics_bridge.blood` or `life/osmosis_bridge.blood` (depends on `osmosis` + `bgpu`):

| Osmosis value | Adapter destination | `bgpu` consumer |
|---|---|---|
| `osmosis.Piece { at, turn, half, kind, material, fade, number }` | `bgpu.scene3d.Transform3D` (`translation = Vec3(at)`, `rotation = Quat(turn)`, `scale = 2*half`) → `bgpu.scene3d.Mat4` | `render_graph` instance/vertex buffer → `bgpu.mesh.box_mesh` + `pbr_lit` (per-`kind` mesh/material) |
| `osmosis.Hit { at, speed, mass }` | `anim` cue / `SurfaceFx` trigger (`scorch`/`dust`/`blood`/`break`) + `scene3d.Particle`-like burst | `bgpu.anim.Machine<Damage, SurfaceFx>` → `SurfaceFxUniform`; `bgpu` shader dissolve/discard |
| `osmosis.Kind` + `Material (.Stone/.Wood/.Own)` | `bgpu.mesh.PbrMaterial` + `bgpu.scene3d.Aabb` | `pbr_lit` + `shadow_depth` caster; `bgpu.scene3d.Frustum.intersects_aabb` culling |
| `osmosis.Doll` + `Make` + `Stick` | stick endpoints → `bgpu.anim.BonePose` (up to 8 bones) → `BonePalette` | `skinned_pbr` or bone-instanced `pbr_lit` |
| `osmosis.Flight` + `Spring` | `bgpu.scene3d.Transform3D` / `bgpu.anim.Machine` pose | `pbr_lit` arrow/stone instance; camera `Spring` → `bgpu.scene3d.OrbitCam`/`Camera3D` |
| `osmosis.Solid` / `Heap` / `Litter` / `Spill` / `Burst` | `bgpu.scene3d.Aabb` for cull; `Heap` heights → `bgpu.mesh.heightfield_mesh` rubble mound | `render_graph` culling / `ShadowDepth` casters |
| `osmosis.World.pieces()` / `hits()` / `settled()` | Adapter `PhysicsView { instances: Vec<Mat4>, aabbs: Vec<Aabb>, hits: Vec<Hit> }` | `render_graph` per-frame `Render` pass, deterministic 1/60 step unchanged |

Physics timing stays CPU-authoritative (`osmosis.World.advance(1/60)`), deterministic/replay-safe; `bgpu.anim.Inertializer` only smooths presentation, never touches the simulation state.

---

### 5. Wiring Phases & Gates (Vein → Life → Osmosis)

| Phase | Work | Gate |
|---|---|---|
| **W0 — Package & deps** | Vendor `bgpu` (e.g. `vein/pkg/bgpu/`) or add as dependency in `vein/cli/package.blood`, `vein/pkg/ui/package.blood` (optional), `life/package.blood`; `osmosis` untouched | `vein test cli`, `vein test life`; zero cycles (`bgpu` has no deps) |
| **W1 — Vein shader pipeline swap** | Rewrite `vein/cli/shaders.blood` to call `bgpu.compile_vein_door`; update discovery (`shader_tagged .blood` or `.shader.blood`), `parts.blood` freshness hashes, `session.blood` dev watch; port `scripts/test/door/proof/*.wgsl` to Blood; delete `bnaga` from `vein` script, CI, notices, docs | `vein test cli`; `vein shaders`; `sh scripts/test/door-test.sh web mac sim` (26/26 rows); zero `bnaga` in repo |
| **W2 — Life shader port + ABI checks** | Port all `life/*.wgsl`+`*.part.wgsl` (33 files) to pure-Blood shader modules; delete `numbers_part()`/`records_part()` WGSL emitters, add `compute_layout` ABI tests; regenerate `life/shaders.gen.blood` via `vein shaders` | `vein test life`; before/after screenshot parity on Mac/Web; layout tests match `LandNumbers` 4,032 B / `Lit` 3,632 B / records |
| **W3 — Game scene shader port** | Port `protect-the-blood/scene/*.wgsl` (11 files) to pure-Blood; delete `scene/*.wgsl` + `scene.records_part()`; regenerate `scene/shaders.gen.blood` | `vein test`; game play-capture parity; `scene/records_tests` replaced by layout assertions |
| **W4 — Vein render graph + Linux/Windows/Android/WebGPU** | Extend `ui.Shader` (`spirv_*`, `hlsl_*`, `wgsl`), add `ui.Target`/`ui.Buffer`/`ui.Pass`, `pkg/gpu` extensions, `door_engine` pass/plan ops; painters: Metal compute/depth/MRT, Vulkan (Linux/Win/Android) consuming SPIR-V 1.3, D3D12 consuming HLSL SM 6.0, GLES 3.1, WebGPU (WGSL); shadow-map depth pass first | unit + `DriverSim`/`Gpu.Sim`; real Vulkan/Metal/GLES validation with `spirv-val`, `xcrun metal`, `glslangValidator`; pixel tests |
| **W5 — Life 3D path + anim** | New `life` 3D module using `scene3d`/`mesh`/`graph`/`shaders` (`pbr_lit`, `skinned_pbr`, `shadow_depth`, `tonemap_post`, `skybox`); `Gait`/`Crowd` on `bgpu.anim` (`BlendSpace1D`, `Machine`, `Inertializer`, `PackedAnim`) | live demo scene at 60 fps; CPU/GPU pose parity; layout/reflect checks |
| **W6 — Osmosis render bridge** | Adapter (`life/osmosis_bridge.blood` or game `show/physics_bridge.blood`): `Piece`/`Hit`/`Doll`/`Flight`/`Heap` → `scene3d`/`anim`/`mesh`/`render_graph`; `osmosis/package.blood` still zero deps | physics determinism (`fingerprint`) unchanged; frustum cull + ray pick + shadow cast demo |

---

## Part 2 — Hand-off Plan for Another Agent: Remove Python, JS Build Tools, C, `bnaga`, `glslc` and `.wgsl`

> **Goal:** every asset, shader, pose, bake and texture in `life` and `protect-the-blood` is produced by pure Blood (`bgpu` + `tools/art` Blood package). No Python/NumPy/Pillow, no Node build scripts, no C helpers (`look.c`, `fewer.c`), no Blender-cloth dependency, no `bnaga`, no `glslc`.
> **Runtime exception:** Vein's browser host files (`pkg/ui/ext/web/*.js`, `door.js`, `render.js`, `web/main.js`) and thin web UI glue are the WASM↔browser bridge and **stay**.

### A. Shaders (`*.wgsl`, `*.part.wgsl`, `shaders.gen.blood` generation)
1. **Vein:** delete `bnaga` (`vein` script `get-bnaga`, `bnagaversion`; `.github/workflows/check.yml` `bnaga-*` steps; `pkg/THIRD-PARTY-NOTICES.md` bgpu entry; `docs/design/door.md` bnaga section). `cli/shaders.blood` → `bgpu.compile_vein_door(files)`.
2. **Life:** port 33 `.wgsl`/`.part.wgsl` files → pure-Blood shader files; remove `numbers_part()`, `records_part()`, `.wgsl` files; keep `shaders.gen.blood` generated by `vein shaders`.
3. **Game `scene/`:** port 11 `.wgsl` files → pure Blood; remove `.wgsl` + WGSL `records_part()`.
4. **Vein `scripts/test/door/proof/*.wgsl` and `pkg/ui/ext/door.wgsl` prelude:** port proof shaders to Blood; `door.wgsl` prelude lives in `bgpu` (`HostAbi.vein_door()` + `Door` test stub) — no `.wgsl` remains in `vein`.
5. **Android frame shaders (`glslc`):** `pkg/ui/ext/android/make-shaders.mjs` compiles Android Vulkan frame shaders offline to committed SPIR-V. Rewrite those frame shaders in `bgpu` Blood shader syntax and emit SPIR-V with `bgpu`'s pure-Blood `emit_spirv`, then delete `make-shaders.mjs`, committed `.spv` blobs (or regenerate via `vein`), and `glslc` CI steps.
6. **Done check:** `find vein life protect-the-blood -name '*.wgsl'` empty; `grep -rn "bnaga\|glslc" vein life protect-the-blood .github` empty.

### B. Art Pipeline (`protect-the-blood/art/` + `workshop/forge/` + `art/make.sh`)
Current non-Blood inventory (audited):
- **75 Python files, 18,275 lines** (`solid.py` 565, `folk.py` 902, `works.py` 787, `larder.py` 807, `gloom.py` 766, `interior.py` 519, `walls.py` 505, `castle.py` 427, `life.py` 406, `pack.py` 371, `engines.py` 371, `textures.py` 364, `icons.py` 333, `surface.py` 295, `mesh.py` 264, `model.py` 220, `fewer.py` 199, `mats.py`, `roster.py`, `parts.py`, `ground.py`, `homes.py`, `nature.py`, `mountain.py`, `people.py`, `props.py`, `sites.py`, `gothic.py`, `icons.py`, `forged.py`, `fonts.py`, `board.py`, `sculpt.py`, `stills.py`, `rooms.py`, `fighters.py`, `beasts.py`, `drapes.py`, `job.py`, `raw.py`, `quarters.py`, `undergrowth.py`, `meadow.py`, `clouds.py`, `clutter.py`, `drape/spec.py`, `hearth.py`, `relics.py`, `scatter.py`, `spans.py`, `stairs.py`, `table.py`, `wolf.py`, `woods.py`, …).
- **C:** `art/look.c` (22 lines, software Z-buffer visibility) and `art/fewer.c` (125 lines, Garland–Heckbert quadric edge collapse).
- **JS/ESM:** `art/moves/` (`rig.js` 126, `steps.js` 81, `fights.js` 180, `look.js` 55, `export.mjs` 49) + `art/drape/drape.js` (21) + `art/heights.cjs`; **Node forge:** `workshop/forge/` 12 `.mjs` modules (2,406 lines: `adapt.mjs`, `bake.mjs`, `bake_check.mjs`, `light.mjs`, `people.mjs`, `pieces.mjs`, `store.mjs`, `outline.mjs`, `view.mjs`, `serve.mjs`, `worker.mjs`, `forge.js`).
- **Blender cloth:** `art/drape/drape.js` + `spec.py` → `art/folds.npz` (read by `folk.py`).
- **`art/make.sh`:** clones pinned `bloodshot` repo, copies `realm_art.film`, builds Bloodshot, runs Python pipeline (`pack.py`, `surface.py`, `board.py`).
- **Already pure Blood:** the 6 Bloodshot films (`realm_art.film`, `emblem.film`, `sculpt.film`, `siege.film`, `realm_fur.film`, `stuffs.film`).

**Target:** new pure-Blood package `protect-the-blood/tools/art/` (excluded from game build, `caps: [.Fs, .Process]` only for CLI; core math `caps: []`), run with `blood run tools/art.main -- ...` (or `vein` tool command).

#### Migration order (lowest risk → highest, each with committed-asset parity gate)

| Step | Port | Pure-Blood `bgpu` building blocks | Parity gate |
|---|---|---|---|
| **A1** | `art/moves/*.js` (5 files, 491 lines) → `tools/art/moves.blood` | `bgpu.anim` (`BonePose`, `Ease`, `BlendSpace1D`, `Machine`), `bgpu.scene3d.Quat` | regenerates identical `scene/moves.gen.blood` (`TOLD: [i16; 24064]`; ±1 LSB allowed if trig differs) |
| **A2** | `art/look.c` (22) + `art/fewer.c` (125) + `fewer.py`/`sculpt.py` → `tools/art/look.blood`, `tools/art/fewer.blood`, `tools/art/glb.blood` | `bgpu.mesh` (`load_glb`, `Aabb`), `bgpu.scene3d.Frustum`/`Ray` | same visible triangle sets & decimated output on sample models |
| **A3** | `art/drape/*` + `folds.npz` → `tools/art/drape.blood` (deterministic PBD/Verlet cloth sim) | `bgpu.anim`/`scene3d` math | regenerates `folk` with matching or approved fold look (checked via Bloodshot `stills`) |
| **A4** | `art/mesh.py`, `model.py`, `parts.py` → `tools/art/mesh.blood` | `bgpu.mesh` builders, `VertexStatic`/`VertexSkinned`, `pack_static`/`pack_skinned` | byte-identical `.v`/`.i` (`VertexStatic` 48 B, `VertexSkinned` 60 B, `u32` indices) |
| **A5** | `art/solid.py`, `quarters.py`, `fewer.py`, `table.py` → `tools/art/solid.blood` | `bgpu.mesh`, `scene3d`, `tools/art/look+fewer`, pure-Blood PNG encoder (`std.compress.deflate`) | byte parity on `assets/solids/*.v/.i` & `solids.webp`/PNG tiles + `sheet.json`, `show/pieces/sheet.blood` |
| **A6** | `art/folk.py`, `iron.py`, `heavies.py`, `mages.py`, `plates.py`, `life.py`, `models.py`, `engines.py`, `skeleton.py`, `banners.py`, `undergrowth.py` → `tools/art/folk.blood` (+ friends) | `bgpu.mesh`, `bgpu.anim.BonePose`, `scene3d` | byte/pixel parity on `assets/folk/*`, `assets/models/*`, `assets/solids/*` |
| **A7** | `art/textures.py`, `surface.py`, `ground.py`, `noise.py`, `grain.py`, `paints.py`, `marks.py`, `fur.py`, `icons.py`, `forged.py`, `fonts.py`, `board.py` → `tools/art/paint.blood`, `encode.blood` | pure-Blood noise + PNG encoder (`std.compress.deflate`); for `fonts.py` emit `.ttf` + optional `woff2` (brotli: either port brotli or keep `.woff2` as checked-in binary / implement minimal brotli; no Python `brotli` CLI) | pixel parity on `assets/pictures/*`, `assets/ground.webp`/PNG, `assets/board.png`, `assets/fonts/*.ttf` |
| **A8** | `art/homes.py`, `works.py`, `walls.py`, `interior.py`, `castle.py`, `gloom.py`, `nature.py`, `mountain.py`, `people.py`, `props.py`, `gothic.py`, `roster.py`, `mats.py`, `rooms.py`, `fighters.py`, `beasts.py`, `meadow.py`, `clouds.py`, `clutter.py`, `hearth.py`, `relics.py`, `scatter.py`, `spans.py`, `stairs.py`, `table.py`, `wolf.py`, `woods.py`, `stills.py`, `pack.py`, `job.py`, `raw.py`, `sculpt.py` (remaining Python) → `tools/art/*.blood` | `bgpu.mesh`, `scene3d`, `materials`/`color`/`noise`/`image` std packages | regenerate assets & compare via Bloodshot `stills` + pixel/byte diffs |
| **A9** | `art/make.sh` → `tools/art/main.blood` CLI (build jobs, invoke Bloodshot binary for `.film` renders, pack sheets, run parity checks). Keep pinned Bloodshot binary as build-time renderer; the 6 `.film` renderers are already pure Blood. | `std.json` job writer in Blood; `bgpu.mesh` for `sculpt.glb` ingest | single command rebuilds all assets with zero Python/Node/C |
| **A10** | `workshop/forge/` (2,406 lines JS) → compile `tools/art` (bake/adaption/store/outline) to `wasm32-unknown-unknown`; forge page calls Wasm exports via thin JS UI only | `bgpu`, `std.json` | `bake_check` parity test passes from Wasm; delete `bake.mjs`, `light.mjs`, `adapt.mjs`, `people.mjs`, `pieces.mjs`, `store.mjs`, `outline.mjs` |
| **A11** | Images: default to pure-Blood **PNG** encoder everywhere (easy via `std.compress.deflate`). For web payload size, optionally add a pure-Blood lossless WebP (**VP8L**) encoder later (larger project); until then PNG assets or optional pre-compressed checked-in `.webp` kept out of build path | `std.compress.deflate` | `grep -rn "Pillow\|PIL\|numpy\|ImageDraw\|webp"` empty in tool scripts |

#### Parallelization for the agent team
- **Wave A (independent, small):** A1 (`moves`), A2 (`look.c`/`fewer.c`), A3 (`drape`), A4 (`mesh.py` core), plus pure-Blood **PNG encoder** + **noise/paint primitives**.
- **Wave B (generators in parallel):** A5 (`solid`), A6 (`folk` + armour), A7 (textures/icons/fonts/board), `sculpt.py` GLB ingest, `pack.py` sheet packer.
- **Wave C (model libraries):** A8 families grouped by domain (`homes/walls/gothic/castle/interior/rooms`, `works/larder/meadow/clutter`, `nature/mountain/wolf/woods/people/beasts/fighters`, `props/banners/engines/skeleton/undergrowth/sites`).
- **Wave D:** A9 `tools/art` CLI + Bloodshot job writer, A10 Wasm forge, final cleanup (`make.sh`, CI scripts, delete all `.py`/`.c`/`.js`/`.mjs`/`heights.cjs`/`folds.npz` in `art/`, `python3`/`node`/`cc` from workflows).

#### Final acceptance gates for the migration
1. `find protect-the-blood/art -type f` contains only pure-Blood sources, committed data inputs if any (e.g. pinned Bloodshot film files / generated tables), and docs; zero `.py`, `.c`, `.js`, `.mjs`, `.sh` build scripts.
2. `grep -rn "python3\|bnaga\|glslc\|Pillow\|numpy\|node " protect-the-blood/art protect-the-blood/show/pieces/sheet.blood life/shaders.gen.blood protect-the-blood/scene/shaders.gen.blood vein/cli vein/vein` returns none.
3. All committed assets (`assets/solids/*.v/.i`, `assets/models/*`, `assets/sheet.*`, `assets/ground.*`, `assets/pictures/*`, `scene/moves.gen.blood`) are regenerated from pure Blood with parity checks.
4. `protect-the-blood` builds, `vein test` passes, and the game's title/map/armory/battle smoke captures match pre-migration within existing visual tolerances.
