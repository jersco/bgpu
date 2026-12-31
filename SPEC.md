# Zero-Dependency Pure-Blood GPU Shader Compiler, Game State Machine & Art Pipeline Spec

**Status:** Engineering Specification v1.0 (synthesized from 5 parallel audits of `vein`, `life`, `protect-the-blood`, `bloodshot`, and live `blood 0.0.25` compiler probes)
**Goal:** Eliminate every external dependency (`bnaga`/`bgpu`, `.wgsl`, Python/C/Node art scripts) so 3D geometry, shaders, and animation state machines are authored, typechecked, and unit-tested in **100% pure Blood** (`caps: []`), while compiling directly to native GPU shaders across Mac, iOS, Web, and Android.

---

## 1. Executive Summary & Architecture

Today's rendering stack splits across three languages:
- **Runtime** (`protect-the-blood`, `life`, `osmosis`, `vein`): pure Blood.
- **Shaders** (52 `.wgsl`/`.part.wgsl` files, ~8,500 LOC, 32 compiled programs): WGSL translated via external `bnaga` (`github.com/Joseluk/bgpu`) into GLSL ES 3.00 + MSL strings inside `shaders.gen.blood`, then patched with brittle string post-passes in `vein/cli/shaders.blood`.
- **Art / 3D Models** (`protect-the-blood/art/`): 75 Python files (~18.3k LOC), 2 C files (147 LOC), 5 Node move scripts (491 LOC), Blender cloth drape, and a 2.4k-LOC JS forge — alongside 5 pure-Blood Bloodshot `.film` renderers.

### Target Architecture

```text
                       Pure Blood Source (passes `blood check` & `blood test`)
     ┌───────────────────────────────┬───────────────────────────────┐
     │  Shared Types & State Machine │      Shader Modules           │
     │  • Record / Uniform structs   │      (*.shader.blood)         │
     │  • StateMachine<S, P>         │      • vs / fs / cs           │
     │  • Blend / Ease / Pose math   │      • bgpu.dsl prelude        │
     └──────────────┬────────────────┴──────────────┬────────────────┘
                    │                               │
                    │ (compiled by `blood`)         │ (compiled by `pkg/shader`, pure Blood, caps: [])
                    ▼                               ▼
             CPU / WASM App              Typed Structured Shader IR
             & CPU Unit Tests            (Layout + Uniformity + CallGraph)
                                                    │
                    ┌───────────────────┬───────────┴──────────┬──────────────────┐
                    ▼                   ▼                      ▼                  ▼
              GLSL ES 3.00/3.10        MSL                    WGSL             SPIR-V
              (WebGL2 + Android)   (Mac + iOS)          (WebGPU / Oracle)    (Phase 3: Vulkan)
                    └───────────────────┴───────────┬──────────┘
                                                    ▼
                                      `shaders.gen.blood` (ui.Shader)
                                      Byte-compatible with all Vein painters
```

### Headline Decisions
1. **Model A (100% valid `.blood` shaders) is proven feasible.** Live `blood 0.0.25` probes confirmed that field and parameter attributes (`@bgpu.location(0)`, `@bgpu.builtin(...)`, `@bgpu.interpolate(flat)`, `@bgpu.packed(unorm8)`, `@bgpu.storage(read_write)`, `@bgpu.workgroup`, `@bgpu.discard`) parse and pass `blood check` with a ~120-line `bgpu.dsl` prelude package, and `simd<f32, 2>`/`simd<f32, 4>` already have native `+ - * /` and unary `-`. Shaders run as CPU unit tests under `blood test`.
2. **Keep `ui.Shader.code` byte-compatible in Phase 1.** All existing Vein painters (`door.js`, `metal_door.inc`, `door_gl.cpp`) work unchanged on day one; `bnaga` and all string-rewriting post-passes in `vein/cli/shaders.blood` are deleted cleanly.
3. **Design the IR for Phase 2 compute + storage buffers from day one, skip SPIR-V until Vulkan doors exist.** Metal (MSL), Android GLES 3.1 (GLSL ES 3.10), and WebGPU (WGSL) cover every compute target without a binary SPIR-V emitter (~2.7–4.3k LOC saved until Android Vulkan doors are built).
4. **Shadow-map depth passes are the #1 live-game upgrade** — they work on all three current painters (including WebGL2) with zero compute shaders.
5. **Unify CPU + GPU animation with a generic `StateMachine<S, P>`** in pure Blood that shares the exact same state `enum`s, easing curves, and packed GPU structs with Blood shaders.

---

## 2. Ground Truth: Existing Shader Corpus & Vein Wire Contract

