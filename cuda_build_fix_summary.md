# CUDA Build Fix Summary (cuda-debug preset, GCC 14 backend)

**Date:** 2026-03-31
**Preset:** `cuda-debug` (`cmake --preset=cuda-debug`)
**Script:** `~/bin/core_gpu`
**CDash build:** https://my.cdash.org/builds/3448531/configure

---

## Problem

The `cuda-debug` CMake preset was failing to build and hanging during tests due to seven distinct issues:

1. **GCC 7.5 used as nvcc backend** — the system default `g++` is 7.5.0, which lacks full C++17 support (`<filesystem>` is experimental only). The `core_gpu` PBS script did not specify a modern compiler.
2. **`PATH_MAX` undefined** — NVHPC did not pull in `<limits.h>` automatically.
3. **`<filesystem>` not available** — stale include in a header, and GCC 7 cannot open `<filesystem>`.
4. **`size_t` type mismatch** — `hshm::size_t` (`unsigned long long`) passed where `::size_t` (`unsigned long`) was expected by `zmq_getsockopt`.
5. **`chimaera_autogen_coverage_tests` built unconditionally** — the test links against CAE (`WRP_CORE_ENABLE_CAE`) targets that are disabled in the `cuda-debug` preset.
6. **`get_directory_property` called on unprocessed directories** — the CMake configure-time lock loop iterated all four component directories using only `IS_DIRECTORY`, but CAE/CEE directories are not added via `add_subdirectory` when disabled.
7. **GPU tests hang with no timeout** — tests 49–52 (`test_gpu_shm_mmap`, `test_local_serialize_gpu`, `test_local_transfer_gpu`, `test_gpu_runtime`) hung indefinitely when no CUDA-capable device was accessible (MIG mode on local A100).

---

## Fixes Applied

### 1. `~/bin/core_gpu` — Use GCC 14 and set library path

Added `NVHPC_LOCALRC`, GCC 14 compiler flags, and `LD_LIBRARY_PATH` for `libcudart.so.12`:

```bash
export NVHPC_LOCALRC=/home/hyoklee/nvhpc/localrc
export LD_LIBRARY_PATH=/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/cuda/12.9/lib64:${LD_LIBRARY_PATH}

cmake --preset=cuda-debug \
    -DCMAKE_C_COMPILER=gcc-14 \
    -DCMAKE_CXX_COMPILER=g++-14 \
    -DCMAKE_CUDA_HOST_COMPILER=g++-14 \
    -DSITE=polaris \
    -DBUILDNAME=gpu/r/cnd
```

- `NVHPC_LOCALRC` points nvcc to the GCC 14 headers/libs defined in `~/nvhpc/localrc`.
- `-DCMAKE_CXX_COMPILER=g++-14` ensures host C++ files (non-CUDA) are compiled with GCC 14.
- `-DCMAKE_CUDA_HOST_COMPILER=g++-14` ensures nvcc uses GCC 14 for device code host compilation.
- `LD_LIBRARY_PATH` makes `libcudart.so.12` visible to the linker when linking CUDA shared libraries.

### 2. `context-transport-primitives/src/system_info.cc` — Add `<climits>` for `PATH_MAX`

```cpp
// Added:
#include <climits>
```

`PATH_MAX` is defined in `<climits>` / `<limits.h>`. NVHPC does not include it implicitly.

### 3. `context-transport-primitives/include/hermes_shm/util/logging.h` — Remove unused `<filesystem>`

```cpp
// Removed:
#include <filesystem>
```

The header included `<filesystem>` but never used it. GCC 7 cannot open `<filesystem>` as a standard header (it is experimental-only in GCC 7).

### 4. `context-transport-primitives/include/hermes_shm/lightbeam/zmq_transport.h` — Qualify `size_t`

```cpp
// Before:
size_t opt_len = sizeof(zmq_events);

// After:
::size_t opt_len = sizeof(zmq_events);
```

