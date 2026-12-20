# Adreno 840: alias.tex from register sources makes part of a draw read every texture as 0

**Status:** worked around in the ERT A8xx driver from build #9 (2026-12-11) on:
[`patches/ert/0004-ir3-no-alias.tex-on-A8XX.patch`](../patches/ert/0004-ir3-no-alias.tex-on-A8XX.patch) turns
`alias.tex` off on A8XX (`has_alias_tex = gen == 7`). Re-bisected on 2026-12-20 (builds #21 and #22): the
failing source kind is **registers**, not constants as first concluded. Constant and immediate aliases are
correct but bring no measurable GPU time, so alias.tex stays off. The hardware rule that ir3 breaks is not
known. Not reported upstream yet.
**Found:** 2026-12-11 on a Samsung Galaxy S26 Ultra (Snapdragon 8 Elite Gen 5, Adreno 840), Android 17, KGSL,
running Elden Ring (Nintendo Switch 2 edition, natively translated to Vulkan by the ERT project).

## Summary

`alias.tex` (ir3, a7xx and later) lets a texture instruction read its sources through a small alias table
instead of from consecutive registers: `alias.tex.b32.N r40.x, c11.x` before a `sam` makes the sample read
`c11.x` where it names `r40.x`. ir3 enables it for `gen >= 7`, so also on A8XX. On the Adreno 840, aliases
whose source is a register make part of a draw read every texture as 0. Aliases from constants and
immediates are correct.

2026-12-20, build #22 (`ERT_IR3_ALIAS_TEX`, a bitmask of the source kinds aliased; its value is part of the
pipeline cache key, so every setting recompiles), one game restart each, at the ocean spot:

| `alias.tex` sources aliased | Ocean | Flicker |
| :--- | :--- | :--- |
| consts the preamble doesn't write (1) | whole | none |
| consts the preamble writes (2) | whole | none |
| all consts (3) | whole | none |
| consts and immediates (7) | whole | none |
| registers only (8) | **cut off** | none |
| none (0, what 0004 ships) | whole | none |

The 2026-12-11 bisection (below) blamed constants and saw flicker with register aliases. Neither reproduced.
That run predates the fix for a separate vertex corruption in ERT's runtime (the flicker) and was exposed to
the pipeline-cache trap described below, so its source-kind results are superseded.

**Cost of keeping it off.** Over the 1,372 shaders the game uses, consts and immediates aliased (7) against
none (0), on the device:

| Stage | Instructions | Without alias instructions | Shaders with more waves |
| :--- | :--- | :--- | :--- |
| Fragment (1,008) | +2.05% | -1.75% | 203 (2 fewer) |
| Compute (24) | +2.66% | -0.12% | 4 |
| Vertex (336) | +0.12% | | 3 |

The aliases replace about 14,500 movs but add 20,000 alias instructions and 5,300 nops, and free 852 registers
in total across the fragment shaders. GPU time per frame (median of 30 frames each, alternating restarts):
Roundtable 26.27 / 25.55 ms with 7 against 26.02 ms with 0; an outdoor DLC scene 25.85 ms with 7 against
25.44 ms with 0. No measurable gain, so 0004 stays as it is.

## Symptom

A tessellated ocean ended along a straight, slightly slanted edge that moves with the camera. Past the edge
the water's fragment shader read every texture as 0, so its colour and alpha were 0 and the water blended
away. The geometry was all there: a constant-colour override of the same fragment shader covered the whole
ocean. Small variants of that shader (debug probes that leave most of it dead) never showed the edge.

The fragment shader is large (about 2,900 instructions, 25 full registers, constlen 160). ir3 hoists its
uniform work into a preamble (about 870 instructions) that writes texture descriptor indices into consts
c0-c30. Every sample then picks its descriptor through aliases of those consts:

```
alias.tex.b32.1 r40.x, c11.x
alias.tex.b32.0 r40.y, c10.w
sam.s2en.uniform.base0 (f32)(x)r10.x, r0.z, r40.x
...
alias.tex.b32.2 r24.x, r24.w
alias.tex.b32.0 r40.x, c10.y
alias.tex.b32.0 r40.y, c10.x
sam.s2en.uniform.base0 (f32)(xyzw)r8.x, r23.w, r40.x
```

## How it was found

1. **Knockouts and overrides** (ERT's runtime): the edge belongs to one draw and its fragment shader; the
   game's tessellation, culling, fades and alpha were ruled out one by one.
2. **Live register probe:** past the edge, values read from textures are 0, including a 1x1 texture that reads 1
   elsewhere. Not NaN or infinity.
3. **Driver-side bisection**, one game restart each, at the same spot:

| Setting | Edge |
| :--- | :--- |
| `TU_DEBUG=sysmem,syncdraw` | still there: not a race between draws |
| tessellation subdraws 4x smaller (our `TU_ERT_SUBDRAW_DIV=4`) | unchanged: not tied to subdraws |
| `IR3_SHADER_DEBUG=noearlypreamble` | still there |
| `IR3_SHADER_DEBUG=nodescprefetch` | still there |
| `IR3_SHADER_DEBUG=nopreamble` | **gone** (descriptor indices are no longer consts) |
| `IR3_SHADER_DEBUG=noaliastex` | **gone** (the preamble still runs) |
| `IR3_SHADER_DEBUG=noaliasrt` | still there: the preamble's `alias.rt` is not involved |

4. **Source kinds, 2026-12-11 (superseded):** an experiment build (`ERT_IR3_ALIAS_SKIP`, a bitmask of source
   kinds not to alias): no constant aliases gave a whole ocean with flickering geometry, immediates only a
   whole, steady one. The 2026-12-20 re-bisection in the summary replaces this.

## What was checked and holds

In the dumps (`IR3_SHADER_DEBUG=fs`, which goes to logcat on Android), ir3's own alias rules are all kept:

- every alias group sits directly before its texture instruction;
- no alias...sam sequence crosses a 16-, 32- or 64-instruction boundary (ir3 pads for 16, the a7xx icache line);
- no alias group is at a branch target or inside a `predt`/`predf` block;
- the main shader has no `mova`/`a0` use (A8XX has `QCTDD11147232_alias_mova` off);
- the alias registers (r40+) are above the shader's register footprint (r0-r24).

## Testing trap

An env-only driver switch does not change Turnip's pipeline cache key. An app that keeps a `VkPipelineCache`
across runs then reuses the previous run's binaries. Move the cache aside before each setting.
`IR3_SHADER_DEBUG` flags are part of the key and recompile on their own.

## Open questions and next steps

1. **Why register sources fail.** Candidates: the `(last)` register-release flags that `track_last` sets before
   aliases are inserted, or A8XX's paired fragment-wave dispatch (`has_dual_wave_dispatch`). Compare the ocean
   shader's dump with register aliases on and off.
2. **A filter trap:** an alias filter that rejects a mov/collect must not then alias its vector result whole
   (one alias for a multi-component source). Build #21 did, and `ir3_legalize` (`mark_helpers`) read past the
   instruction's sources and crashed.
3. **The Qualcomm driver:** see whether it ever emits `alias.tex` on A8XX, and with which sources.
4. **Upstream:** report to Mesa's freedreno developers (Igalia wrote the alias pass), with this page.
