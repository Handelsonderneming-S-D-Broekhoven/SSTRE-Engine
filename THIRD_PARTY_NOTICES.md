# Third-party notices (SSTRE-Engine)

This repository contains no upstream engine source; upstreams are fetched from their original hosts at the commits pinned in [`upstream.lock.json`](upstream.lock.json) (SSTRE ADR-0008). Upstream code keeps its own licenses and notices.

The patch series in `patches/` contain the following material that was not authored by SSTRE contributors (ADR-0008 amendment A1):

| Series / patch | Material | Origin | License |
|---|---|---|---|
| `rtgl1/0001` | Adapted backport of upstream RayTracedGL1 commit `a2ad71e` ("Make getTexture a macro", Friedrich Vock, 2023-11-26) | https://github.com/sultim-t/RayTracedGL1 | MIT (RayTracedGL1) |
| `rtgl1/0003` | Zstandard 1.5.7 single-file decompressor (`Source/zstd/zstddeclib.c`), generated with the upstream `combine.py` from the release tarball; SHA-256 recorded in the patch series | https://github.com/facebook/zstd (release v1.5.7) | BSD-3-Clause OR GPL-2.0-only (upstream header) |
| `classic-vk/0010`–`0015`, `0020`–`0024`, `0026`–`0029` | Ray-tracing backend (`Engine/Raytracing/*`, `Gfx_RayTracing.cpp`, `Gfx_wrapper_Raytracing.cpp`, `RTModelNormalsFix.cpp`, and the `GAT_RT` hooks in engine, entity, game and menu code, for TFE and TSE; the TFE RT world-tuning values and texture lists migrated into `SSTRE/RT/WorldTuning.txt`), ported from the secondary upstream Serious-Engine-RT (pinned commit `0e7f223c`, RT-only changes since fork point `77a955ba`), author Sultim Tsyrendashiev, adapted by SSTRE. Original copyright notices are kept; the source and its author are credited in each commit message. See [`patches/classic-vk/README.md`](patches/classic-vk/README.md) | https://github.com/sultim-t/Serious-Engine-RT | GPL-2.0-only (upstream notices) |
| `serious-engine-rt/0004`, `classic-vk` build patches | Parser/scanner sources regenerated with GNU Bison 3.8.2 / Flex 2.6.4 from the upstream grammars | upstream grammars (GPL-2.0-only); generator output | GPL-2.0-only (as part of the engine) |
| `serious-engine-rt/0004` (Bison output) | The Bison 3.8.2 parser skeleton in the regenerated `Parser.cpp`, `parser.h` and `smcpars.h`, "Copyright (C) 1984, 1989-1990, 2000-2015, 2018-2021 Free Software Foundation, Inc." | GNU Bison 3.8.2 | `GPL-3.0-or-later WITH Bison-exception-2.2` (header kept verbatim). The special exception allows distributing the generated parser as part of a larger work under that work's terms, here the GPL-2.0-only engine |

The RayTracedGL1 files touched by the `rtgl1` series are MIT. The new SSTRE files in that series are published under the licence stated in each file: `GPL-2.0-only` for the KTX2 reader, its format table, generator and tests (`rtgl1/0002`, `0005`), and `MIT` for the new shader files `CmRasterGamma.comp`, `Fog.h` and `RsRasterizerFog.frag` (`rtgl1/0008`–`0010`). Because the series contains GPL-2.0-only files, an RTGL1 build from this series is distributed (if ever) under GPL-2.0-only as a whole; the MIT notices stay with the MIT files. The licence of SSTRE's changes inside existing MIT files is not yet stated (owner decision pending, SSTRE backlog POC-132).

`REUSE.toml` declares the third-party holders and licences of the material inside the patch files (Serious-Engine-RT, RayTracedGL1, zstd, Bison), so that `reuse spdx` reports them. No engine or RTGL1 binaries are distributed by the project (ADR-0006).
