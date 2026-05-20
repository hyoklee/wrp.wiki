# Build & CTest Summary

**Date:** 2026-03-25
**Branch:** `fix/remove-gnu-from-install-script`
**CMake Preset:** `debug` (with overrides)

---

## Build Configuration

| Option | Value |
|--------|-------|
| Compiler | GCC 13.4.0 (Spack) |
| `CC` / `CXX` | `gcc` / `g++` |
| `WRP_CTE_ENABLE_COMPRESS` | OFF (liblz4 not found via pkg-config) |
| `WRP_CTE_ENABLE_ADIOS2_ADAPTER` | OFF (ADIOS2 not installed) |
| `WRP_CORE_ENABLE_GRAY_SCOTT` | OFF (requires ADIOS2) |
| Linker flags | `-L/home/hyoklee/miniconda3/envs/iowarp/lib -Wl,-rpath,...` |

**Note:** Intel `icpx` (default compiler) was replaced with GCC because `libCatch2.so` requires `CXXABI_1.3.15`, which the Spack GCC's `libstdc++` only goes up to `CXXABI_1.3.14`. The conda env's `libstdc++.so.6.0.34` provides the required symbol, so it was added to the linker path.

---

## Test Results

### Login Node

**265 / 293 passed (90%) — 28 failed**

### Compute Node (PBS job `8401456` on `x4516c6s2b0n0`)

**282 / 293 passed (96%) — 11 failed**

### Comparison

| Category | Login Node | Compute Node |
|----------|:----------:|:------------:|
| SHM / Allocator | 14 | 1 |
| Docker / Distributed | 8 | 8 |
| Python Bindings | 6 | 2 |
| **Total failures** | **28** | **11** |

Most SHM/allocator and Python binding tests that failed on the login node pass on the compute node, confirming that shared memory is accessible on Aurora compute nodes.

---

### Remaining Failures (Compute Node)

#### 1. Shared Memory Test (1 failure)
| Test | Label |
|------|-------|
| `ctp_shm_transfer` | msan_skip |

**Root cause:** Still failing despite SHM being available — may require a specific shared memory size or configuration not present by default.

#### 2. Docker / Distributed Integration Tests (8 failures)
| Test | Label |
|------|-------|
| `cr_distributed_integration` | distributed docker integration |
| `cr_expand_induction` | docker expand integration |
| `cr_migrate_integration` | docker integration migrate |
| `cr_recovery_integration` | docker integration recovery |
| `cr_reconnect_integration` | docker integration reconnect |
| `cr_leader_elect_integration` | docker integration leader_elect |
| `cte_distributed_integration` | distributed docker integration |
| `cte_jarvis_deploy_integration` | distributed docker integration jarvis |

**Root cause:** Docker is not available on Aurora compute nodes. These are CI-only tests.

#### 3. Python Bindings Tests (2 failures)
| Test | Label |
|------|-------|
| `test_monitor_python` | bindings monitor msan_skip python |
| `python_telemetry_test` | bindings python telemetry |

**Root cause:** `libmsgpack-c.so.2: cannot open shared object file` — the conda env provides `libmsgpack-c.so.3` but these tests were linked against `.so.2`.

---

## Recommended Fixes

1. **`ctp_shm_transfer`:** Investigate required SHM size/config for the transfer test on Aurora nodes.
2. **Docker tests:** Expected to fail outside a Docker-enabled CI environment; no action needed.
3. **Python bindings:** Install `msgpack-c` 2.x in the conda env, or rebuild against `.so.3`.
