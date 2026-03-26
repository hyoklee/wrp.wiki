# NVHPC 25.5 Host Compiler Findings on Polaris

## Date
2026-03-26

## Summary
NVHPC 25.5 (`nvc++`) is NVIDIA's C++ compiler (formerly PGI, acquired 2013).
It does not ship its own C++ standard library — it relies on a system GCC
installation as a host toolchain for libstdc++ headers and linking.

## Default Host Compiler
Configured at install time via `makelocalrc` to use **GCC 7.5.0**:

```
# /opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/localrc
set GCCDIR=/usr/lib64/gcc/x86_64-suse-linux/7/;
set GCCVERSION=70500;
# GCC version 7.5.0
# makelocalrc executed by root Thu Oct 16 22:12:38 UTC 2025
```

GCC 7's libstdc++ predates the standardization of `<filesystem>` (added in
GCC 8 / C++17), causing build failures when code includes `<filesystem>`.

## Available GCC Versions on Polaris
```
/usr/lib64/gcc/x86_64-suse-linux/7    (default for NVHPC)
/usr/lib64/gcc/x86_64-suse-linux/12
/usr/lib64/gcc/x86_64-suse-linux/13
/usr/lib64/gcc/x86_64-suse-linux/14   (used by core.iowarp GCC builds)
```

## Fix: Per-User GCC 14 Toolchain
Created `~/nvhpc/localrc` by copying the system localrc and updating all
GCC 7 paths to GCC 14:

```bash
cp /opt/nvidia/hpc_sdk/Linux_x86_64/25.5/compilers/bin/localrc ~/nvhpc/localrc
sed -i 's|x86_64-suse-linux/7/|x86_64-suse-linux/14/|g
        s|/usr/include/c++/7|/usr/include/c++/14|g
        s|GCCVERSION=70500|GCCVERSION=140300|g' ~/nvhpc/localrc
```

Set at build time via environment variable:
```bash
export NVLOCALRC=/home/hyoklee/nvhpc/localrc
```

This is applied in `~/bin/core_nvhpc` before invoking cmake.

## Compiler Roles
| Component | Description |
|-----------|-------------|
| `nvc++`   | NVIDIA's C++ compiler front-end (formerly PGI) — does the compilation |
| GCC 7.5.0 | System host toolchain — provides libstdc++ headers and linker support |
| GCC 14.3.0 | Replacement host toolchain used after fix — has `<filesystem>` support |
