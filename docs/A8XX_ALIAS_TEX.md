# Adreno 840: alias.tex gives wrong texture reads (constant sources) and flicker (register sources)

**Status:** worked around in the ERT A8xx driver from build #9 (2026-12-11) on:
[`patches/ert/0004-ir3-no-alias.tex-on-A8XX.patch`](../patches/ert/0004-ir3-no-alias.tex-on-A8XX.patch) turns
`alias.tex` off on A8XX (`has_alias_tex = gen == 7`). The hardware rule that ir3 breaks is not known.
Not reported upstream yet.
**Found:** 2026-12-11 on a Samsung Galaxy S26 Ultra (Snapdragon 8 Elite Gen 5, Adreno 840), Android 17, KGSL,
running Elden Ring (Nintendo Switch 2 edition, natively translated to Vulkan by the ERT project).

## Summary

`alias.tex` (ir3, a7xx and later) lets a texture instruction read its sources through a small alias table
instead of from consecutive registers: `alias.tex.b32.N r40.x, c11.x` before a `sam` makes the sample read
`c11.x` where it names `r40.x`. ir3 enables it for `gen >= 7`, so also on A8XX. On the Adreno 840 it is wrong in
two ways, depending on where the aliased value comes from:

| `alias.tex` sources left on | Result |
| :--- | :--- |
| all (Mesa default) | part of a draw reads every texture as 0 |
| registers and immediates (no constants) | correct reads, but geometry flickers |
| registers only | not tested: the experiment build crashed in the compiler (a bug in the experiment) |
| immediates only | correct and steady |
| none (`IR3_SHADER_DEBUG=noaliastex`) | correct and steady |

So constant sources give wrong texture descriptors and register sources cause the flicker (by elimination:
the only difference between the second and fourth rows). With no aliases everything is correct, and on
2026-12-09 the saving (about 2.3% fewer instructions in the game's shaders) made no measurable difference
in GPU time, so turning it off costs nothing we can see.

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

4. **Source kinds:** an experiment build (`ERT_IR3_ALIAS_SKIP`, a bitmask of source kinds not to alias) gave the
   table in the summary.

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

1. **Constant sources: only preamble-written consts, or all?** An experiment that aliases only consts outside the
   preamble's range (driver-uploaded uniforms and immediates) would tell. If only preamble consts fail, the
   likely rule is a missing wait between the preamble's `stc` writes and `alias.tex` reads in other waves, and
   ir3 could keep aliasing the rest.
2. **Register sources: confirm directly.** Fix the experiment's "registers only" mode (it crashed the compiler)
   and check the flicker. Candidate causes: the `(last)` register-release flags that `track_last` sets before
   aliases are inserted, or A8XX's paired fragment-wave dispatch (`has_dual_wave_dispatch`).
3. **Immediates:** fine at the one place tested; keeping them on A8XX would need a broader check.
4. **Which instructions:** every failing case seen is `sam.s2en.uniform` with the descriptor pair aliased; check
   whether coordinate-only aliases or other texture opcodes also fail.
5. **The Qualcomm driver:** see whether it ever emits `alias.tex` on A8XX, and with which sources.
6. **Upstream:** report to Mesa's freedreno developers (Igalia wrote the alias pass), with this page.
