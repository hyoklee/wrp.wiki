# Aurora Compute Node Internet Access

**Date:** 2026-03-26

## Summary

Aurora compute nodes have **no outbound internet access**. Login nodes have full internet access with no proxy required.

## Test Details

| | Login Node | Compute Node |
|---|:---:|:---:|
| HTTPS (port 443) | Yes | No |
| HTTP (port 80) | Yes | No |
| Proxy configured | No | No |

**Test method:** `curl -s --max-time 10 https://example.com` submitted via PBS job (`8402192`) on node `x4217c5s0b0n0`. Both HTTP and HTTPS returned no output — connections silently fail.

This was first observed when `ctest -D Experimental` ran on a compute node and the CDash submit phase failed to reach `my.cdash.org:443`.

## Implication for CDash Submission

`ctest -D ExperimentalSubmit` must be run from the **login node**. The `~/bin/core` script handles this by:

1. Running `ExperimentalStart` → `ExperimentalConfigure` → `ExperimentalBuild` → `ExperimentalTest` → `ExperimentalCoverage` inside the PBS job on the compute node.
2. Polling `qstat` from the login node until the job finishes.
3. Running `ExperimentalSubmit` from the login node where HTTPS is available.
