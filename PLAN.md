# bgpu — Master Implementation Plan

**Role of this document:** the single source of truth for a swarm of parallel Muse Ember 1.1
implementation agents. Every agent owns **100% disjoint files per wave** (see §4 ownership tables).
Any signature written in §5 is **frozen**: downstream agents compile against it on the first try.
If a signature absolutely must change, only the agent who owns the defining file may change it, and
only in the wave that owns that file; the change must be recorded in that agent's wave report.

**Hard constraints (all waves, no exceptions):**

- All work stays inside `bgpu/`. **Zero edits** to `protect-the-blood`, `life`, `vein`, `sinew`,
  or anything else outside this package.
- Package stays pure Blood, zero external dependencies: `caps: []`, `test_caps: [.Fs, .Process, .Env]`
  (unchanged from the live `package.blood` read at planning time).
- No `glslc`/`shaderc`/`naga`/Metal toolchain *runtime* dependency in shipped code: SPIR-V and HLSL are
  emitted by pure Blood (`compiler/emit/spirv.blood`, `compiler/emit/hlsl.blood`). External validators
  (`spirv-val`, `glslangValidator`, `naga`, `xcrun metal`) are **test-only, skip-if-absent**.
- Live baseline this plan was written against: batches `dsl, anim, ir, front, check, emit, api, host,
  tests`; 34 `.blood` files; `HostAbi.glsl_remap_z` referenced only in `compiler/ir/ir.blood` and
  `compiler/emit/glsl.blood:1719`; `auto_msl_plans` fail-open production path at
  `compiler/emit/msl.blood:2179,2194`; `reconcile_msl` already exists fail-closed at
  `compiler/check/layout.blood:251` but is not wired into production emission.

---

## 1. Final `bgpu/package.blood` (Wave 1, agent W1-A is its sole writer)

```blood
/// `bgpu`: zero-dependency pure-Blood GPU shader DSL, multi-backend shader compiler
/// (GLSL ES 3.00/3.10, MSL, WGSL, SPIR-V 1.3, HLSL SM6.0), generic zero-alloc animation &
/// shader state machine, 3D scene/mesh/render-graph batches, and opt-in host ABI adapters
/// (e.g. Vein Door).
Package {
    name: "bgpu"
    caps: []
    test_caps: [.Fs, .Process, .Env]
    batches: [
        Batch { name: "dsl",     include: ["dsl/*.blood"],     exclude: ["dsl/*_tests.blood"] }
        Batch { name: "anim",    include: ["anim/*.blood"],    exclude: ["anim/*_tests.blood"] }
        Batch { name: "scene3d", include: ["scene3d/*.blood"], exclude: ["scene3d/*_tests.blood"] }
        Batch { name: "graph",   include: ["graph/*.blood"],   exclude: ["graph/*_tests.blood"] }
        Batch { name: "ir",      include: ["compiler/ir/*.blood"] }
        Batch { name: "mesh",    include: ["mesh/*.blood"],    exclude: ["mesh/*_tests.blood"] }
        Batch { name: "front",   include: ["compiler/front/*.blood"], exclude: ["compiler/front/*_tests.blood"] }
        Batch { name: "check",   include: ["compiler/check/*.blood"], exclude: ["compiler/check/*_tests.blood"] }
        Batch { name: "emit",    include: ["compiler/emit/*.blood"],  exclude: ["compiler/emit/*_tests.blood"] }
        Batch { name: "api",     include: ["compiler/*.blood"],       exclude: ["compiler/*_tests.blood"] }
        Batch { name: "host",    include: ["host/*.blood"],    exclude: ["host/*_tests.blood"] }
        Batch { name: "shaders", include: ["shaders/*.blood"], exclude: ["shaders/*_tests.blood"] }
        Batch { name: "tests",   marks: [.Test, .Leaf], include: ["**/*_tests.blood"] }
    ]
}
```

**DAG (dependency order, zero cycles):**
`dsl < anim < scene3d < graph` and `scene3d < mesh`; compiler chain `ir < front < check < emit < api`;
`mesh` depends on `scene3d` + `ir` (diagnostics only); `host` and `shaders` are leaves over
`dsl/anim/scene3d/mesh`; `tests` depends on everything. To keep the graph acyclic by construction:
`graph` must **not** import `shader_ir` (it defines its own `GDiag`, §5.4) and `anim` must **not**
import `scene3d` (quaternion helpers are private `simd<f32,4>` lane math inside `anim/blend.blood`).
`scene3d` is the only batch allowed to bridge `anim` bone quaternions and `gpu` vectors.

Note: `Batch { name: "shaders", ... }` files are simultaneously (a) host-compilable Blood modules
(CPU truth for `blood test`) and (b) shader source text fed to `bgpu.compile` in tests
(same dual-life pattern as the existing `bgpu.*` stubs). Their entry functions use `/// @vertex` /
`/// @fragment` / `/// @compute` doc pragmas exactly like existing front-end test sources.

---

## 2. Wave map at a glance

| Wave | Agents | Lands |
|---|---|---|
| **1 — Contracts + independent batches** | W1-A IR/package, W1-B DSL, W1-C Anim, W1-D Scene3D, W1-E Graph | Frozen IR/DSL contracts (additive), all anim P0+P1, brand-new `scene3d/` and `graph/` |
| **2 — Compiler upgrades + mesh** | W2-A Front, W2-B Check, W2-C GLSL/WGSL, W2-D MSL, W2-E SPIR-V, W2-F HLSL, W2-G Mesh | C1–C14 fixes, `spirv.blood`, `hlsl.blood`, `reflect.blood`, brand-new `mesh/` |
| **3 — Shaders + API + E2E** | W3-A Shaders, W3-B API/E2E | 5 real 3D shaders + `common.blood`, `CompiledShader` SPIR-V/HLSL/bindings, full external-validator E2E |

Waves are sequential barriers: Wave *N+1* agents must not start until the Wave *N* gate (§6) is green.

---

## 3. Cross-wave migration rule for `HostAbi.glsl_remap_z` (read before Wave 1/2)

Verified: `glsl_remap_z` is read in exactly one place (`emit/glsl.blood:1719`) and set in one place
(`HostAbi.vein_door()`). To keep the Wave 1 gate green while Wave 2 agents are still working:

- **Wave 1 (W1-A):** add `depth_range` + `glsl_es_version` as *authoritative* new fields; keep
  `glsl_remap_z` but mark it `/// DEPRECATED (Wave 1 only)`. `vein_door()` sets both
  `depth_range: .NegOneToOne` and `glsl_remap_z: true`; `generic()` sets `depth_range: .ZeroToOne`.
- **Wave 2 (W2-C, sole Wave-2 owner of `ir.blood`):** switch `glsl.blood:1719` to `depth_range`,
  then delete the `glsl_remap_z` field and its initializer in `ir.blood`. No other file references it.

---

## 4. Wave assignments (exact file ownership — disjoint within each wave)

### Wave 1 — contracts + independent batches

| Agent | Owns (may edit/create) | Must NOT touch | Deliverables |
|---|---|---|---|
| **W1-A IR + package** | `compiler/ir/ir.blood`, `package.blood` | everything else | §5.1 IR additions (additive; `glsl_remap_z` kept-deprecated per §3); final `package.blood` per §1 |
| **W1-B DSL** | `dsl/gpu.blood`, `dsl/gpu_dsl_tests.blood` | everything else | `bgpu.Mat3/Mat4`, `bgpu.DepthSampler`, `bgpu.TexCube`, `sample_depth_compare(_level)`, `inversesqrt`, `all/any`, `x2/y2` drift fix (§5.2) |
| **W1-C Anim** | `anim/blend.blood`, `anim/ease.blood`, `anim/layers.blood`, `anim/machine.blood`, `anim/anim_tests.blood`; **new** `anim/blendspace.blood`, `anim/inertial.blood`, `anim/pose.blood` | everything else | P0 quat fixes + `PackedAnim.mode`, Spring fix, cached durations, `Params`/guards/`exit_phase`, `BlendSpace1D/2D`, `Inertializer`, `AnimPose` (§5.3) |
| **W1-D Scene3D** | **new** `scene3d/mat4.blood`, `scene3d/quat.blood`, `scene3d/transform.blood`, `scene3d/camera.blood`, `scene3d/bounds.blood`, `scene3d/ray.blood`, `scene3d/scene.blood`, `scene3d/scene3d_tests.blood` | everything else | `Mat4`, `Quat`, `Transform3D`, `Camera3D`, `OrbitCam`, `Aabb`, `Frustum`, `Ray`, `Scene` (§5.3) |
| **W1-E Graph** | **new** `graph/graph.blood`, `graph/allocate.blood`, `graph/driver.blood`, `graph/verify.blood`, `graph/graph_tests.blood` | everything else | Data-driven `RenderGraph`, Kahn topo + dead-pass culling, hazard checks, transient aliasing, transitions, `Driver` trait + `DriverSim` + `verify_sim` (§5.4) |

W1-D/W1-E compile against the frozen §5.3/§5.4 signatures in this plan (not against each other's
in-progress files) — that is what makes Wave 1 parallel-safe. Namespace: `scene3d`, `render_graph`.

### Wave 2 — compiler upgrades + mesh

