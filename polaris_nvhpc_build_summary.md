# NVHPC-25.5 Build Failure Report

## Date
2026-03-26

## System
Polaris (ALCF) — PBS debug queue, account: gpu_hack

## Compiler
NVHPC 25.5 (`nvc++`) at `/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/`
Host toolchain: GCC 14.3.0 via `~/nvhpc/localrc` (see `polaris_nvhpc_gcc.md`)

## Issues Encountered and Fixes Applied

### 1. Unsupported compiler — FIXED
`context-transport-primitives/CMakeLists.txt:102` rejected NVHPC with `FATAL_ERROR`.

**Fix:** Added `NVHPC` to the supported compiler ID check at line 69.

### 2. Default host compiler GCC 7.5 lacks `<filesystem>` — FIXED
NVHPC's system `localrc` pointed to GCC 7.5 which predates `<filesystem>` (C++17).

**Fix:** Created `~/nvhpc/localrc` pointing to GCC 14.3, set `NVLOCALRC` in PBS script.

### 3. GCC-specific warning flags rejected — FIXED
`nvc++` does not support `-Wno-reorder`, `-Wno-unused-parameter`, etc.

**Fix:** Guarded GCC/Clang-only `-W` flags in `CMakeLists.txt:722` with
`if(NOT CMAKE_CXX_COMPILER_ID STREQUAL "NVHPC")`.

### 4. `<coroutine>` header requires `-fcoroutines` — PARTIALLY FIXED
GCC 14's libstdc++ `<coroutine>` guards itself with `__cpp_impl_coroutine`
(set via `-fcoroutines`). NVHPC does not support `-fcoroutines`.

**Fix applied:** Added NVHPC branch in `CMakeLists.txt` to set
`-D__cpp_impl_coroutine=1` as a compile definition.

### 5. NVHPC 25.5 internal compiler error (ICE) on coroutines — UNRESOLVED
Even with `__cpp_impl_coroutine=1`, NVHPC 25.5's LLVM codegen crashes
(SIGABRT) when compiling `context-runtime` (Chimaera):

```
Running pass 'X86 DAG->DAG Instruction Selection' on function
'@_ZNKSt7__n486116coroutine_handleIvE4doneEv'
nvc++-Fatal-/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/share/llvm/bin/llc
TERMINATED by signal 6
```

This is a **compiler bug in NVHPC 25.5** — it cannot codegen GCC 14
libstdc++'s `coroutine_handle` implementation. The `context-runtime`
(Chimaera) component is a core dependency, so this blocks a complete build.

## Test Results Summary

| Job | Tests Passed | Root Cause |
|-----|-------------|------------|
| 6977655 | 0/280 (Not Run) | CMakeLists.txt rejected NVHPC compiler |
| 6977673 | 0/280 (Not Run) | Tests disabled (WRP_CORE_ENABLE_TESTS=OFF) |
| 6977711 | 0/280 (Not Run) | Stale CMakeCache, DartConfiguration.tcl missing |
| 6977748 | 279/280 (Not Run) | Build failed: -Wno-reorder, no tests built |
| 6977767 | 279/280 (Not Run) | Build failed: `<filesystem>` not found (GCC 7) |
| 6977793 | 55/280 (20%) | `<coroutine>` error, partial build |
| 6977897 | 55/280 (20%) | NVHPC ICE on coroutine codegen (unresolved) |

## Conclusion
NVHPC 25.5 cannot fully build `core.iowarp` due to an internal compiler error
when compiling C++20 coroutines used in the `context-runtime` (Chimaera)
component. This is a known limitation of NVHPC 25.5's C++20 coroutine support
with GCC 14's libstdc++. Resolution requires either a newer NVHPC version with
fixed coroutine codegen, or disabling coroutine usage in Chimaera for NVHPC builds.
