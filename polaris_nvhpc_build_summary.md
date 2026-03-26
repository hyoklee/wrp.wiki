# NVHPC-25.5 Build Failure Report

## Date
2026-03-26

## System
Polaris (ALCF), PBS job `6977655.polaris-pbs-01.hsn.cm.polaris.alcf.anl.gov`
(queue: debug, account: gpu_hack)

## Compiler
NVHPC 25.5 (`nvc` / `nvc++`) at `/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/`

## CMake Invocation
```
cmake -B build_nvhpc \
    -DCMAKE_C_COMPILER=/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/nvc \
    -DCMAKE_CXX_COMPILER=/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/nvc++ \
    -DSITE=polaris \
    -DBUILDNAME=nvhpc/r/cnd
```

## Error
```
CMake Error at context-transport-primitives/CMakeLists.txt:102 (message):
  Unsupported compiler NVHPC

-- Configuring incomplete, errors occurred!
```

## Root Cause
`context-transport-primitives/CMakeLists.txt` line 69 only accepts the following
compiler IDs: `GNU`, `Clang`, `AppleClang`, `MinGW`, `Intel`, `MSVC`.
NVHPC reports `CMAKE_CXX_COMPILER_ID` as `NVHPC`, which falls through to the
`FATAL_ERROR` at line 102.

## Fix Required
Add `NVHPC` to the supported compiler condition at line 69 of
`context-transport-primitives/CMakeLists.txt`. NVHPC accepts GCC-compatible
flags (`-g`, `-O0`, `-O3`, `-Wfatal-errors`) so it can share the GNU/Clang branch.