| Agent | Owns (may edit/create) | Must NOT touch | Deliverables |
|---|---|---|---|
| **W2-A Front** | `compiler/front/lexer.blood`, `parser.blood`, `ast.blood`, `lower.blood`, `source.blood`, `front.blood`, `front_tests.blood` | everything else | §5.5 front fixes; fills `Module.sources`; lowers every new `bgpu.*` symbol per the §5.5 table; rejects `..base`, handles-in-uniforms, substring-pragma false positives |
| **W2-B Check** | `compiler/check/layout.blood`, `uniform.blood`, `callgraph.blood`, `validate.blood`, `check_tests.blood`; **new** `check/reflect.blood` | everything else | C1–C4 layout single-truth, C5–C7 uniformity (§5.6); `reflect(m, abi) -> BindingTable` |
| **W2-C GLSL/WGSL** | `compiler/emit/glsl.blood`, `wgsl.blood`, `names.blood`, `emit.blood`, `emit_tests.blood`, `host/vein_bundle.blood`; plus the §3 `glsl_remap_z` removal in `compiler/ir/ir.blood` (sole Wave-2 ir owner) | everything else | `DepthRange` epilogue, `glsl_es_version` header, WGSL switch-default diag, Door `\n` header fix, `FragCoord`/compare-sample codegen |
| **W2-D MSL** | `compiler/emit/msl.blood`; **new** `compiler/emit/msl_tests.blood` | everything else | Wire `reconcile_msl` fail-closed into `emit_msl_with`; `_sh_ff`; array-crossing; Vein slot 1-vs-3 collision fix (§5.6) |
| **W2-E SPIR-V** | **new** `compiler/emit/spirv.blood`, `compiler/emit/spirv_tests.blood` | everything else | Binary SPIR-V 1.3 emitter + built-in `spirv_verify` (§5.7) |
| **W2-F HLSL** | **new** `compiler/emit/hlsl.blood`, `compiler/emit/hlsl_tests.blood` | everything else | SM 6.0 HLSL emitter, vertex/fragment/compute (§5.7) |
| **W2-G Mesh** | **new** `mesh/mesh.blood`, `mesh/builders.blood`, `mesh/glb.blood`, `mesh/mesh_tests.blood` | everything else | `StaticMesh/SkinnedMesh/PackedMesh` (48 B / 60 B), procedural builders, Lengyel tangents, pure-Blood `.glb` loader (§5.8) |

Namespace for all Wave-2 compiler files stays `shader_emit` / `shader_check` / `shader_front` as today;
new mesh files use `namespace mesh`. W2-B's `reflect.blood` and W2-D's slot map must agree via the
frozen slot table in §5.6 (both agents implement from the plan, neither imports the other's in-progress file).

### Wave 3 — shaders + API + E2E

| Agent | Owns (may edit/create) | Must NOT touch | Deliverables |
|---|---|---|---|
| **W3-A Shaders** | **new** `shaders/common.blood`, `shaders/pbr_lit.blood`, `shaders/skinned_pbr.blood`, `shaders/shadow_depth.blood`, `shaders/tonemap_post.blood`, `shaders/skybox.blood`, `shaders/shaders_tests.blood` | everything else | 5 real 3D shaders wired to `bgpu.anim.SurfaceFx`/`BonePose` layouts; CPU-tested via `bgpu.*` stubs (§5.9) |
| **W3-B API + E2E** | `compiler/api.blood`, `compiler/e2e_tests.blood`, **new** `compiler/external_tests.blood` | everything else | `CompiledShader.{spirv_*,hlsl_*,bindings}`; external-validator E2E (Metal/GLSL/SPIR-V/WGSL/HLSL-if-available) incl. compiling all Wave-3 shaders through `bgpu.compile` |

W3-A may start once the Wave 2 gate is green (it needs W2-A front lowering + W1-B DSL + W1-C anim
layouts). W3-B's shader-E2E test reads shader files from disk (`std.sys.read_text`, the same syscalls
already used in `compiler/e2e_tests.blood:6-27`) with paths relative to the package root
(`shaders/pbr_lit.blood`, …) and `SourceFile { name, text }` per `compiler/front/source.blood:5`.
If `blood test` is invoked from a different cwd, W3-B must resolve via the leading path that works
and assert non-empty text (fail loudly, never silently skip).

---

## 5. Frozen public API at every cross-batch boundary

Conventions (match existing code): free functions named `Type.method(first: Type, …)`; `mut` only where
the value is mutated; strings are `str`; diagnostics are `bgpu.ir.Diagnostic` except in `graph`
(own `GDiag`) as noted.

### 5.1 IR (`namespace shader_ir`, file `compiler/ir/ir.blood`) — W1-A, additive in Wave 1

```blood
pub enum DepthRange { ZeroToOne, NegOneToOne }          // NEW; authoritative from Wave 1
pub enum Builtin { …, FragCoord }                        // append FragCoord (keep existing order)
pub enum Intrinsic { …, TextureSampleCompare, TextureSampleCompareLevel }  // append in Textures group
pub enum PackedKind { …, Snorm16 }                       // append; packed_scalar_bytes=2, packed_name="snorm16"

pub struct Module {
    // …existing fields…
    pub sources: Vec<str> = []                           // NEW: source file names, index = Span.file
}

pub struct HostAbi {
    pub depth_range: DepthRange = .ZeroToOne             // NEW, authoritative
    pub glsl_es_version: u32 = 300u32                    // NEW (300 ES; compute forces ≥310 at emit)
    pub glsl_remap_z: bool = false                       // DEPRECATED Wave-1 only; W2-C deletes (§3)
    // …existing fields unchanged…
}
// HostAbi.generic():    depth_range .ZeroToOne,    glsl_es_version 300, glsl_remap_z false
// HostAbi.vein_door():  depth_range .NegOneToOne,  glsl_es_version 300, glsl_remap_z true (until W2-C)

pub struct BindingEntry {
    pub name: str
    pub space: Space
    pub group: u32 = 0u32
    pub binding: u32 = 0u32
    pub ty: TypeId
    pub struct_: Option<StructId> = .None
    pub access: Access = .Read
    pub layout_size: u32 = 0u32        // compute_layout size for Uniform/Storage struct globals, else 0
    pub layout_align: u32 = 0u32
    pub glsl_name: str = ""            // post-ABI-mangle uniform/texture name (suffixes, picture<n>)
    pub msl_buffer: u32 = 0u32         // effective Metal slots after abi mapping (§5.6 table)
    pub msl_texture: u32 = 0u32
    pub msl_sampler: u32 = 0u32
}
pub struct BindingTable { pub entries: Vec<BindingEntry> = [] }
```

`DepthRange` replaces the *meaning* of `glsl_remap_z`: `.NegOneToOne` ⇔ old `true`.
`shader_front` (W2-A) fills `Module.sources[i]` from `SourceFile.name` in file order so
`Span.file` indexes it. All other existing IR shapes are unchanged in Wave 1.

### 5.2 DSL (`namespace gpu`, file `dsl/gpu.blood`) — W1-B

```blood
// Mat3: column-major, columns are bgpu.Vec3. Mat4: column-major, columns simd<f32,4>.
pub struct Mat3 { pub c0: Vec3, pub c1: Vec3, pub c2: Vec3 }
pub fn Mat3.new(c0: Vec3, c1: Vec3, c2: Vec3) -> Mat3
pub fn Mat3.cols(a: f32, b: f32, c: f32, d: f32, e: f32, f: f32, g: f32, h: f32, i: f32) -> Mat3 // col-major
pub fn Mat3.identity() -> Mat3
pub fn Mat3.mul_vec3(m: Mat3, v: Vec3) -> Vec3
pub fn Mat3.mul_vec4(m: Mat3, v: simd<f32, 4>) -> simd<f32, 4>   // xyz via mul_vec3, w copied through
pub fn Mat3.mul(m: Mat3, n: Mat3) -> Mat3                        // apply n, then m
pub fn Mat3.transpose(m: Mat3) -> Mat3
pub fn mul_vec3(m: Mat3, v: Vec3) -> Vec3                        // free alias, mirrors Mat2 style

pub struct Mat4 { pub c0: simd<f32, 4>, pub c1: simd<f32, 4>, pub c2: simd<f32, 4>, pub c3: simd<f32, 4> }
pub fn Mat4.new(c0: simd<f32, 4>, c1: simd<f32, 4>, c2: simd<f32, 4>, c3: simd<f32, 4>) -> Mat4
pub fn Mat4.cols(a: f32, b: f32, c: f32, d: f32, e: f32, f: f32, g: f32, h: f32,
                 i: f32, j: f32, k: f32, l: f32, m: f32, n: f32, o: f32, p: f32) -> Mat4 // col-major
pub fn Mat4.identity() -> Mat4
pub fn Mat4.mul_vec4(m: Mat4, v: simd<f32, 4>) -> simd<f32, 4>
pub fn Mat4.mul_vec3(m: Mat4, v: Vec3) -> Vec3                   // w=1, NO perspective divide
pub fn Mat4.mul_vec3_projective(m: Mat4, v: Vec3) -> Vec3        // w=1 WITH divide (w==0 -> xyz undivided)
pub fn Mat4.mul(m: Mat4, n: Mat4) -> Mat4
pub fn Mat4.transpose(m: Mat4) -> Mat4

pub struct DepthSampler { pub comparison: bool = true }
pub fn DepthSampler.depth() -> DepthSampler                      // { comparison: true }
// CPU truth: 1.0 when ref_depth <= sampled depth, else 0.0 (matches texture() on *Shadow samplers)
pub fn sample_depth_compare(t: DepthTex2D, s: DepthSampler, uv: simd<f32, 2>, ref_depth: f32) -> f32
pub fn sample_depth_compare_level(t: DepthTex2D, s: DepthSampler, uv: simd<f32, 2>, ref_depth: f32, level: f32) -> f32

pub struct TexCube { pub wide: u32 = 256u32, pub high: u32 = 256u32, pub fill: [f32; 4] = [1.0, 1.0, 1.0, 1.0] }
pub fn TexCube.new(wide: u32, high: u32, fill: [f32; 4]) -> TexCube
pub fn TexCube.white() -> TexCube
pub fn sample_cube(t: TexCube, s: Sampler, dir: Vec3) -> simd<f32, 4>
pub fn sample_cube_level(t: TexCube, s: Sampler, dir: Vec3, level: f32) -> simd<f32, 4>

pub fn inversesqrt(x: f32) -> f32          // CPU: x>0 ? 1/sqrt(x) : 0
pub fn inversesqrt3(v: Vec3) -> Vec3       // component-wise
pub fn all(v: simd<f32, 4>) -> bool        // all lanes != 0.0
pub fn any(v: simd<f32, 4>) -> bool        // any lane  != 0.0
pub fn all2(v: simd<f32, 2>) -> bool
pub fn any2(v: simd<f32, 2>) -> bool
```