### 2.1 Corpus Inventory (52 Files, ~8,500 Lines, 32 Programs)
Audited across `/Users/jeremysco/Code/life` (33 files, 5,302 lines), `/Users/jeremysco/Code/protect-the-blood/scene` (11 files, 1,874 lines), `/Users/jeremysco/Code/vein/pkg/ui/ext/door.wgsl` (60 lines), `/Users/jeremysco/Code/vein/scripts/test/door/proof` (6 files, 164 lines), and `vein/gallery/header.wgsl` (26 lines):
- **24** self-contained `@vertex` + `@fragment` shaders; **8** fragment-only shaders sharing a part-defined VS (`shapes`, `shapes_cut`, `figures`, `figures_cut`, `folk`, `folk_shadow`, `life`, `life_shadow`).
- **Expanded size stress tests:** up to 1,592 lines (`life/flares.wgsl`), 1,361 (`life/shapes_cut.wgsl`), 1,335 (`scene/folk.wgsl`).
- **Types actually used:** `f32`, `i32`, `u32`, `bool`; `vec2/3/4<f32|u32|i32>` + implicit `vecN<bool>` for `select`; `mat2x2<f32>` (3 const matrices `R1`/`R2`/`R3` in `earth.part.wgsl`); fixed arrays (`lamps[40]`, `near[144]`, `looks[16]`, `turn[20]`); `texture_2d<f32>`, `texture_2d_array<f32>`, `sampler`. Zero `f16`, zero `textureLoad`, zero atomics/storage/compute today.
- **Builtins used:** `position` (29), `vertex_index` (19, also used semantically as shadow tie-breaker `nth`), `front_facing` (3, for two-sided cloth/wall-interior flips and back-face discard).
- **Non-trivial corpus edge cases the compiler MUST handle:**
  1. **46 reversed-edge `smoothstep(hi, lo, x)` calls** (e.g. `smoothstep(0.85, 0.50, px)`). Undefined by GLSL/WGSL spec, but relied upon across the game for inverted ramps; the compiler MUST lower `smoothstep(e0, e1, x)` safely (`t = clamp((x - e0) / (e1 - e0), 0.0, 1.0); t * t * (3.0 - 2.0 * t)` or `1.0 - smoothstep(e1, e0, x)` when inverted) for identical pixels across drivers.
  2. **4 `var<private>` mutable module globals** (`turn: [vec3; 20]`, `root: vec3` in `bones.part`; `beast`, `king` in `figures.part`) written inside deep helper chains (`limb`, `pose*`, `stand`) and copied as whole arrays (`kept = turn`).
  3. **Dynamic vector & array indexing:** `near[k / 4]`, `four[i % 4]`, `numbers.turns[k / 4][k % 4]`, `numbers.liquid.bits[stuff / 24u]`.
  4. **Full texture op set:** `textureSample` (3), `textureSampleLevel` (32), `textureSampleGrad` (5), `textureSampleBias` (3), `textureDimensions` (12), plus `unpack2x16snorm` (17 in `folk.part`).
  5. **Non-contiguous `@location`s:** e.g. `Person` uses locations `0..9, 15` while `Corner` uses `10..14`; `Figure` uses `0, 1, 2, 7, 8` while `Corner` uses `3..6`.
  6. **Forward references & duplicate local helpers:** constants/structs/functions referenced before declaration; consumer-supplied interface hooks (`lamps_now()`, `pose()`, `once()`, `pivot()`, `parent()`) — solved cleanly via Blood namespaces/parameters instead of textual `#include`.
  7. **Target keyword collisions:** `out` (41×), `half`, `long`, `from_` — requires deterministic per-backend mangling.
  8. **Integer wrapping / modulo / float-to-uint clamping:** `u32` hashes rely on wrapping multiply (`@overflow(wrap)` on CPU!); signed `%` truncates toward zero; `f32 -> u32` must clamp against overflow/NaN (`naga_f2u32`-style) for MSL parity.
  9. **Clip-space depth & offscreen culling:** source writes `z` in `[0.001, 0.999]` (`0` = near, `1` = far) and culls via `vec4(2, 2, 2, 1)`. GLSL ES 3.00 must emit `gl_Position.z = 2.0 * gl_Position.z - gl_Position.w;`.

### 2.2 Vein `ui.Shader` Wire Contract (Unchanged in Phase 1)
Defined in `vein/pkg/ui/ext/door.blood:9-18` and parsed identically by WebGL2 (`web/door.js`), Android GLES 3.0 (`android/host/door_gl.cpp`), and Metal (`mac/metal_door.inc`):

```text
record <bytes_rounded_to_4>
shape <bytes_rounded_to_4>
field <loc> <kind>x<count> <byte_offset>         // instance buffer (divisor 1 / Metal buffer 0)
shape_field <loc> <kind>x<count> <byte_offset>   // vertex buffer   (divisor 0 / Metal buffer 1)
--- vertex
<GLSL ES 3.00 vertex source>
--- fragment
<GLSL ES 3.00 fragment source>
--- metal
<MSL vertex + fragment source>
```

