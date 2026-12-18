# Source map

This review candidate contains real copied files, not links to the source trees. The source copies remain unchanged.

| Candidate path | Original source path | Static build relationship |
|---|---|---|
| `va/` | `dcssf-integration-worktree/va/` | Uses `../mtfa_libraries` for headers and `libmtfa.a`. Parser sources are Flex/Bison inputs in this tree. |
| `mtfa_libraries/` | `dcssf-integration-worktree/mtfa_libraries/` | Builds the `libmtfa.a` consumed by `va/` and `guile-development/`. |
| `guile-development/` | `dcssf-integration-worktree/guile-development/` | Uses `../mtfa_libraries` and `../va` for in-repository headers and `libmtfa.a`. |
| `mtfa_scm/mtfa/` | `dcssf-integration-worktree/mtfa_scm/mtfa/` | Scheme sources generate `.go` files with `guild`; deployment of compiled modules is opt-in. |

The candidate is a flat, independent source root. The integration worktree’s Git metadata and history are not copied. The historical `dcssf/` tree was not read or used.

## Source selection and differences

The four source directories contained 168 regular files. The candidate contains 159 regular files. Nine generated VA parser files were omitted because the `va/Makefile` recreates them from versionable `.l` and `.y` inputs and removes them in `clean`: `parser.tab.cpp`, `parser.tab.hpp`, `lex.yy.cpp`, `va_scanner.cpp`, `va_parser.cpp`, `va_parser.hpp`, `location.hh`, `position.hh`, and `stack.hh`. No object files, `.d` dependency files, static/shared libraries, executables, or compiled Guile `.go` files were present in the source folders.

The four Makefiles were adjusted in the candidate only. In-tree component paths now use `../mtfa_libraries` and `../va`; extension installation is explicit rather than part of `all`. Comment-only obsolete Nestor/Inuit email/SMTP examples, sample credentials, and machine-local deployed-path comments were removed or replaced in the candidate. No executable source logic was removed for those edits.