Also in W1-B scope (existing-file fixes, same file): `x2`/`y2` must match the front-end swizzle
semantics exactly (`.xy`/`.zw` — document and test both); keep the existing `bgpu.fract` doc warning.
`std.f32.fract` misuse diagnostics and whole-vector `.to_f32()` width preservation are **front-end**
work (W2-A, §5.5), not DSL stubs.

### 5.3 `anim` (W1-C) and `scene3d` (W1-D) — CPU math layer

**anim P0 fixes (exact semantics, all in existing files unless noted):**

- `anim/blend.blood` — private lane helpers `q_dot/q_neg/q_norm/q_mul/q_nlerp(a,b,t)` over
  `simd<f32,4>` quats `(x,y,z,w)`. `q_nlerp`: clamp `t` to `[0,1]`; if `dot(a,b) < 0` use `-b`
  (shortest-path hemisphere flip); lerp then renormalize; if either quat has squared length `< 1e-12`
  fall back to the other (identity if both degenerate).
- `BonePose.blend` / `Blend for BonePose` / `BonePose.blend_masked`: per-bone `q_nlerp` (root stays
  component lerp). `blend_masked` keeps its clamp-`t` contract.
- `BonePose.add_delta(base, delta, weight)`: per bone `result = normalize(base_q ⊗ slerp(identity_q,
  delta_q, weight))` — Hamilton product, `weight` unclamped; root = `base.root + delta.root*weight`.
  `BonePose.add(a,b)` ≡ `add_delta(a, b, 1.0)` redefined accordingly (delta operand is a *delta pose*).
- `BonePose.scale(delta, weight)`: per bone `slerp(identity_q, delta_q, weight)`; root scaled.
- **`BonePose.zero()` semantics change:** bone quats become identity `(0,0,0,1)`, root zero — i.e.
  `zero()` is now the additive-neutral delta (`add_delta(base, zero(), w) == base` for all `w`).
  Add alias `BonePose.neutral_delta() -> BonePose` returning `zero()`. W1-C updates `PoseStack.new`
  docs/tests in the same wave (it owns `layers.blood` + `anim_tests.blood`). This is an intentional
  breaking-semantics fix; no other wave may rely on the old all-zero-quat meaning.
- `anim/ease.blood` — `spring()`: split into private `spring_raw(c,k,t)` (existing closed forms, no
  endpoint snap) and public `spring` = `t>=1 ? 1 : (d = spring_raw(c,k,1.0); d > 1e-6 ? clamp-ish
  spring_raw(c,k,t)/d : t)`. Renormalization removes the low-stiffness discontinuity at `t→1` while
  preserving underdamped overshoot shape. `Ease.eval` routing unchanged.
- `anim/machine.blood` — `PackedAnim` gains `pub mode: u8 = 0u8`. Mode bits frozen:
  `PACKED_ANIM_MODE_LOOPING = 1` (curr clip loops), `PACKED_ANIM_MODE_TRUNCATED = 2` (a state id
  exceeded 255). `encode_le_16`: state bytes **saturate** at 255 (never wrap) and set TRUNCATED when
  saturation occurred; byte 2 = mode, byte 3 = 0 (was reserved — wire-compatible for non-truncating
  records whose mode was previously written as 0). New
  `PackedAnim.encode_le_16_checked(a) -> Option<[u8; 16]>` returns `.None` if either state id > 255.
  `decode_le_16` returns the stored mode. `Machine` gains cached `pub prev_dur_s: f32 = 0.0` and
  `pub curr_dur_s: f32 = 0.0`: `advance()` stores `curr_dur_s`; at every transition start/promotion
  `prev_dur_s := (previous curr_dur_s)`. New `Machine.pack_cached(m, prev_id, curr_id) -> PackedAnim`
  uses the cached durations and sets LOOPING from a new `looping` — no: looping is per-`advance`
  call; cache it too as `pub curr_looping: bool = false`, set in `advance`. Existing `pack()` signature
  unchanged (delegates with explicit durations, mode computed the same way). Existing `advance`
  signature unchanged (compat).
- `Params` + guards (in `machine.blood`): 
  ```blood
  pub struct Params { pub f: [f32; 8], pub b: [bool; 8], pub trig: [u32; 8] } // Copy, zero-init via Params.zero()/new()
  pub fn Params.zero() -> Params
  pub fn Params.fire(mut p: Params, index: u64)        // trig[i] += 1 (bounds-clamped)
  pub fn Params.consume(mut p: Params, index: u64) -> bool  // true once if trig[i]>0, then clears
  ```
  `Transition` gains Copy fields `pub exit_phase: f32 = -1.0` (`-1` = any phase),
  `pub guard_param: i32 = -1` (`-1` = no param guard), `pub guard_min: f32 = 0.0`,
  `pub guard_is_trigger: bool = false`. New
  `Machine.request_guarded(mut m, next, tr, current_pose, params: Params, curr_phase: f32) -> bool`
  returns `false` (and changes nothing, including not queueing) when `exit_phase >= 0 && curr_phase <
  exit_phase`, or a float guard `params.f[guard_param] < guard_min`, or a trigger guard with
  `trig[guard_param] == 0` (trigger guards do not consume). `Machine.request` delegates with
  `Params.zero()` and phase `0.0` (all default transitions pass).
- Sync-group alignment: `Machine.phase_aligned(m, beat: f32) -> f32` = current phase snapped to the
  `beat` grid using cached `curr_dur_s` (`0` if `beat <= 0` or no duration cached).

**anim P1 additions (new files, same agent):**

```blood
// anim/blendspace.blood
pub struct BlendSpace1D<P: Blend + Copy> { pub points: Vec<f32>, pub poses: Vec<P> }
pub fn BlendSpace1D.new(points: Vec<f32>, poses: Vec<P>) -> BlendSpace1D<P>   // equal lens required
pub fn BlendSpace1D.sample1d(bs: BlendSpace1D<P>, x: f32) -> P               // clamps to ends
pub struct BlendSpace2D<P: Blend + Copy> { pub xs: Vec<f32>, pub ys: Vec<f32>, pub grid: Vec<P> } // grid = xs*ys, row-major y
pub fn BlendSpace2D.sample2d(bs: BlendSpace2D<P>, x: f32, y: f32) -> P        // bilinear, clamps

// anim/inertial.blood — zero-alloc exponential smoothing
pub struct Inertializer { pub prev: BonePose, pub half_life_s: f32 }
pub fn Inertializer.new(pose: BonePose, half_life_s: f32) -> Inertializer
pub fn Inertializer.snap(mut iz: Inertializer, target: BonePose)
pub fn Inertializer.update(mut iz: Inertializer, target: BonePose, dt_s: f32) -> BonePose
//   alpha = half_life>0&&dt>0 ? 1-exp(-dt*ln2/half_life) : 1 ; result = BonePose.blend(prev,target,alpha); prev=result
pub struct InertializerFx { pub prev: SurfaceFx, pub half_life_s: f32 }       // same trio for SurfaceFx

// anim/pose.blood
pub struct AnimPose { pub bone: BonePose, pub fx: SurfaceFx, pub morph: MorphWeights }
impl Blend for AnimPose
pub fn AnimPose.new(bone: BonePose, fx: SurfaceFx, morph: MorphWeights) -> AnimPose
pub fn AnimPose.rest() -> AnimPose                    // identity bones, clean fx, intact morph
pub fn root_delta_pose(a: BonePose, b: BonePose) -> BonePose
//   identity quats; root = b.root - a.root component-wise (pure root-motion extraction)
```

**scene3d (`namespace scene3d`, all new files; vectors are `bgpu.Vec3`, 4-vectors `simd<f32,4>`):**