- **Legal packed attribute kinds (11 × counts 1..4):** `float32`, `uint32`, `sint32`, `uint16`, `sint16`, `uint8`, `sint8`, `unorm8`, `snorm8`, `unorm16`, `float16`. Packed sequentially aligned to *scalar* byte size (1/2/4), total rounded up to 4.
- **Resource binding slot contract:**
  | Logical slot | Binding | WebGL2 / Android GLES 3.0 | Metal (MSL) |
  |---|---|---|---|
  | Instance record | `field` | VAO divisor 1 (`@location(0..15)`) | `[[buffer(0)]]`, PerInstance |
  | Vertex shape | `shape_field` | VAO divisor 0 (`@location(0..15)`) | `[[buffer(1)]]`, PerVertex |
  | `Door` uniform (112 B) | `@group(0) @binding(0)` | UBO `door_vs` / `door_fs` (binding 0) | `constant Door& [[buffer(2)]]` |
  | `door_edge` sampler | `@group(0) @binding(1)` | Implicit on 2D texture object | `sampler [[sampler(0)]]` |
  | `door_round` sampler | `@group(0) @binding(2)` | Implicit on 2D-array texture object | `sampler [[sampler(1)]]` |
  | `numbers` uniform | `@group(0) @binding(3)` | UBO `numbers_vs` / `numbers_fs` (binding 1) | `constant T& [[buffer(3)]]` |
  | Textures `0..7` | `@group(0) @binding(4+n)` | `uniform highp sampler2D[Array] picture<n>_{vs,fs}` (units `3+n`) | `texture2d[_array] [[texture(n)]]` |
- **What gets deleted from Vein when we own the emitter:** `vein:109-132` (`get-bnaga` download/build), `cli/shaders.blood` `translator()`, `Turn.out()`, temp-file spawning, `metal()` `[[user(fake0)]]` string patching, `glsl()`/`block()` `_group_0_binding_*` renaming, `depth()` `wgsl_main` string wrapping, and `shader_words()`/`placed()` line-number remapping.

---

## 3. Pure-Blood Shader Surface Syntax (Model A — Compiler-Verified)

### 3.1 Verified Blood 0.0.25 Language Rules
Every rule below was empirically verified against `blood 0.0.25`:
- **Field & parameter attributes work verbatim** once stub symbols resolve in `namespace gpu` (`@bgpu.location(0)`, `@bgpu.builtin(position)`, `@bgpu.interpolate(flat)`, `@bgpu.packed(unorm8)`, `@bgpu.group(0)`, `@bgpu.binding(3)`, `@bgpu.storage(read_write)`, `@bgpu.workgroup`, `@bgpu.discard`). Bare flag arguments (`flat`, `unorm8`, `position`, `read_write`, …) need no bindings. Because Blood does not typecheck attribute arguments, our shader compiler validates them strictly.
- **Function-header attributes are closed** (`@vertex` on a `fn` is a parse error). Entry points use the existing Door naming convention (`vs` / `fs` / `cs`) plus doc pragmas:
  - `/// @vertex`
  - `/// @fragment`
  - `/// @compute @bgpu.workgroup_size(64, 1, 1)`
- **Return-type attributes aren't parsed:** fragment shaders return `FragOut { @bgpu.location(0) pub colour: simd<f32, 4>, @bgpu.discard pub cut: bool }` (`cut: true` lowers to `discard;`, and CPU tests can assert `out.cut`).
- **Native SIMD vector arithmetic:** `simd<f32, 2>` and `simd<f32, 4>` already support `+ - * /` and unary `-` natively in Blood. `bgpu.Vec3` uses method chaining (`.add`, `.sub`, `.mul`, `.scale`, `.dot`, `.cross`, `.normalize`, `.mix`, `.clamp`), or hot 3-vector math can use zero-padded `simd<f32, 4>`.
- **No top-level mutable globals (`var<private>`):** per-invocation mutable state becomes an explicit `mut` struct parameter (e.g. `mut b: Bender` with `turn: [simd<f32, 4>; 20]`). This eliminates hidden global state on CPU *and* maps 1:1 to MSL `thread T&` threading!
- **Explicit casts & wrapping integers:** `.to_f32()`, `.to_u32()`, `.to_i32()`, `.to_u64()` (no `as`); integer hash helpers carry `@overflow(wrap)` so CPU `blood test` matches GPU 32-bit wrapping arithmetic without trapping.
- **No `#include`:** shared shader code (`life.light`, `life.lamps`, `life.bones`, `realm.scene.records`) is imported via normal Blood namespaces and workspace packages.

### 3.2 Prelude Package (`pkg/gpu_dsl`, `namespace gpu`, ~150 LOC, `caps: []`)

```blood
namespace bgpu

// Attribute stubs (inert to `blood check`, validated and consumed by `pkg/shader`)
pub fn location(i: u64) -> u64 { i }
pub fn builtin(i: u64) -> u64 { i }
pub fn interpolate(i: u64) -> u64 { i }
pub fn packed(i: u64) -> u64 { i }
pub fn group(i: u64) -> u64 { i }
pub fn binding(i: u64) -> u64 { i }
pub fn storage(i: u64) -> u64 { i }
pub fn workgroup(i: u64) -> u64 { i }
pub fn workgroup_size(x: u64, y: u64, z: u64) -> u64 { x }
pub fn discard() -> u64 { 0u64 }

// Vectors & constructors
@derive(Copy) pub struct Vec3 { pub x: f32, pub y: f32, pub z: f32 }
pub fn v2(x: f32, y: f32) -> simd<f32, 2>
pub fn v2s(x: f32) -> simd<f32, 2>
pub fn v3(x: f32, y: f32, z: f32) -> Vec3
pub fn v3s(x: f32) -> Vec3
pub fn v4(x: f32, y: f32, z: f32, w: f32) -> simd<f32, 4>
pub fn v4s(x: f32) -> simd<f32, 4>
// Lane / swizzle accessors: x/y/z/w, x2/y2, xy/xz/zw, xyz/rgb, with_w
// Math intrinsics: mix, smoothstep_safe, select_f32/select3/select4, dot2/dot4, len2,
//                  floor2, fwidth, fwidth3, dpdx, dpdy, unpack2x16snorm
// Door uniform (112 B, matches door.wgsl exactly) & helpers:
//   Door, door_place(door, p), door_on_screen(door, p), door_cover(door, p)
// Resource handles (CPU stand-ins for `blood test`, native GPU handles in codegen):
//   Sampler, Tex2D, Tex2DArray, DepthTex2D, sample, sample_level, sample_bias, sample_grad, tex_dims
// Phase 2 Compute primitives:
//   AtomicU32, AtomicI32 (load, store, add, sub, min, max, and, or, xor, exchange, cas),
//   workgroup_barrier(), storage_barrier()
```

