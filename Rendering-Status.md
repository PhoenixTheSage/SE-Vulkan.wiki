# Rendering status

SE-Vulkan renders the stock game through Vulkan 1.4 using the game's own shaders, compiled to SPIR-V, with custom presentation and composition. Full visual parity, broad gameplay acceptance and live Linux acceptance are still pending. See the [architecture](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Architecture.md), [acceptance gate](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Acceptance.md), [validation evidence](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Validation.md) and the [render message registry](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/RenderMessages.json).

## Stock shaders

All **20,736** captured runtime variants across **118** entry-point files compile and validate for Vulkan 1.4, giving **1,401** deduplicated SPIR-V modules. Five obsolete, unreferenced sources are excluded. See the [shader suite guide](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/ShaderSuite.md) and [pass coverage](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/ShaderPassCoverage.json).

## Phases

| Phase | Adds | Details |
|---|---|---|
| 1 | Creative world through 40 stock material/depth pipelines; stock directional, point and spot lighting; HDR/depth composition; GPU instance, deformation and bone-palette streams; asynchronous uploads | [Architecture](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Architecture.md) |
| 2 | Asteroid clipmaps, worker meshing, triplanar voxel shaders, mining invalidation, LOD and reload (44 stock pipelines) | [Voxels](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Voxels.md) |
| 3 | Planet streaming, atmosphere scattering, clouds, weather fog, grass and pebble streams with wind | [Planets](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Planets.md) |
| 4 | Glass and transparent models, decals, weighted OIT, billboards, flares, GPU particles including rain and snow | [Transparency](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Transparency.md) |
| 5 | GGX probes and reflections, cascaded and spot shadows, occlusion, SSAO/HBAO, exposure, bloom, tone mapping, FXAA, dynamic resolution | [Postprocessing](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/Postprocessing.md) |

Intro and menu video play through bundled libmpv/FFmpeg; see [native media](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/NativeMedia.md).

## Known limitations

- Only the first compatible Vulkan device is used; no multi-adapter switching.
- Graphics quality behavior, transparency and particle visual parity, and some postprocessing are incomplete.
- Scaled and world-only capture and native stereo are not implemented.
- Existing DX11 graphics plugins need ports (through Anomaly) to run on Vulkan.

Status and the coverage registry list pending effects in detail.