```blood
// mat4.blood — column-major Mat4, column-vector convention M*v, translation in c3.xyz
pub struct Mat4 { pub c: [simd<f32, 4>; 4] }
pub fn Mat4.new(c0, c1, c2, c3: simd<f32, 4>) -> Mat4
pub fn Mat4.identity() -> Mat4
pub fn Mat4.mul(a: Mat4, b: Mat4) -> Mat4                 // apply b first, then a
pub fn Mat4.mul_vec4(m: Mat4, v: simd<f32, 4>) -> simd<f32, 4>
pub fn Mat4.mul_vec3(m: Mat4, v: bgpu.Vec3) -> bgpu.Vec3    // w=1, no divide
pub fn Mat4.mul_dir(m: Mat4, v: bgpu.Vec3) -> bgpu.Vec3     // w=0
pub fn Mat4.mul_point(m: Mat4, v: bgpu.Vec3) -> bgpu.Vec3   // w=1 with divide
pub fn Mat4.transpose(m: Mat4) -> Mat4
pub fn Mat4.determinant(m: Mat4) -> f32
pub fn Mat4.inverse(m: Mat4) -> Option<Mat4>              // None when |det| < 1e-12
pub fn Mat4.from_quat(q: Quat) -> Mat4
pub fn Mat4.to_gpu(m: Mat4) -> bgpu.Mat4
pub fn Mat4.from_gpu(m: bgpu.Mat4) -> Mat4
pub fn Mat4.perspective(fov_y_rad: f32, aspect: f32, near: f32, far: f32, mode: DepthMode) -> Mat4
pub fn Mat4.perspective_reverse_z(fov_y_rad, aspect, near, far) -> Mat4  // == .ReverseZ form
pub fn Mat4.perspective_zero_to_one(fov_y_rad, aspect, near, far) -> Mat4
pub fn Mat4.ortho(left, right, bottom, top, near, far: f32, mode: DepthMode) -> Mat4
pub fn Mat4.look_at(eye: bgpu.Vec3, target: bgpu.Vec3, up: bgpu.Vec3) -> Mat4
pub fn Mat4.translation(v: bgpu.Vec3) -> Mat4
pub fn Mat4.scaling(v: bgpu.Vec3) -> Mat4

// quat.blood — (x,y,z,w), Hamilton convention
pub struct Quat { pub x: f32, pub y: f32, pub z: f32, pub w: f32 }
pub fn Quat.identity() -> Quat
pub fn Quat.from_axis_angle(axis: bgpu.Vec3, rad: f32) -> Quat
pub fn Quat.from_euler_xyz(rad: bgpu.Vec3) -> Quat          // intrinsic X then Y then Z application order documented in file
pub fn Quat.mul(a: Quat, b: Quat) -> Quat                  // Hamilton a⊗b: applies b, then a
pub fn Quat.conj(q: Quat) -> Quat
pub fn Quat.inverse_unit(q: Quat) -> Quat                  // conjugate (unit quats only; renormalize first)
pub fn Quat.normalize(q: Quat) -> Quat                     // degenerate -> identity
pub fn Quat.dot(a: Quat, b: Quat) -> f32
pub fn Quat.slerp(a: Quat, b: Quat, t: f32) -> Quat        // shortest path (hemisphere flip), t clamped
pub fn Quat.nlerp(a: Quat, b: Quat, t: f32) -> Quat        // flip + lerp + renormalize, t clamped
pub fn Quat.rotate_vec3(q: Quat, v: bgpu.Vec3) -> bgpu.Vec3
pub fn Quat.to_mat4(q: Quat) -> Mat4
pub fn Quat.to_axis_angle(q: Quat) -> (bgpu.Vec3, f32)
pub fn Quat.from_bone_vec4(v: simd<f32, 4>) -> Quat        // interop with bgpu.anim.BonePose lanes
pub fn Quat.to_bone_vec4(q: Quat) -> simd<f32, 4>

// transform.blood
pub enum DepthMode { ReverseZ, ZeroToOne, NegOneToOne }
pub struct Transform3D { pub pos: bgpu.Vec3, pub rot: Quat, pub scale: bgpu.Vec3 }
pub fn Transform3D.identity() -> Transform3D
pub fn Transform3D.from_pos(pos: bgpu.Vec3) -> Transform3D
pub fn Transform3D.compose(outer: Transform3D, inner: Transform3D) -> Transform3D // apply inner, then outer
pub fn Transform3D.local_matrix(t: Transform3D) -> Mat4    // T * R * S
pub fn Transform3D.decompose(m: Mat4) -> Transform3D
pub fn Transform3D.transform_point(t: Transform3D, p: bgpu.Vec3) -> bgpu.Vec3
pub fn Transform3D.transform_dir(t: Transform3D, d: bgpu.Vec3) -> bgpu.Vec3
pub fn Transform3D.inverse(t: Transform3D) -> Transform3D

// bounds.blood
pub struct Aabb { pub min: bgpu.Vec3, pub max: bgpu.Vec3 }
pub fn Aabb.empty() -> Aabb                                // min=+inf sentinel; is_empty := min.x > max.x
pub fn Aabb.is_empty(a: Aabb) -> bool
pub fn Aabb.union(a: Aabb, b: Aabb) -> Aabb                // empty acts as identity
pub fn Aabb.expand(a: Aabb, p: bgpu.Vec3) -> Aabb
pub fn Aabb.center(a: Aabb) -> bgpu.Vec3
pub fn Aabb.size(a: Aabb) -> bgpu.Vec3
pub fn Aabb.intersects(a: Aabb, b: Aabb) -> bool
pub fn Aabb.contains_point(a: Aabb, p: bgpu.Vec3) -> bool
pub fn Aabb.transform(a: Aabb, m: Mat4) -> Aabb            // 8 corners, empty stays empty
pub struct Sphere { pub center: bgpu.Vec3, pub radius: f32 }
pub struct Plane { pub n: bgpu.Vec3, pub d: f32 }           // inside: n·p + d >= 0
pub fn Plane.signed_dist(pl: Plane, p: bgpu.Vec3) -> f32
pub struct Frustum { pub planes: [Plane; 6] }              // order: L, R, B, T, Near, Far
pub fn Frustum.from_view_proj(m: Mat4) -> Frustum           // Gribb–Hartmann, planes normalized
pub fn Frustum.intersects_aabb(f: Frustum, a: Aabb) -> bool // conservative; empty Aabb -> false
pub fn Frustum.intersects_sphere(f: Frustum, s: Sphere) -> bool

// ray.blood
pub struct Ray { pub origin: bgpu.Vec3, pub dir: bgpu.Vec3 } // dir normalized by Ray.new (zero stays zero)
pub fn Ray.new(origin: bgpu.Vec3, dir: bgpu.Vec3) -> Ray
pub fn Ray.at(r: Ray, t: f32) -> bgpu.Vec3
pub fn Ray.intersect_aabb(r: Ray, b: Aabb) -> Option<f32>  // smallest t >= 0 (0 when inside)
pub fn Ray.intersect_sphere(r: Ray, s: Sphere) -> Option<f32>
pub fn Ray.intersect_plane(r: Ray, pl: Plane) -> Option<f32>
pub fn Ray.closest_point(r: Ray, p: bgpu.Vec3) -> bgpu.Vec3

// camera.blood
pub struct Camera3D { pub pos: bgpu.Vec3, pub yaw: f32, pub pitch: f32, pub fov_y_rad: f32,
                      pub aspect: f32, pub near: f32, pub far: f32 }
pub fn Camera3D.forward(c: Camera3D) -> bgpu.Vec3           // -Z rotated by yaw/pitch
pub fn Camera3D.view_matrix(c: Camera3D) -> Mat4
pub fn Camera3D.proj_matrix(c: Camera3D, mode: DepthMode) -> Mat4
pub fn Camera3D.view_proj(c: Camera3D, mode: DepthMode) -> Mat4
pub fn Camera3D.frustum(c: Camera3D, mode: DepthMode) -> Frustum
pub fn Camera3D.ray_from_ndc(c: Camera3D, ndc: simd<f32, 2>) -> Ray
pub fn Camera3D.screen_ray(c: Camera3D, px: simd<f32, 2>, viewport: simd<f32, 2>) -> Ray
pub struct OrbitCam { pub target: bgpu.Vec3, pub yaw: f32, pub pitch: f32, pub dist: f32,
                      pub fov_y_rad: f32, pub aspect: f32, pub near: f32, pub far: f32 }
pub fn OrbitCam.pos(o: OrbitCam) -> bgpu.Vec3
pub fn OrbitCam.camera(o: OrbitCam) -> Camera3D
pub fn OrbitCam.apply_drag(mut o: OrbitCam, dx_px: f32, dy_px: f32)   // 0.005 rad/px, pitch clamped ±1.45
pub fn OrbitCam.apply_wheel(mut o: OrbitCam, delta: f32)              // dist *= 1.1^-delta, clamped [0.1, 1000]

// scene.blood
pub struct SceneNode { pub name: str, pub xform: Transform3D, pub local_aabb: Aabb, pub parent: u32 } // parent = u32::MAX root
pub struct Scene { pub nodes: Vec<SceneNode> }
pub fn Scene.new() -> Scene
pub fn Scene.add(mut s: Scene, name: str, xform: Transform3D, local_aabb: Aabb, parent: u32) -> u32
pub fn Scene.world_transform(s: Scene, index: u32) -> Mat4          // walks parents, depth cap 64
pub fn Scene.world_aabb(s: Scene, index: u32) -> Aabb
pub fn Scene.visible(s: Scene, f: Frustum) -> Vec<u32>               // world-Aabb vs frustum
pub fn Scene.raycast(s: Scene, r: Ray) -> Option<(u32, f32)>        // nearest (node, t)
```