In this translation unit `size_t` resolved to `hshm::size_t` (`unsigned long long`), but `zmq_getsockopt` expects `size_t *` (`unsigned long`). Using `::size_t` explicitly selects the global C standard type.

### 5. `context-runtime/test/unit/CMakeLists.txt` — Guard autogen coverage test behind `WRP_CORE_ENABLE_CAE`

```cmake
if(WRP_CORE_ENABLE_CAE)
  add_executable(${AUTOGEN_COVERAGE_TEST_TARGET} ...)
  ...
endif()  # WRP_CORE_ENABLE_CAE
```

Also updated the `install(TARGETS ...)` block to conditionally include `${AUTOGEN_COVERAGE_TEST_TARGET}` only when CAE is enabled. The `cuda-debug` preset sets `WRP_CORE_ENABLE_CAE=OFF`, so this test must not be built in that configuration.

### 6. `CMakeLists.txt` — Guard `_chimaera_lock_tests_recursive` per enabled component

The root CMakeLists iterated over all four component directories using only `IS_DIRECTORY`, calling `get_directory_property(... DIRECTORY ...)` on directories never processed by `add_subdirectory`. Fixed by pairing each directory with its enable flag:

```cmake
foreach(_component_dir_pair
        "context-runtime:WRP_CORE_ENABLE_RUNTIME"
        "context-transfer-engine:WRP_CORE_ENABLE_CTE"
        "context-assimilation-engine:WRP_CORE_ENABLE_CAE"
        "context-exploration-engine:WRP_CORE_ENABLE_CEE")
  ...
  if(${_component_flag} AND IS_DIRECTORY ...)
    _chimaera_lock_tests_recursive(...)
  endif()
endforeach()
```

### 7. GPU test CMakeLists — Add 60-second timeout to all GPU tests

Tests 49–52 hung indefinitely on the local machine because the A100 is in MIG mode and CUDA runtime returns `Error 100: no CUDA-capable device is detected`. Without a timeout, ctest blocks forever.

Added `TIMEOUT 60` to all four GPU tests:

| File | Test |
|------|------|
| `context-transport-primitives/test/unit/gpu/CMakeLists.txt` | `test_gpu_shm_mmap` |
| `context-transport-primitives/test/unit/gpu/CMakeLists.txt` | `test_local_serialize_gpu` |
| `context-transport-primitives/test/unit/gpu/CMakeLists.txt` | `test_local_transfer_gpu` |
| `context-transport-primitives/test/unit/gpu/runtime/CMakeLists.txt` | `test_gpu_runtime` |

```cmake
set_tests_properties(<test_name> PROPERTIES TIMEOUT 60)
```

With the timeout in place, all four tests fail fast (< 0.1 s each) on nodes without a directly accessible GPU, and will pass normally on Polaris where PBS allocates GPUs (`ngpus=4`).

---

## Build Result

```
[100%] Built target test_core_client_config
[100%] Built target test_reorganize_blob
[100%] Built target test_restart
```

Build completed successfully with no errors. Warnings only (unreachable code, `PUBLIC_HEADER DESTINATION` advisory).

Tests 1–48 passed. Tests 49–52 (GPU) fail fast with `CUDA Error 100: no CUDA-capable device is detected` due to MIG mode on the local A100 — expected to pass on Polaris with PBS GPU allocation.

---

## Environment

| Item | Value |
|------|-------|
| CUDA | 12.9 (nvcc V12.9.41) |
| GCC backend | 14.3.0 (`g++-14`) |
| Previous GCC default | 7.5.0 |
| Platform | Linux x86_64 (SUSE), Polaris (ALCF) |
| `libcudart` | `/opt/nvidia/hpc_sdk/Linux_x86_64/25.5/cuda/12.9/lib64/libcudart.so.12` |
| localrc | `~/nvhpc/localrc` (GCC 14 paths, `GCCVERSION=140300`) |
