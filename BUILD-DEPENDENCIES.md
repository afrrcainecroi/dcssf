# Static build and runtime dependency notes

This file records static path relationships only. No compiler, linker, Guile runtime, or test suite was run for this candidate.

## In-repository paths

- `va/Makefile` sets `MTFA_LIB_DIR ?= ../mtfa_libraries`; this directory contains the headers and the `libmtfa.a` target required by VA.
- `guile-development/Makefile` sets `MTFA_LIB_DIR ?= ../mtfa_libraries` and `VA_SOURCE_DIR ?= ../va`. The absolute include of `va/listaeventi.h` was changed in the candidate to `../va/listaeventi.h`.
- `mtfa_scm/mtfa/Makefile` compiles `.scm` inputs into ignored `.go` outputs in the same component directory. Its install target is separate from `all`.

These relationships resolve within this candidate root. System headers and libraries remain external dependencies.

## External dependencies and deployment assumptions

The four requested trees do not include every dependency referenced by the Makefiles. In particular, `guile-development/` has optional path variables for PHTree, ONVIF, LibInterpolate and GSOAP; its OpenCV module also references OpenCV, CUDA and ZED installations. The `va/` build requires system libraries including Guile, MySQL client, Hyperscan, curl, PCRE2, libevent and others. These sources were not vendored into the candidate.

Scheme runtime paths are now configurable in the candidate: `MTFA_GUILE_ROOT` selects compiled modules and extension libraries; `DCSSF_DEPLOYED_GUILE_DIR` optionally adds the separately deployed Guile tree; `MTFA_GUILE_SITE_DIR` optionally adds site modules; `MTFA_DETECTOR_DIR` and `MTFA_DRAWING_LIBRARY` select the OpenCV model directory and drawing extension. The Makefile install targets use the same `MTFA_GUILE_ROOT` variable. These settings remain unverified at runtime by design.

A static review also found old database connection code paths in VA that print the supplied password variable in error messages (`va/VA_ast_parsing.cpp` and `va/VAengine.cpp`). This audit records the issue; it does not change those code paths.