Depth-mode semantics (frozen): `ZeroToOne` → clip z ∈ [0,w] (Vulkan/Metal/WGSL);
`NegOneToOne` → z ∈ [−w,w] (legacy GL; matches `bgpu.ir.DepthRange.NegOneToOne`);
`ReverseZ` → zero-to-one with near/far swapped in the standard reversed form (depth 1 at near).
W1-D and W2-C must produce *identical* mappings for the two shared modes; scene3d tests pin the
near/far NDC values.

### 5.4 Render graph (`namespace render_graph`, all new) — W1-E

```blood
pub struct GDiag { pub message: str, pub pass: u32 = 0u32, pub is_error: bool = true }
pub enum Format { Rgba8, Rgba16F, Rg16F, R32F, Depth32F, Depth24 }
pub enum TargetKind { Color, Depth, Storage }
pub enum AccessKind { Read, Write, ReadWrite }
pub enum PassKind { Render, ShadowDepth, Compute, Copy, Present }
pub enum TargetState { Undefined, ColorWrite, DepthWrite, SampledRead, StorageRead, StorageWrite, TransferRead, Present }

pub struct TargetDesc {
    pub name: str, pub kind: TargetKind, pub format: Format,
    pub wide: u32, pub high: u32, pub samples: u32 = 1u32,
    pub external: bool = false              // swapchain/screen target: never culled/aliased
}
pub struct TargetUse { pub target: u32, pub access: AccessKind }
pub struct PassDesc {
    pub name: str, pub kind: PassKind,
    pub reads: Vec<TargetUse> = [], pub writes: Vec<TargetUse> = [],
    pub shader: u32 = 0u32,                  // opaque host shader handle
    pub mesh: u32 = 0u32,                    // opaque host mesh handle (Render/ShadowDepth)
    pub groups: [u32; 3] = [1u32, 1u32, 1u32] // compute dispatch groups
}
pub struct RenderGraph { pub targets: Vec<TargetDesc>, pub passes: Vec<PassDesc> }
pub fn RenderGraph.new() -> RenderGraph
pub fn RenderGraph.add_target(mut g: RenderGraph, d: TargetDesc) -> u32
pub fn RenderGraph.add_pass(mut g: RenderGraph, p: PassDesc) -> u32

pub struct Transition { pub target: u32, pub from_pass: u32, pub to_pass: u32,
                        pub from_state: TargetState, pub to_state: TargetState }
pub struct Allocation { pub target: u32, pub slot: u32, pub offset_bytes: u32, pub size_bytes: u32 }
pub struct CompiledGraph {
    pub order: Vec<u32> = [],          // topo-sorted live pass indices
    pub culled: Vec<bool> = [],        // per original pass index
    pub transitions: Vec<Transition> = [],
    pub allocations: Vec<Allocation> = [],
    pub diagnostics: Vec<GDiag> = [],
}
pub fn topo_sort(g: RenderGraph) -> (Vec<u32>, Vec<GDiag>)        // Kahn; cycle -> error diag naming a pass in the cycle
pub fn cull_dead_passes(g: RenderGraph) -> Vec<bool>             // live = reaches Present, a Copy/Present source read, or an external target write
pub fn hazard_check(g: RenderGraph, order: Vec<u32>) -> Vec<GDiag>
//   errors: same pass reads+ writes same target (ReadWrite with sampled read of own write);
//           a pass reads a target never written by an earlier pass and not external;
//           two writes same target same pass. (ordered write->read, read->write are legal: transitions cover them)
pub fn allocate_targets(g: RenderGraph, order: Vec<u32>) -> Vec<Allocation>
//   lifetime = [first_pos, last_pos] in order; greedy slot reuse when intervals disjoint AND
//   kind+format+size_bytes equal; external and Depth targets never share a slot with anything else.
pub fn build_transitions(g: RenderGraph, order: Vec<u32>) -> Vec<Transition>
//   state per access: ColorWrite/DepthWrite (writes by kind), SampledRead (Render reads),
//   StorageRead/Write (kind=Storage or Compute), TransferRead (Copy source), Present (Present writes).
//   Emits a Transition before the consuming pass whenever state changes; initial state Undefined.
pub fn compile(g: RenderGraph) -> CompiledGraph                  // cull -> topo with edges only among live -> hazards -> allocate -> transitions

// driver.blood — sokol-shaped sink; host engines implement Driver for their backend
pub trait Driver {
    fn begin_frame(mut d: Self)
    fn pass_begin(mut d: Self, pass: u32, name: str, kind: PassKind)
    fn bind_target(mut d: Self, slot: u32, target: u32)           // slot: 0.. reads+writes in declaration order
    fn transition(mut d: Self, tr: Transition)
    fn dispatch(mut d: Self, shader: u32, groups: simd<u32, 3>)
    fn draw(mut d: Self, mesh: u32, first_index: u32, index_count: u32)  // first_index 0, index_count 0 = whole mesh (host resolves)
    fn copy(mut d: Self, src: u32, dst: u32)
    fn pass_end(mut d: Self)
    fn end_frame(mut d: Self)
}
pub fn execute<D: Driver>(mut d: D, g: RenderGraph, c: CompiledGraph)
//   begin_frame; per live pass in order: transitions into that pass, pass_begin, bind reads then writes,
//   kind action (Render/ShadowDepth -> draw(mesh,0,0); Compute -> dispatch(shader,groups);
//   Copy -> copy(read0.target, write0.target); Present -> copy(read0, write0/external)), pass_end; end_frame.

pub struct DriverSim { pub trace: Vec<str> }                       // impl Driver; records exact strings:
//   "begin_frame" | "transition:<target>:<from>-><to>" | "pass:<name>" | "bind:<slot>:<target>"
//   "dispatch:<shader>:<x>,<y>,<z>" | "draw:<mesh>" | "copy:<src>-><dst>" | "end_frame"
//   enum names render via a frozen helper state_name()/kind_name() in driver.blood (tests pin spelling).

// verify.blood
pub fn verify_sim(g: RenderGraph, c: CompiledGraph) -> Vec<GDiag>
//   runs execute() into a fresh DriverSim internally and re-derives expectations independently
//   (order legality vs hazards, every live pass present exactly once, no culled pass present,
//   transition chain per target continuous). Returns errors for any mismatch; empty = pass.
```

### 5.5 Front-end (`namespace shader_front`) — W2-A

Existing entry points unchanged: `parse_and_lower(files) -> (Module, Vec<Diagnostic>)`,
`SourceFile { name, text }`. Frozen fix/lowering table (every row needs a `front_tests.blood` test):

| Input | Behavior |
|---|---|
| `Module.sources` | filled from `SourceFile.name` in order (also when a file fails to lex) |
| doc pragmas | **exact token** match on the comment's whitespace-split tokens (`@vertex`, `@fragment`, `@compute`, `@bgpu.workgroup_size(…)`); substring `@fragmentation` must not trigger fragment detection |
| `..base` struct update | **loud error** diag at the span (never silent partial lowering) |
| qualified calls `bgpu.sample(…)`, `bgpu.Mat4.mul(…)` | namespace-qualified symbol lookup; unqualified receiver calls (`v.normalize()`) dispatch by **receiver type** then name |
| `@repr(…)` structs in uniforms | honored: `@repr(C, nopad)` / packed field kinds flow to `StructDef.rule`/`FieldDef.packed`; a texture/sampler/handle field inside a uniform/storage struct is a **loud error** |
| `std.f32.fract(x)` in shader source | **error** diag pointing at `bgpu.fract` (CPU/GPU semantics differ: trunc- vs floor-based) |
| whole-vector `.to_f32()` (i32/u32 → f32 vector lanes) | preserves lane count/width on both CPU stub and lowering (no scalar collapse) |
| `@bgpu.builtin(frag_coord)` | lowers to `Builtin.FragCoord` → `gl_FragCoord` / MSL `position` in fragment input / `spv.FragCoord` / HLSL frag `SV_POSITION` |
| `bgpu.sample_depth_compare(t, s, uv, ref)` / `…_level` | `Intrinsic.TextureSampleCompare`(/`…Level`); `bgpu.DepthSampler` param → sampler-comparison type; `bgpu.TexCube` → cube texture type; `bgpu.sample_cube(_level)` → `TextureSample`(/`Level`) on cube |
| `bgpu.Mat3`/`bgpu.Mat4` values & ops | recognized types (`mat3x3`/`mat4x4`); `mul_vec3/mul_vec4/mul/transpose/cols/new/identity` → `Intrinsic` Dot/Add/Mul chains or direct matrix ops per backend capability (front lowers to IR ops the emitters already handle: construct + mul via `Binary.Mul` on Mat kind where supported, else explicit column ops — W2-A picks one lowering and documents it in the test) |
| `bgpu.inversesqrt(x)`, `bgpu.all(v)`, `bgpu.any(v)` | `Intrinsic.InverseSqrt`, `Intrinsic.All`, `Intrinsic.Any` |
| multiple `@vertex` entries in one file | if front already supports multi-entry modules, keep; W3-A relies on this **only** for `shadow_depth.blood` (§5.9 fallback noted there) |

