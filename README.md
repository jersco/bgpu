# bgpu

Zero-dependency, pure-Blood GPU stack: shader DSL, native multi-backend shader compiler, animation & shader state machine, 3D scene/camera, render graph, procedural meshes + `.glb` loader, and standard 3D PBR shaders.

**Package:** `bgpu` — `caps: []`, zero external dependencies.

## What is in it

| Batch | What it provides |
|---|---|
| `dsl` | Pure-Blood shader prelude (`namespace gpu`): `Vec3`, `Mat2`/`Mat3`/`Mat4`, `Sampler`/`DepthSampler`, `Tex2D`/`Tex2DArray`/`TexCube`/`DepthTex2D`, `sample_depth_compare`, `AtomicU32`/`AtomicI32`, barriers, CPU test runtime |
| `anim` | Generic zero-alloc game-dev animation & shader state machine: `Ease`, `Blend`, `Machine<S, P>`, `Params`/guards, `BlendSpace1D`/`2D`, `Inertializer`, `PoseStack`/`FxStack`, `AnimPose`, `SurfaceFx`, `BonePose`, `PackedAnim` |
| `scene3d` | `Mat4`, `Quat`, `Transform3D`, `Camera3D`/`OrbitCam`, `Aabb`/`Frustum` (Reverse-Z, ZeroToOne, NegOneToOne), `Ray` picking, `Scene` hierarchy/culling |
| `graph` | Data-driven `RenderGraph` (`Render`, `ShadowDepth`, `Compute`, `Copy`, `Present`), Kahn topo sort, dead-pass culling, hazard checks, transient target aliasing, `Driver` trait + `DriverSim` |
| `mesh` | 48 B `VertexStatic` / 60 B `VertexSkinned`, 9 procedural builders, smooth/creased normals, Lengyel tangents, AABB, pure-Blood `.glb` loader |
| `ir` / `front` / `check` / `emit` / `api` | Pure-Blood shader compiler emitting **GLSL ES 3.00/3.10**, **MSL**, **WGSL**, **binary SPIR-V 1.3** (Linux/Windows/Android Vulkan), and **HLSL SM 6.0** (Windows D3D12); layout reconciliation, uniformity analysis, `reflect(m, abi) -> BindingTable` |
| `shaders` | 5 real 3D shaders (`pbr_lit`, `skinned_pbr`, `shadow_depth`, `tonemap_post`, `skybox`) wired to `anim.SurfaceFx` & `BonePalette` |
| `host` | Opt-in Vein Door ABI adapter (`HostAbi.vein_door()`, `compile_vein_door`) |

See [SPEC.md](SPEC.md) for the full architecture and [WIRING_AND_MIGRATION_PLAN.md](WIRING_AND_MIGRATION_PLAN.md) for wiring `bgpu` into Vein, Life, and Osmosis and retiring `.wgsl` / `bnaga` / `glslc` / Python/JS/C art tools.

## Check & test

Requires Blood `0.0.25`.

```sh
blood check
blood test
```

External validators (`xcrun -sdk macosx metal -c`, `/opt/homebrew/bin/glslangValidator`, `/opt/homebrew/bin/spirv-val`) run inside `blood test` when present and skip cleanly when absent.

## Status

- `blood check`: clean
- `blood test`: 292 / 292 passing
- Real compiler validation: Apple Metal, Khronos `glslangValidator`, Khronos `spirv-val --target-env vulkan1.1`
