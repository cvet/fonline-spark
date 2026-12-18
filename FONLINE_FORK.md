# FOnline fork of SPARK

This is a fork of the SPARK particle engine maintained for the FOnline engine and Last Frontier. It is
not the original SPARK; do not report problems with it to its authors. Original work: Julien Fryer
(2008-2011); fork by Frederic Martin, https://github.com/fredakilla/SPARK; the most recent maintained
line is https://github.com/Synxis/SPARK (`spark2`).

`LICENSE.txt` and the copyright headers are unchanged (zlib-style license). Altered files are plainly
marked as such by this document and the git history. PugiXML under `thirdparty/` keeps its own license.

## Base

- Upstream: `fredakilla/SPARK`, commit `ff3e1c8` (last upstream commit, 2018-03-09; issues are
  disabled).
- Related line: `Synxis/SPARK` branch `spark2` (last merge `f9234e1`, 2022-06-05). Its small fix PRs
  may be cherry-picked; the big-endian `put32` fix from it is already covered here.

## Why this is a fork

The base repository is no longer developed, and the changes below remove global state in a way that
cannot be reconciled with the original design, so they are not suitable as a patch against it. Small
correctness fixes that do not depend on those changes are offered to Synxis/SPARK separately.

## What differs from upstream

Changes are in `spark/` and in the two CMake files under `projects/`; few carry a marker comment, the
git history is the record.

1. **No global singletons.** Each particle system runs against its own context (random generator, step
   mode, seed, IO manager with a mutex), so systems can be updated on different threads. The random
   number macro takes a context argument; the memory tracer is removed.
2. **Baked bounds.** Particle systems store precomputed bounds.
3. **Renderer data.** Blend mode, texture mode and shader/VBO hints are removed; alpha test and depth
   write attributes are added; `render()` is no longer `const`.
4. **Sharing.** `isShared()` is forced to `false`, so shared children are always deep-copied.
5. **Loaders.** The `.spk` loader checks remaining bytes, reports errors, limits sizes and checks
   reference types; `.spk` loading from a memory buffer is implemented; the XML loader reads the given
   stream instead of reopening the path; the XML saver writes no timestamp, so output is deterministic.
6. **Bug fixes:** `SpawnParticlesAction::setNb` assigning members to themselves,
   `Transformable::getTransform*` returning a function-local `static`, `GraphInterpolator` import
   reading "graph values" twice, an off-by-one in `ActionSet`, `const std::string& path = 0` defaults,
   constructor spellings ill-formed since C++20, big-endian `put32`, warning fixes, CMake minimum
   version range.
7. **Source encoding.** `SPK_Octree.h` and `SPK_LinearForce.h`, the only Latin-1 files of the core
   library (`spark/`), are UTF-8 so that compilers reading sources as UTF-8 accept them; their text
   is unchanged.

The FOnline engine consumes this fork as a trimmed vendored copy (`ThirdParty/spark/` of the engine
repository, without demos, renderers, docs and the top-level CMake project).

## Known issues

- The copy helper uses a C-style cast where upstream used `dynamic_cast`; it is unsafe under virtual
  inheritance and the reason is not recorded.
- The reason for forcing `isShared()` to `false` is not recorded.

## Branches, tags and upstream tracking

- `master` is the fork. `upstream-master` mirrors `fredakilla/SPARK` `master`, and
  `upstream-synxis-spark2` mirrors `Synxis/SPARK` `spark2`; neither is modified.
- Tags use `fo-<n>`; the base commit is in the tag message.