### 5.6 Check + layout + reflect (`namespace shader_check`) — W2-B; MSL wiring — W2-D

**Layout C1–C4 (`layout.blood`, single truth):** `compute_layout(m, sid, rule)` is the *only* layout
engine; all emitters (GLSL/WGSL/MSL/SPIR-V/HLSL/reflect) call it. Fixes: (C1) delete/route every
duplicate size/align computation through `compute_layout` (MSL `natural_type_layout` may remain only
as the input to `reconcile_msl`); (C2) the **outer rule propagates to nested structs** — nested
`Struct` fields are laid out under the enclosing `compute_layout` rule, not their own declared rule;
(C3) arrays/matrices under `Std140`/`WgslUniform` get interior stride padding (array stride =
align-up(elem size, 16) already in `lay_array_stride` — extend the same padding to matrix columns
inside arrays and to struct-in-struct trailing padding so `size` is a multiple of `align` at every
nesting level); (C4) a `Bool` scalar (or bool vector) anywhere inside a struct laid out under
`Packed/Std140/Std430/WgslUniform` is a **loud error** diag ("bool is not allowed in ABI structs").

**Uniformity C5–C7 (`uniform.blood`):** (C5) field/array stores taint: assigning a non-uniform value
to `base.field` / `base[idx]` taints `base` (and vice versa reads of a tainted aggregate are
non-uniform); (C6) `return`/`discard` under non-uniform control taints all code after the branch
point in the enclosing block (conservative: remainder of block + function result); (C7) loop bodies
run to a fixpoint (bounded by local count, iterate `while changed`) so loop-carried taint is caught.

**MSL production wiring C8–C14 (W2-D unless noted):**
- Production path: `emit_msl_with(m, abi)` builds plans by calling `reconcile_msl` per struct over
  `compute_layout(m, sid, struct.rule)`; **any** plan diagnostic ⇒ return `("", diags)` (fail-closed).
  `auto_msl_plans` stays public (existing tests use it) but is no longer consulted by production emission.
- (C8) fragment `front_facing`: when the varying/frag input struct contains a `FrontFacing` builtin
  field, emit it as a stage-in field and reference it (the `_sh_ff` shim) instead of a conflicting
  `[[front]]` parameter; when it is a bare parameter, keep current `[[front]]` behavior.
- (C9) array-representation crossing: fixed arrays of `vec3`/matrices inside ABI structs are emitted
  only when `reconcile_msl` proves the natural MSL layout equals canonical; otherwise the existing
  fail-closed diag fires (no silent stride change).
- (C10, W2-C) WGSL `switch` without a `default` case ⇒ error diag at emit (WGSL requires default).
- (C11, W2-B) a `Uniform`/`Storage` global with `binding == .None` ⇒ validation error
  ("global `<name>` has no @binding"); emitters defensively treat as binding 0 but validation already failed.
- (C12) Vein MSL slot collision (Frozen map — `reflect.blood` computes these into `BindingEntry`,
  MSL emitter must match exactly; generic ABI = identity map):

  | abi.msl_vein_slots | space | binding → metal slot |
  |---|---|---|
  | true | Uniform/Storage (buffer) | 0→`buffer(2)`, 3→`buffer(3)`, 2→`buffer(5)`, other b→`buffer(b)` |
  | true | Sampler | 1→`sampler(0)`, 2→`sampler(1)`, other b→`sampler(b)` |
  | true | Texture | b→`texture(b-4)` (valid range 4..=11 per existing `HostAbi.vein_door`) |
  | false | any | identity (`buffer(b)`/`texture(b)`/`sampler(b)`) |

  W2-D must first grep existing `emit_tests`/`e2e` assertions for `buffer(`/`sampler(`/`texture(`
  numbers and keep every currently-asserted mapping except the colliding one (binding 2 buffers,
  previously mapped onto `buffer(2)` — same slot as binding 0). The collision fix above
  (b=2 → `buffer(5)`) is the single intended change; record before/after in `msl_tests.blood`.
- (C13, W2-B) `reflect()` also validates: two globals mapping to the same effective slot (per space)
  ⇒ error diag. Signature: `pub fn reflect(m: bgpu.ir.Module, abi: bgpu.ir.HostAbi) -> (bgpu.ir.BindingTable, Vec<bgpu.ir.Diagnostic>)`
  in new file `compiler/check/reflect.blood`. Entries sorted by (space order Uniform, Storage, Handle…
  keep declaration order grouped: sort by group, then binding, then name). `glsl_name` applies stage
  suffix / `picture<n>_<stage>` naming exactly as `emit/names.blood` does today (W2-C reuses one helper).
- (C14, W2-C) Door bundle: in `host/vein_bundle.blood`, before pushing `"--- vertex\n"`, push `"\n"`
  iff `layout_header` is non-empty and does not end with `"\n"`. (Mesh/check layout-header format unchanged.)

### 5.7 New emitters (`namespace shader_emit`) — W2-E SPIR-V, W2-F HLSL

```blood
// spirv.blood — binary SPIR-V 1.3, pure Blood, fail-closed on unsupported IR
pub struct SpirvBundle { pub vertex: Vec<u32> = [], pub fragment: Vec<u32> = [], pub compute: Vec<u32> = [] }
pub fn emit_spirv(m: bgpu.ir.Module, stage: bgpu.ir.Stage, abi: bgpu.ir.HostAbi) -> (Vec<u32>, Vec<bgpu.ir.Diagnostic>)
pub fn emit_spirv_all(m: bgpu.ir.Module, abi: bgpu.ir.HostAbi) -> (SpirvBundle, Vec<bgpu.ir.Diagnostic>)
pub fn spirv_verify(words: [u32]) -> Vec<bgpu.ir.Diagnostic>
//   checks: len>=5, magic 0x07230203, version 1.3 (0x00010300), bound>0, OpCapability Shader present,
//   OpMemoryModel Logical/GLSL450, exactly the expected OpEntryPoint stage present,
//   every result id < bound and defined before use (single forward pass), branch targets are labels,
//   OpSelectionMerge precedes OpBranchConditional targets of ifs, OpLoopMerge for loops, function ends with OpReturn.
```
Encoding requirements (spirv-val clean when available; `spirv_verify` always runs in tests):
header `[magic, 0x00010300, 0(generator force-incremented or 0), bound, 0]`; `OpCapability Shader`;
`OpExtension "GLSL.std.450"` + `OpExtInstImport`; `OpMemoryModel Logical GLSL450`;
`OpEntryPoint` (`vs_main`/`fs_main`/`cs_main` names matching HLSL/GLSL conventions — frozen:
vertex `vs_main`, fragment `fs_main`, compute `cs_main`); `OpExecutionMode` Fragment `OriginUpperLeft`,
Compute `LocalSize x y z` from the entry workgroup; types/constants; globals by storage class
(`Uniform`/`StorageBuffer` buffers with `OpDecorate Binding/DescriptorSet` from group/binding,
`Workgroup`, `Input`/`Output` interface vars for builtins/locations, `UniformConstant` images/samplers);
structured control flow only (`OpSelectionMerge`/`OpLoopMerge`/`OpSwitch` with a default);
`Dref` ops (`OpImageSampleDrefImplicitLod` / `…ExplicitLod`) for the compare intrinsics;
derivatives via `OpDPdx` etc.; atomics with `Device`/`Workgroup` scope; two barriers
(`OpControlBarrier`/`OpMemoryBarrier`). Unsupported construct ⇒ error diag + empty words (never partial).

```blood
// hlsl.blood — SM 6.0 text for D3D12 (Windows), same IR subset, fail-closed
pub fn emit_hlsl(m: bgpu.ir.Module, stage: bgpu.ir.Stage, abi: bgpu.ir.HostAbi) -> (str, Vec<bgpu.ir.Diagnostic>)
//   entry names vs_main/fs_main/cs_main; cbuffer register(b<n>), Texture2D register(t<n>),
//   SamplerState register(s<n>); SV_POSITION/SV_VertexID/SV_InstanceID/SV_IsFrontFace (front_facing),
//   frag SV_POSITION (FragCoord), [numthreads(x,y,z)] compute; SampleCmp for compare sampling;
//   ddx/ddy/fwidth; GroupMemoryBarrierWithGroupSync + DeviceMemoryBarrier*; Interlocked* atomics.
```

GLSL/WGSL (W2-C) additions in the same wave: `glsl_es_version` header (`#version 300 es` default;
compute ⇒ at least `310 es` with a diag if configured lower), `DepthRange.NegOneToOne` epilogue
replacing the `glsl_remap_z` branch (exact existing line: `gl_Position.z = 2.0 * gl_Position.z - gl_Position.w;`),
`FragCoord`, compare sampling (`texture(sampler2DShadow, vec3(uv, ref))` GLSL /
`textureSampleCompare` WGSL), WGSL switch-default diag (C10).