### 3.3 Authoring Example (CPU-Tested & GPU-Compiled)

```blood
namespace realm.scene.minimap

@derive(Copy)
pub struct Varying {
    @bgpu.builtin(position) pub position: simd<f32, 4>
    @bgpu.location(0) pub colour: simd<f32, 4>
    @bgpu.location(1) pub at: simd<f32, 2>
    @bgpu.location(2) @bgpu.interpolate(flat) pub known: f32
}

pub struct FragOut {
    @bgpu.location(0) pub colour: simd<f32, 4>
    @bgpu.discard pub cut: bool
}

/// @vertex
pub fn vs(door: bgpu.Door, c: realm.scene.Cell, @bgpu.builtin(vertex_index) i: u32) -> Varying {
    let u = if i == 1u32 || i == 2u32 || i == 4u32 { 1.0 } else { 0.0 }
    let v = if i == 2u32 || i == 4u32 || i == 5u32 { 1.0 } else { 0.0 }
    let at = door.origin + bgpu.v2(96.0 + (c.x.to_f32() + u - c.y.to_f32() - v) * 1.5,
                                  (c.x.to_f32() + u + c.y.to_f32() + v) * 0.75) * door.zoom
    Varying { position: bgpu.door_place(door, at), colour: c.colour, at, known: c.known.to_f32() / 255.0 }
}

/// @fragment
pub fn fs(door: bgpu.Door, v: Varying) -> FragOut {
    let k = bgpu.door_cover(door, v.at)
    FragOut { colour: v.colour * k, cut: false }
}

test "minimap vertex & fragment run on CPU" {
    let v = vs(bgpu.Door.test_default(), Cell.sample(), 0u32)
    let out = fs(bgpu.Door.test_default(), v)
    assert !out.cut && bgpu.w(out.colour) > 0.0
}
```

---

## 4. Zero-Dependency Compiler Architecture (`pkg/shader`, `caps: []`)

### 4.1 Pipeline & Data Model
Pure Blood library with zero I/O (`caps: []`; tests use `test_caps: [.Fs, .Process, .Env]`):
1. **`SourceMap` + `Span { file: u32, start: u32, end: u32 }`**: every source file keeps its own line table; cross-module helper resolution never concatenates text, so diagnostics always report exact `file:line:col` with source quotes.
2. **Lexer & Recursive-Descent Parser → Arena AST**: single `Ast` owning `Vec<Expr>`, `Vec<Stmt>`, `Vec<Block>`, `Vec<Item>` indexed by 4-byte `Copy` IDs (`ExprId`, `StmtId`, `TypeId`, etc.) — zero `Box`, zero reference cycles, ownership-clean.
3. **Semantic Analyzer & Lowering (`sema.blood`, `lower.blood`)**:
   - Multi-pass resolution (supports arbitrary forward references for `const`, `struct`, `fn`).
   - Enforces the **GPU-legal Blood subset**: rejects heap types (`Vec`, `Map`, `str`), closures, traits/`dyn`, recursion, non-const fixed array lengths, runtime-sized arrays outside the last field of a storage struct, and non-32-bit atomics.
   - `let` may redeclare a name already in scope — in the same block, in an inner block, over a parameter, or with another type. The later declaration is emitted under its own name (`n_2`, `n_3`, …, never used elsewhere in the function), its right side still reads the earlier binding, and uses after an inner block read the outer binding again. Tuple `let (a, b) = (x, y)` is supported only with a tuple written out on the right (one expression per name, any number of names); every right side is lowered before any left name is declared, so `let (a, b) = (b, a)` swaps. Any other right side is an error naming the allowed form.
   - Maps Blood types (`simd<f32, 2>` → `Vec(F32, 2)`, `simd<f32, 4>` → `Vec(F32, 4)`, `bgpu.Vec3` → `Vec(F32, 3)`, `FragOut.cut` → `Discard`, `match` → `Switch`, `for i in a..b` → structured `For`, `mut` params → `Param.by_ref = true`).
4. **Typed Structured Shader IR (`ir.blood`)**:
   - `Module { types, structs, consts, globals, funcs, entries, exprs, stmts, blocks }`
   - Exhaustive `Intrinsic` enum (~55 ops: math, derivatives, texture ops, bit/pack ops, Phase 2 barriers & atomics) so adding an op forces all backends to implement it at compile time.
   - Explicit `Zero` node and `Var { init: Option<ExprId> }` so every backend guarantees deterministic zero-initialization.