### 5.8 Mesh (`namespace mesh`, all new) — W2-G

Vertex layouts are **frozen byte-exact** (little-endian; `pack_*` + tests pin offsets):

```blood
// VertexStatic — 48 bytes: pos f32x3 @0, normal f32x3 @12, tangent f32x3 @24, uv f32x2 @36, pad f32 @44
pub struct VertexStatic { pub pos: bgpu.Vec3, pub normal: bgpu.Vec3, pub tangent: bgpu.Vec3,
                          pub uv: simd<f32, 2>, pub pad: f32 }
// VertexSkinned — 60 bytes: pos @0, normal @12, tangent @24, uv f32x2 @36,
//   joints_packed u32 @44 (bone0 in bits0..8 … bone3 bits24..32), weights_packed u64 @48 (4xf16),
//   pad u32 @56
pub struct VertexSkinned { pub pos: bgpu.Vec3, pub normal: bgpu.Vec3, pub tangent: bgpu.Vec3,
                           pub uv: simd<f32, 2>, pub joints_packed: u32, pub weights_packed: u64, pub pad: u32 }
pub fn pack_joints4(b0: u32, b1: u32, b2: u32, b3: u32) -> u32
pub fn pack_weights_half4(w: simd<f32, 4>) -> u64
pub fn unpack_weights_half4(p: u64) -> simd<f32, 4>
pub fn VertexStatic.encode_le(v: VertexStatic) -> [u8; 48]
pub fn VertexSkinned.encode_le(v: VertexSkinned) -> [u8; 60]

pub struct StaticMesh { pub name: str = "", pub verts: Vec<VertexStatic> = [], pub indices: Vec<u32> = [],
                        pub aabb: bgpu.scene3d.Aabb = bgpu.scene3d.Aabb.empty() }
pub struct Joint { pub name: str, pub bone_index: u32, pub inverse_bind: bgpu.scene3d.Mat4 }
pub struct SkinnedMesh { pub name: str = "", pub verts: Vec<VertexSkinned> = [], pub indices: Vec<u32> = [],
                         pub aabb: bgpu.scene3d.Aabb = bgpu.scene3d.Aabb.empty(), pub joints: Vec<Joint> = [] }
pub enum Mesh { Static(StaticMesh), Skinned(SkinnedMesh) }
pub fn Mesh.aabb(m: Mesh) -> bgpu.scene3d.Aabb
pub fn Mesh.index_count(m: Mesh) -> u32
pub fn Mesh.is_skinned(m: Mesh) -> bool
pub struct PackedMesh { pub vertex_bytes: Vec<u8> = [], pub index_bytes: Vec<u8> = [],
                        pub stride: u32 = 0u32, pub index_count: u32 = 0u32,
                        pub aabb: bgpu.scene3d.Aabb = bgpu.scene3d.Aabb.empty(), pub skinned: bool = false }
pub fn pack_static(m: StaticMesh) -> PackedMesh      // stride 48
pub fn pack_skinned(m: SkinnedMesh) -> PackedMesh    // stride 60; joints clamped to 8 bones with saturating pack
pub struct PbrMaterial { pub base_color: simd<f32, 4>, pub metallic: f32 = 0.0, pub roughness: f32 = 1.0,
                         pub base_color_tex: i32 = -1, pub metallic_roughness_tex: i32 = -1, pub normal_tex: i32 = -1,
                         pub emissive: simd<f32, 4>, pub emissive_tex: i32 = -1,
                         pub alpha_cutoff: f32 = 0.0, pub double_sided: bool = false }
// constructor: PbrMaterial.default(): white base_color, black emissive; GLB loader overrides per material.
pub struct GlbImage { pub mime: str, pub data: Vec<u8> }
```

Builders (`builders.blood`, each returns `StaticMesh` with `aabb` computed; degenerate sizes clamp,
never trap):
```blood
pub fn box_mesh(half_extents: bgpu.Vec3) -> StaticMesh                       // 24 verts, flat facets
pub fn plane_mesh(width: f32, height: f32, seg_x: u32, seg_y: u32) -> StaticMesh  // XZ, +Y normal
pub fn grid_mesh(width: f32, height: f32, seg_x: u32, seg_y: u32) -> StaticMesh   // alias of plane_mesh
pub fn sphere_mesh(radius: f32, stacks: u32, slices: u32) -> StaticMesh
pub fn cylinder_mesh(radius: f32, height: f32, sides: u32, cap_top: bool, cap_bottom: bool) -> StaticMesh
pub fn torus_mesh(radius: f32, tube: f32, ring_seg: u32, tube_seg: u32) -> StaticMesh
pub fn icosphere_mesh(radius: f32, subdiv: u32) -> StaticMesh
pub fn lathe_mesh(profile: Vec<simd<f32, 2>>, segments: u32) -> StaticMesh  // profile = (r, y) bottom→top
pub fn heightfield_mesh(heights: Vec<f32>, nx: u32, nz: u32, cell: f32) -> StaticMesh
pub fn compute_aabb_static(m: StaticMesh) -> bgpu.scene3d.Aabb
pub fn compute_smooth_normals(mut m: StaticMesh)                             // weld by exact position, area-weighted
pub fn compute_creased_normals(mut m: StaticMesh, angle_deg: f32)            // split where face-normal angle > threshold
pub fn compute_tangents(mut m: StaticMesh)                                   // Lengyel et al.; w = sign of det
pub fn weld_static(m: StaticMesh) -> StaticMesh                              // merge verts with identical pos+uv+normal
```

GLB loader (`glb.blood`, pure Blood, `std.json` under `caps: []` — W2-G verifies the live `std.json`
API from the toolchain stdlib before writing against it; do not invent signatures):
```blood
pub fn load_glb(bytes: [u8]) -> (Vec<bgpu.mesh.Mesh>, Vec<bgpu.mesh.PbrMaterial>, Vec<bgpu.mesh.GlbImage>, Vec<bgpu.ir.Diagnostic>)
pub fn load_glb_json_bin(json_text: str, bin: [u8]) -> (Vec<bgpu.mesh.Mesh>, Vec<bgpu.mesh.PbrMaterial>, Vec<bgpu.mesh.GlbImage>, Vec<bgpu.ir.Diagnostic>)
```
Parses glTF 2.0 binary container (magic `glTF`, JSON + BIN chunks); accessors `POSITION/NORMAL/TANGENT?/
TEXCOORD_0/JOINTS_0/WEIGHTS_0`; indices `u32` (also accept `u16`); missing NORMAL ⇒ computed smooth,
missing TANGENT ⇒ Lengyel; core PBR materials (`pbrMetallicRoughness`, normal/emissive, alphaCutoff,
doubleSided); skins → `Joint` list with `inverse_bind` (column-major glTF → `bgpu.scene3d.Mat4`);
embedded images only (`bufferView`); external-URI images ⇒ error diag. Meshes with JOINTS_0 ⇒
`SkinnedMesh` (joints beyond the first 8 packed saturate + warning diag), else `StaticMesh`.
Malformed input ⇒ diagnostics, never a trap/panic path.

### 5.9 API + shaders (`bgpu`, `bgpu.shaders.*`) — W3-B / W3-A

```blood
// compiler/api.blood — CompiledShader gains (existing fields unchanged):
pub struct CompiledShader {
    // …existing module/glsl_*/msl/wgsl/diagnostics…
    pub spirv_vertex: Vec<u32> = []
    pub spirv_fragment: Vec<u32> = []
    pub spirv_compute: Vec<u32> = []
    pub hlsl_vertex: str = ""
    pub hlsl_fragment: str = ""
    pub hlsl_compute: str = ""
    pub bindings: bgpu.ir.BindingTable = bgpu.ir.BindingTable { entries: [] }
}
// compile(files, abi): after WGSL, per present stage emit_spirv + emit_hlsl (diags appended, fail-closed
// per backend: a SPIR-V/HLSL error empties only that backend's fields), bindings = bgpu.check.reflect(m, abi).
// compile_vein_door(files) signature and DoorBundle unchanged.
```

Shaders (each file = host module + shader source; CPU tests call entries with `bgpu.*` stubs;
bindings frozen as below — group 0 everywhere):

- `shaders/common.blood` (`bgpu.shaders.common`): shared structs + helpers, no entries.
  ```blood
  pub struct SurfaceFxUniform { pub tint: simd<f32,4>, pub fx: simd<f32,4>, pub rim: simd<f32,4> } // == bgpu.anim.SurfaceFx (48B, 12 f32)
  pub fn surface_fx_uniform(fx: bgpu.anim.SurfaceFx) -> SurfaceFxUniform          // CPU-side bridge (host fn, not lowered entry)
  pub struct FrameUbo { pub view_proj: bgpu.Mat4, pub light_view_proj: bgpu.Mat4, pub cam_pos: bgpu.Vec3, pub pad0: f32,
                        pub sun_dir: bgpu.Vec3, pub shadow_texel: f32, pub fog_density: f32, pub time: f32,
                        pub sun_color: simd<f32,4>, pub fog_color: simd<f32,4> }
  pub struct BonePalette { pub bones: [bgpu.Mat4; 8] }                        // == bgpu.anim.BonePose bone matrices upload form
  pub fn fog_factor(dist: f32, density: f32) -> f32
  pub fn apply_fog(color: simd<f32,4>, fog: simd<f32,4>, factor: f32) -> simd<f32,4>
  pub fn skin_vertex(pos: bgpu.Vec3, nrm: bgpu.Vec3, tan: bgpu.Vec3, joints: u32, weights: simd<f32,4>, pal: BonePalette) -> (bgpu.Vec3, bgpu.Vec3, bgpu.Vec3)
  pub fn unpack_joints(packed: u32) -> [u32; 4]
  ```
  Helpers must lower through the front-end (plain arithmetic/bit ops only). `surface_fx_uniform` is
  host-only glue: guard it from lowering by keeping it out of entry call graphs (front only lowers
  reachable-from-entry code — W3-A verifies; if unreachable-host-fn lowering trips, move the bridge
  into `common` as a `/// @host` documented fn and adjust with W2-A's documented behavior, wave order
  prevents needing it: W2-A already landed).
- `shaders/pbr_lit.blood`: `Vertex { position@0:Vec3, normal@1:Vec3, tangent@2:Vec3, uv@3:simd2 }`
  (matches `bgpu.mesh.VertexStatic` attribute order, pad dropped),
  `Varying { position builtin, world_pos@0, normal@1, tangent@2, uv@3 }`,
  `vs(v: Vertex, frame: FrameUbo @g0b0) -> Varying`,
  `fs(frame @g0b0, albedo: Tex2D @g0b1, samp: Sampler @g0b2, metallic_rough: Tex2D @g0b3,
      shadow: DepthTex2D @g0b4, shadow_samp: DepthSampler @g0b5, fx: SurfaceFxUniform @g0b6, v: Varying) -> FragOut`
  GGX-specular PBR (G = roughness, B = metallic per glTF), 3×3 PCF via `sample_depth_compare`,
  `SurfaceFx` tint/dissolve(`fx.w`→discard)/rim applied before lighting.
- `shaders/skinned_pbr.blood`: `SkinVertex { …, joints@4: u32, weights@5: simd4 }` (matches
  unpacked `VertexSkinned` attributes), same varyings;
  `vs(v: SkinVertex, frame @g0b0, palette: BonePalette @g0b1) -> Varying` (skins via `common.skin_vertex`),
  `fs(frame @g0b0, albedo @g0b1, samp @g0b2, metallic_rough @g0b3, shadow @g0b4, shadow_samp @g0b5,
      fx @g0b6, v) -> FragOut` (identical shading core to pbr_lit).
- `shaders/shadow_depth.blood`: `vs(v: PosVertex{position@0:Vec3}, light: LightUbo{light_view_proj: bgpu.Mat4} @g0b0) -> Varying{position builtin}`
  and `fs(v) -> FragOut{colour@0}` writing depth only (returns any colour; depth is the side effect).
  Skinned variant: a second `/// @vertex pub fn vs_skinned(...)` entry in the same file **iff** W2-A
  multi-entry lowering is confirmed (front tests pin it); otherwise W3-A documents that skinned
  shadow uses `skinned_pbr` with a depth-only host pipeline state — no new file may be created.
- `shaders/tonemap_post.blood`: fullscreen triangle from `vertex_index`
  (`vs(@bgpu.builtin(vertex_index) i: u32) -> Varying{position builtin, uv@0}`),
  `fs(hdr: Tex2D @g0b0, samp @g0b1, params: PostParams{exposure: f32, bloom: f32, vignette: f32, pad: f32} @g0b2, v) -> FragOut`
  ACES approximation + exposure + vignette, sRGB-ish gamma documented in-file.
- `shaders/skybox.blood`: `vs(v: Vertex)` (cube-corner positions, `view_proj` without translation
  applied to direction), `fs(cube: TexCube @g0b0, samp @g0b1, sky: SkyUbo{zenith: simd4, horizon: simd4,
  ground: simd4, frame-less fog reuse via FrameUbo @g0b2} , v) -> FragOut` sampling the cube by
  view direction with gradient fallback documented in-file.

CPU tests (`shaders_tests.blood`, W3-A): call every entry with stub textures/palettes; assert
dissolve-discard, skinning identity at identity palette, shadow compare 0/1, tonemap endpoints
(black→black, exposure invariance at 0), skybox gradient at zenith/horizon.

---

## 6. Verification gates (a wave is done only when its gate is green)

Run from the package root (`bgpu/`). `blood check` / `blood test` take the package dir as the
cwd (if the installed CLI wants an explicit path argument, use `.` — the gate is the same).

**Every wave:**
1. `blood check` — zero errors.
2. `blood test` — all tests pass (including pre-existing suites; regressions count as failures).
3. `git status --porcelain` at the scratch root shows changes **only** under `bgpu/`
   (plus nothing else). Agents never commit; the orchestrator does.

**Wave 1 gate:** gate above + new `scene3d_tests` / `graph_tests` / anim P0 regression tests green;
`PackedAnim` round-trip test pins mode byte 2 and saturation (no wrap); `BonePose` tests pin
nlerp hemisphere flip (`q` vs `-q` blend), Hamilton `add_delta` neutrality
(`add_delta(base, zero(), w) == base`), and Spring continuity (`|eval(0.999)|` near `eval(1.0)` for
low stiffness). `@budget(max_heap_allocs: 0)` on `Machine.advance/sample`, `Inertializer.update`,
`BlendSpace` sampling (same pattern as existing `anim_tests.blood` budget tests).
*Known allowed exception during Wave 1 only:* none for `blood check` — §3 keeps it green by design.

**Wave 2 gate:** gate above + per-backend external validation, **skip-if-absent** (probe with the
same `std.sys` process pattern as `compiler/e2e_tests.blood:6-27`; a missing tool is a logged skip,
a present tool failing is a hard failure):
- GLSL: `glslangValidator -S vert|frag|comp` on every stage output of the front/check/emit test corpus shaders.
- WGSL: `naga <file>` (validate) when present.
- SPIR-V: `spirv-val` when present **and** built-in `spirv_verify` (always) on every emitted module;
  tests pin header words, entry-point stage, and a Dref/compare module.
- MSL: `xcrun -sdk macosx metal -c` on the corpus (existing e2e helper pattern, temp dir under
  `$TMPDIR/opencode`); fail-closed test: a struct `reconcile_msl` rejects ⇒ `emit_msl_with` returns `""` + diag.
- HLSL: `dxc -T vs_6_0|ps_6_0|cs_6_0` when present (Windows/CI), else structural text assertions.
- Mesh: byte-size assertions (48/60 stride, packed index LE), builder invariants (closed-box area,
  sphere radius, icosphere vertex counts per subdiv), GLB round-trip on a hand-built minimal
  binary glTF (one triangle, POSITION+NORMAL+TEXCOORD_0, one material) built in-test as bytes.

**Wave 3 gate:** gate above + `compiler/external_tests.blood` compiles **all five** shaders ×
{GLSL, MSL, WGSL, SPIR-V, HLSL} through `bgpu.compile` with zero error diagnostics, runs each
available external validator, asserts `bindings` entries match the frozen binding tables in §5.9,
and asserts generic-ABI output has no Vein slot remapping while `compile_vein_door` on a Door-using
corpus shader still produces the legacy bundle (regression). Zero-alloc budgets re-run for anim/graph
execute paths (`DriverSim` excluded — it allocates trace strings by design; note in test comment).

---

## 7. Risks, assumptions, and pre-agreed fallbacks

1. **`std.json` API** (`caps: []`): W2-G must read the live stdlib signatures first; if a needed
   parse fn is unavailable under `caps: []`, the fallback (still pure Blood, still `caps: []`) is a
   small hand-rolled JSON reader *inside `mesh/glb.blood` only*, scoped to glTF's JSON subset.
2. **Multiple entries per stage** (shadow_depth skinned variant): fallback defined in §5.9 — no new files.
3. **MSL slot assertions in existing tests** may pin the old colliding `buffer(2)` mapping:
   W2-D updates exactly those assertions (it owns `msl_tests.blood`; existing `emit_tests.blood`
   assertions about slots are W2-C's file — W2-D must flag in its report which assertions changed so
   the orchestrator sequences the merge at the Wave-2 gate; if both touch the same assertion line,
   the orchestrator applies W2-D's version last. This is the **only** anticipated cross-file merge
   point in Wave 2 and is called out here so it cannot surprise).
4. **Empty-glob batches mid-Wave-1** (`scene3d/`, `graph/` before W1-D/W1-E create files):
   `blood check` is only run at the wave gate, when all files exist; do not run it mid-wave against
   a half-populated tree.
5. **SPIR-V ID/scope numbering**: names are frozen in §5.7, numeric opcodes come from the SPIR-V 1.3
   spec; `spirv-val` (when present) is the arbiter, `spirv_verify` must catch the same classes offline.
6. **`BonePose.zero()` semantics change** (§5.3) is intentional and breaking vs. the old componentwise
   meaning; W1-C owns all in-package callers/tests (`layers.blood`, `anim_tests.blood`). External
   consumers (vein/life) are untouched per constraints — they pin their own copies.

*End of plan. Wave 1 agents start with §4 Wave-1 table + §5.1–§5.4. No agent edits this file.*