5. **Analysis & Validation Passes**:
   - **`callgraph.blood`**: 3-colour DFS bans all recursion (static call-graph cycles fail with full cycle trace); emits reverse-topological `order` (callees first) and transitive `Needs(entry)` (reachable funcs/globals/consts/structs).
   - **`layout.blood`**: one canonical layout engine (`Packed` for records/shapes, `Std140` for uniforms, `Std430` for storage) with fail-closed backend reconciliation:
     - *GLSL*: verifies canonical offsets match `std140`.
     - *MSL*: emits explicit `char _padN[k]` and `metal::packed_float3` vs `metal::float3` (avoiding MSL's 16-byte `float3` alignment trap).
     - *WGSL*: emits minimal `@align(a)`/`@size(s)` attributes (reusing the proven algorithm from `bloodshot/pkg/abi/shader_decl.blood`).
   - **`uniform.blood`**: structured uniform-control-flow analysis (`Uniform ⊑ NonUniform` dataflow + inter-procedural `Req { flow, params }` summaries) guarding `dpdx`/`dpdy`/`fwidth`, implicit `textureSample`/`textureSampleBias`, and compute `workgroup_barrier`/`storage_barrier`.
   - **`validate.blood`**: enforces Door ABI (disjoint record∪shape `@location` in `0..=15`, strictly increasing per struct, ≤8 textures, `flat` on integer varyings, stage-legal builtins/intrinsics, target capability checks).

### 4.2 Backend Codegen Details

| Concern | GLSL ES 3.00 (`emit/glsl.blood`) | MSL (`emit/msl.blood`) | WGSL (`emit/wgsl.blood`) |
|---|---|---|---|
| **Stage split** | Separate VS & FS programs (reachable items only) | Single module (`vs`, `fs`, `cs`) | Single module (`@vertex`, `@fragment`, `@compute`) |
| **Uniforms & textures** | `layout(std140) uniform door_{vs,fs}`, `numbers_{vs,fs}`, `uniform highp sampler2D[Array] picture<n>_{vs,fs}` | Threaded as `constant T&`, `metal::sampler`, `metal::texture2d[_array]` params into every helper in `Needs(F)`; entry binds `buffer(2/3)`, `sampler(0/1)`, `texture(n)` | Module-scope `@group(0) @binding(N)` |
| **Mutable state (`mut` params)** | `inout T` helper params; zero-init all `var`s | `thread T&` helper params; arrays-as-values wrapped in `struct Arr_T_N { T inner[N]; }` | `ptr<function, T>` (or module `var<private>` promoted per non-recursive fn) |
| **Vertex IO** | `layout(location=N) in <packed_vec_type> _p2vs_locationN`; link varyings by exact name `_vs2fs_locationN` (no location qualifier on varyings in ES 3.00) | Synthesized `vsInput [[stage_in]]`, `vsOutput`/`fsInput` (`[[user(locN), center_perspective|flat]]`), `fsOutput [[color(0)]]` | Struct `@location(N)` / `@builtin(...)` / `@interpolate(flat)` |
| **Depth remap** | Epilogue: `gl_Position.z = 2.0 * gl_Position.z - gl_Position.w;` | Native `[0, 1]` | Native `[0, 1]` |
| **Edge-case ops** | `smoothstep` lowered safely for reversed edges; `select` vec → `mix(f, t, bvec)`; `%` → `a - b*(a/b)`; shifts `& 31u`; `precision highp float/int` | `metal::` qualified math; `sh_imod`/`sh_umod` & `sh_f2u32` guards; `metal::select`; `metal::discard_fragment()` | Decompose swizzle stores `v.xy = e`; `select(reject, accept, cond)`; `@compute` native |
| **Keyword mangling** | Deterministic `Namer`: escapes `out`, `half`, `long`, `in`, `sample`, `gl_*`, `__*` | Escapes C++ keywords + `metal` | Escapes WGSL reserved words |

### 4.3 Module Breakdown & Realistic LOC Estimate
20 pure-Blood files under `pkg/shader/` (plus ~2,500 LOC of unit/golden tests):
- Front-end (`span`, `token`, `lexer`, `ast`, `parser`): ~1,930 LOC
- Types, IR, Sema, Lowering, Intrinsics (`types`, `ir`, `sema`, `lower`, `intrinsics`): ~2,450 LOC
- Analysis & Layout (`callgraph`, `uniform`, `validate`, `layout`): ~1,320 LOC
- Backends & Driver (`emit/names`, `emit/common`, `emit/glsl`, `emit/msl`, `emit/wgsl`, `driver`): ~2,380 LOC
- **Phase 1 Total:** **~8,080 LOC** (zero external deps; replaces `bnaga` + all post-passes in `vein/cli/shaders.blood`).

---

## 5. Generic Game-Dev Animation & Shader State Machine (`pkg/anim`, `caps: []`)

Because both gameplay logic and GPU shaders are written in pure Blood, the animation & shader state machine shares **one source of truth**: the same state `enum`s, easing curves, `Blend` payloads, and packed GPU structs compile for both CPU and GPU.

### 5.1 Core Primitives

```blood
namespace bgpu.anim

/// Any GPU-friendly value that can be smoothly interpolated (scalars, vectors,
/// quaternions, shader material structs, bone pose tables, morph weights).
pub trait Blend {
    fn blend(a: Self, b: Self, t: f32) -> Self
}

@derive(Copy, Eq)
pub enum Interrupt {
    BlendFromCurrent   // Snapshot current blended output as new `from` (never snaps mid-transition)
    Crossfade          // Start fresh crossfade from current target state
    Queue              // Wait for current state/transition to finish, then enter
    Restart            // Hard-restart timer to 0 on re-entry
}

@derive(Copy)
pub struct Transition {
    pub duration_s: f32
    pub ease: motion.Ease = motion.Ease.Smooth      // reuses Blood's pure `motion` curves/springs
    pub interrupt: Interrupt = .BlendFromCurrent
}

@derive(Copy)
pub struct Cue<E> {
    pub at: f32            // normalized phase in [0.0, 1.0] (e.g. 0.38 = blade impact)
    pub event: E           // e.g. SoundCue.SwordSwing, VfxCue.SparkBurst, GameplayCue.HitWindow
}

/// Zero-allocation, deterministic, replay-safe state machine.
/// Fixed-size value type: safe to copy, snapshot into replay `Chapter`s, and run in `blood test`.
@derive(Copy)
pub struct Machine<S: Eq + Copy, P: Blend + Copy> {
    pub prev: S
    pub curr: S
    pub prev_time_s: f32
    pub curr_time_s: f32
    pub blend_s: f32           // elapsed transition time
    pub blend_dur_s: f32       // 0.0 when settled
    pub ease: motion.Ease
    pub queued: Option<S>
    pub frozen_from: Option<P> // captured on BlendFromCurrent interruption
}
```

Key methods (all `@budget(max_heap_allocs: 0)`):
- `Machine.request(mut m, next: S, tr: Transition, eval: fn(S, f32) -> P)` — applies `Interrupt` policy; if `BlendFromCurrent`, snapshots `m.sample(eval)` into `frozen_from` so interrupting a 40%-finished attack into a hit-recoil never pops.
- `Machine.advance<E>(mut m, dt_s: f32, dur_of: fn(S) -> f32, cues: [Cue<E>], mut out_events: Vec<E>)` — advances phase deterministically, fires any `Cue` whose `at` was crossed in `(prev_phase, curr_phase]` (so Sinew audio / hit sparks / camera shake trigger on the exact frame), and auto-promotes `queued` states.
- `Machine.sample(m, eval: fn(S, f32) -> P) -> P` — pure evaluation: blends `frozen_from ?? eval(prev, prev_time_s)` with `eval(curr, curr_time_s)` by `ease.eval(blend_s / blend_dur_s)`.
- **Deterministic replay compatibility:** `Machine` carries no wall-clock state and no RNG; seeking a replay (`Chapter`) evaluates identically on native and WASM.

### 5.2 Layered Composition (`LayerStack`)
For complex characters or multi-aspect props, compose independent `Machine`s into a fixed-capacity stack (e.g. up to 4 layers):
- **Layer 0 (Base Locomotion):** `Idle | Walk | Run | Fall` (full-body pose).
- **Layer 1 (Upper-Body Masked):** `Relaxed | Guard | Windup | Strike | Cast` with a `BoneMask` bitset (`u32`, one bit per bone) so soldiers can swing while running.
- **Layer 2 (Additive):** `Breath`, `HitFlinch`, `Recoil` (`Pose.add_delta(base, delta, weight)`).
- **Layer 3 (Shader / Surface FX):** `SurfaceLook { Clean, Wet, Bloodied, Scorched, Cursed, Dissolve }` driving material parameters independently of body pose.

### 5.3 Three GPU Driving Modes (Same Machine, Zero Glue Drift)

1. **Shader / Material FX States (Uniform or Per-Instance Params)**
   - Define one shared `@repr(C, nopad) @derive(Copy)` payload struct implementing `Blend`:
     ```blood
     @repr(C, nopad) @derive(Copy)
     pub struct ArmorSurface {
         pub tint: simd<f32, 4>        // rgb albedo tint, a = blood coverage
         pub fx: simd<f32, 4>          // x = wetness, y = roughness_shift, z = heat_glow, w = dissolve
         pub rim: simd<f32, 4>         // rgb rim/curse colour, a = intensity
     }
     ```
   - `machine.sample(armor_preset)` outputs an `ArmorSurface` passed straight into `ui.Draw.numbers` or packed into the instance `record`. Both the CPU state machine and the Blood fragment shader read the exact same struct fields — zero magic indices.

2. **Crowd / Instanced GPU-Evaluated States (Hundreds–Thousands of Entities)**
   - Instead of computing 20 bones on the CPU per soldier, `Machine.pack() -> PackedAnim` emits a 16-byte record slice:
     ```blood
     @derive(Copy)
     pub struct PackedAnim {
         pub prev_state: u32   // @bgpu.packed(u8) — exact discriminant of Blood `enum State`
         pub curr_state: u32   // @bgpu.packed(u8)
         pub prev_phase: f32   // @bgpu.packed(unorm16)
         pub curr_phase: f32   // @bgpu.packed(unorm16)
         pub blend_w: f32      // @bgpu.packed(unorm16) — pre-eased on CPU, or eased in shader
     }
     ```
   - The **Blood vertex shader** switches on the exact same `State` enum discriminants and runs the exact same shared `pose(state, phase)` helper, blending `prev` and `curr` on the GPU. Replaces the fragile magic-number protocol (`what_2 == 15`, `how.x > 199.0`) currently in `scene/figures.part.wgsl`.

3. **Model Morphing & Mesh-State Blending (Buildings, Props, Hero Models)**
   - **Phase 1 (dual vertex streams / shape buffers):** pack rest pose + target morph delta in the vertex `shape` struct (`pos`, `morph_delta`), blend `pos + morph_delta * state.damage` in the Blood vertex shader for cracking walls, opening gates, breathing chests, or weapon deformation.
   - **Phase 2 (storage buffers):** store `N` keyframe vertex/bone poses in a `Storage<PoseFrame>` buffer; the state machine streams only `(frame_a, frame_b, weight)` per instance and the vertex/compute shader interpolates arbitrary morph targets or skeletal rigs at 60 fps.

---

## 6. Phase 2: Compute Shaders, Storage Buffers, Shadow Maps & Painter Roadmap

### 6.1 Compiler IR Extensions (Phase 2, ~+1,200 LOC)
The Phase 1 IR already reserves the enum hooks; Phase 2 activates them:
- **Entry & Builtins:** `/// @compute @bgpu.workgroup_size(x, y, z)` with `global_invocation_id`, `local_invocation_id`, `workgroup_id`, `num_workgroups`, `local_invocation_index`. Default workgroup budget ≤ **128 invocations** (e.g. `8×8` or `64×1×1`) for GLES 3.1 portability (256 on Metal/WebGPU).
- **Storage & Workgroup Memory:**
  - `@bgpu.storage(read)` / `@bgpu.storage(read_write)` slices `[T]` with canonical **std430-compatible layout** (natural align for scalar/vec2/vec4, 16-byte align for vec3, explicit length uniform for MSL parity).
  - `@bgpu.workgroup mut tile: [u32; 64]` (safe mobile shared-memory cap: **16 KB** per workgroup).
- **Barriers & 32-bit Atomics:**
  - `bgpu.workgroup_barrier()` → MSL `threadgroup_barrier(mem_flags::mem_threadgroup)`, WGSL `workgroupBarrier()`, GLSL ES 3.10 `memoryBarrierShared(); barrier();`.
  - `bgpu.storage_barrier()` → MSL `mem_device`, WGSL `storageBarrier()`, GLSL ES 3.10 `memoryBarrierBuffer(); barrier();`.
  - `bgpu.AtomicU32` / `bgpu.AtomicI32` (`load`, `store`, `add`, `sub`, `min`, `max`, `and`, `or`, `xor`, `exchange`, `cas`) — strictly 32-bit across all backends.
- **Compiler-Emitted Binding Table:** extend the `ui.Shader` header with `binding <n> group <g> <uniform|storage_read|storage_write|texture2d|depth_compare> <name>` and `workgroup <x> <y> <z>` so WebGPU/Metal/GLES painters never need runtime reflection.
- **SPIR-V Deferral Policy:** Do **not** build a binary SPIR-V emitter in Phase 2. Metal (MSL), Android GLES 3.1 (GLSL ES 3.10), and WebGPU (WGSL) cover every active painter. Revisit SPIR-V (~2.7–4.3k LOC compute-only, ~5–8k full graphics) only if/when Vein builds an Android Vulkan door painter.

### 6.2 Platform Painter Reality & Priority Order for Protect the Blood
Measured bottlenecks in `protect-the-blood` / `life` today: `Lit` is 3,632 B inside a 4,032 B `LandNumbers` (4,768 B `GroundNumbers`) UBO rebuilt/re-uploaded per layer; lamps hard-cap at 40; `fine` mood executes up to `16 lamps × 24 occluders = 384` analytic ray-box tests per lit pixel; walkers are sorted/packed on CPU every frame; shadows are static sprites/flattened copies that don't lengthen with the hour.

**Priority order by (visual & perf value) ÷ (engineering cost):**
1. **Shadow-map depth render passes (works on ALL 3 current painters — WebGL2, Android GLES 3.0, Metal — zero compute needed):** add `Pass::Render { target: DepthTarget }` + depth-comparison texture sampling + `depth_bias` to `ui.Door` and `pkg/gpu`. Replaces flattened shadow geometry and analytic `stands[24]`/`hides[10]` occluders with true sun/lamp shadows across every platform.
2. **Clustered lighting:** compute pass (`Storage<Lamp>` + `Workgroup` cluster lists) on Metal (`metal_door_compute.inc`, ~350–600 LOC) and Android GLES 3.1 (`egl.cpp` context 3.0→3.1 + `door_gl.cpp` `GL_COMPUTE_SHADER`). On WebGL2, run a scatter-free fullscreen-quad fragment pass writing fixed-size lamp index lists into a float texture — removes the 40-lamp cap and 384-test pixel loop on every platform without blocking on a full WebGPU web rewrite.
3. **GPU frustum culling + indirect draw + stateful GPU particles:** requires `ui.Buffer` (persistent GPU storage handles), `draw_indexed_indirect`, and an explicit `dt` / `step` field in the `Door` uniform (so stateful sims pause cleanly under `holds`/`coarser`). Ships first on Metal + Android GLES 3.1, then Web once a full WebGPU web painter replaces `web/render.js` + `web/door.js`.

---

## 7. Zero-Dependency Art Pipeline Plan (`protect-the-blood/art/`)

To eliminate Python (75 files, 18,275 LOC), C (`look.c`/`fewer.c`, 147 LOC), Node (`moves/`, `workshop/forge/`), Blender cloth, and Pillow/brotli without a risky big-bang rewrite, migrate in 6 byte-verified phases under a standalone `tools/art/` Blood package (excluded from the game build):

1. **`art/moves/*.js` → Blood (1–3 days):** port 491 LOC of pose math (`rig`, `steps`, `fights`, `look`) emitting `scene/moves.gen.blood` (`TOLD: [i16; 24064]`) — and unify with `pkg/anim` so CPU poses and GPU shaders share one definition.
2. **`look.c` + `fewer.c` → Blood (3–5 days):** port the 22-line z-buffer visibility check and 125-line Garland–Heckbert quadric edge-collapse decimator; verify identical surviving triangle sets. Deletes `cc`/`ctypes`.
3. **Pure-Blood PNG encoder (1–2 weeks):** ~200 LOC over `std.compress.deflate` + PNG filters + CRC32 (note: lossless VP8L WebP is ~2.5–4k LOC if desired later; lossy WebP is out of scope — keep optional offline conversion only for final release compression if download size demands it).
4. **Core mesh + live-shape generators (`mesh`, `solid`, `quarters`, `folk`, `iron`, `heavies`, `mages`, `engines`, `skeleton`, `banners`, `undergrowth`):** port family by family, byte-diffing emitted `assets/solids/*.v/.i` and `assets/folk/*` against current committed outputs; parallelize with `std.tasks.PoolTasks`. Replace Blender `folds.npz` first with a Blood `.npz` reader, then a deterministic ~400-LOC Blood PBD/Verlet cloth drape.
5. **Bloodshot job writer & sheet packer (`job`, `pack`, `surface`, `icons`):** emit Bloodshot JSON jobs and pack atlases in pure Blood (Bloodshot's `.film` renderers are already pure Blood).
6. **Forge unification:** compile the Blood bake package to WASM so `workshop/forge` calls the exact same Blood code in-browser, deleting the 2.4k-LOC JS mirror.

---

## 8. Concrete Implementation Roadmap & Verification Gates

| Milestone | Deliverable | Verification Gate |
|---|---|---|
| **M1: Prelude & Frontend** | `pkg/gpu_dsl` (~150 LOC) + `pkg/shader` lexer, parser, arena AST, sema, layout, IR (`caps: []`) | `blood check` & `blood test` pass on `minimap`, `figures`, and `cluster_lights` prototypes; layout unit tests match every offset in `life/numbers.part.wgsl` (`LandNumbers` 4032 B, `Lit` 3632 B) and `vein/cli/shaders_tests.blood` |
| **M2: GLSL + MSL + WGSL Backends** | `emit/glsl.blood`, `emit/msl.blood`, `emit/wgsl.blood`, `driver.blood`, `uniform.blood`, `callgraph.blood` | All 6 Vein proof shaders compile via `xcrun -sdk macosx metal -c` (0 warnings/errors), pass `vein test cli`, and pass `sh scripts/test/door-test.sh web mac sim` (26-row pixel parity within 10/255 tolerance) |
| **M3: Vein Integration & Corpus Port** | Wire `pkg/shader` into `vein/cli/shaders.blood` (supporting `.shader.blood` beside `.wgsl` during migration); port `life/` (33 files) + `protect-the-blood/scene/` (11 files); delete `bnaga` from `vein` | Differential pixel test vs old `bnaga` output on `protect-the-blood`; zero `bnaga` references left in `vein` / CI; compile time for all 32 programs in low tens of ms |
| **M4: Generic Game State Machine** | `pkg/anim` (`Blend`, `Machine<S, P>`, `LayerStack`, `Cue`, `PackedAnim`) + Blood shader demo (material FX transitions + instanced GPU crowd blending + morph target) | Zero-alloc `@budget(max_heap_allocs: 0)` tests; deterministic seek/replay tests; live Metal + WebGL2 demo animating shader states & model poses |
| **M5: Shadow Maps & Phase 2 Compute** | Door depth-target pass (WebGL2/GLES/Metal) → Phase 2 IR (`@compute`, `Storage`, `Workgroup`, barriers, 32-bit atomics) → Metal + GLES 3.1 compute painters + WebGL2 clustered-lighting fragment pass | Shadow-map + clustered-lighting conformance tests; `Gpu.Sim` + Metal + Android GLES 3.1 readback parity fixtures |
| **M6: Pure-Blood Art Pipeline** | Phased `tools/art/` port (`moves` → `look`/`fewer` → PNG → `solid`/`folk`/`iron` → `pack` → WASM forge) | Byte/pixel parity harness against existing committed `assets/` |
