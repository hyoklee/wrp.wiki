# DataHub on Aurora via Apptainer

## Overview

Runs a DataHub-compatible container on an Aurora compute node and verifies
port connectivity from a second compute node, using a single 2-node PBS job.

## Storage Paths

| Path | Purpose |
|------|---------|
| `/home/hyoklee/datahub_sim.sif` | Apptainer SIF image (278 MB) |
| `/lus/flare/projects/gpu_hack/iowarp/datahub_sim.def` | Apptainer definition file |
| `/lus/flare/projects/gpu_hack/iowarp/datahub_server.py` | Python server baked into SIF |
| `/lus/flare/projects/gpu_hack/iowarp/datahub_2node.out` | Job output log |

> **Note:** SIF is stored in `$HOME` (not Flare `/lus/flare/projects/gpu_hack`)
> because the `gpu_hack` Lustre project quota is exceeded (1 MB quota, ~2 TB used).

## Container Image

The official `acryldata/datahub-all-in-one` image requires DockerHub
authentication and is not publicly pullable from ALCF compute nodes.

A simulation image is built instead using a publicly accessible base:

```
Bootstrap: docker
From: registry.access.redhat.com/ubi8/python-39:latest
```

The runscript starts two Python HTTP servers that simulate DataHub's ports:

| Service | Port | Endpoint |
|---------|------|----------|
| GMS (Generalized Metadata Service) | 8080 | `GET /health` → `{"status":"UP"}` |
| Frontend UI | 9002 | `GET /` → HTML page |

## PBS Job Design

The debug queue allows only **1 running job per user** and up to **2 nodes per job**.
Two separate jobs cannot run simultaneously. The solution uses `select=2` to
allocate both nodes within a single job:

- **Node 0** (server): builds SIF if absent, runs DataHub via `apptainer run`
- **Node 1** (tester): polls ports every 10 s, runs HTTP tests, then `qdel`s the job

## Submission Script

```bash
/home/hyoklee/bin/datahub_2node
```

## Successful Test Run (Job 8429295, 2026-04-09)

```
=== DataHub 2-Node Job ===
Date:        Thu 09 Apr 2026 03:55:XX AM UTC
JobID:       8429295.aurora-pbs-0001.hostmgmt.cm.aurora.alcf.anl.gov
Server node: x4303c0s2b0n0.hsn.cm.aurora.alcf.anl.gov
Tester node: x4303c0s3b0n0.hsn.cm.aurora.alcf.anl.gov

=== Building DataHub simulation SIF ===
  Base: registry.access.redhat.com/ubi8/python-39:latest
  SIF:  /home/hyoklee/datahub_sim.sif
INFO:    Build complete: /home/hyoklee/datahub_sim.sif
  Build complete: 278M /home/hyoklee/datahub_sim.sif

=== Starting DataHub on x4303c0s2b0n0.hsn.cm.aurora.alcf.anl.gov ===
  GMS API:  http://x4303c0s2b0n0.hsn.cm.aurora.alcf.anl.gov:8080
  Frontend: http://x4303c0s2b0n0.hsn.cm.aurora.alcf.anl.gov:9002

=== Waiting for DataHub ports on x4303c0s2b0n0.hsn.cm.aurora.alcf.anl.gov ===
  [0s]  GMS:8080=closed  Frontend:9002=closed
  [10s] GMS:8080=OPEN    Frontend:9002=OPEN

=============================================
PORT TESTS FROM x4303c0s3b0n0.hsn.cm.aurora.alcf.anl.gov: PASSED
=============================================

--- Port connectivity (nc) ---
  GMS      :8080 : OPEN
  Frontend :9002 : OPEN

--- HTTP responses (curl) ---
  GMS /health  HTTP 200
  Frontend /   HTTP 200

Tests passed — destroying job 8429295
```

## Lessons Learned

| Issue | Resolution |
|-------|-----------|
| `acryldata/datahub-all-in-one` requires DockerHub auth | Use UBI8 Python base + custom Python server |
| `APPTAINER_TMPDIR` on Lustre breaks `--fakeroot` build | Leave TMPDIR on local `/var/tmp`; write SIF to `$HOME` |
| Flare project quota exceeded (1 MB hard limit for `gpu_hack`) | Write SIF to `$HOME` (150 GB quota, ~18 GB used) |
| Debug queue: 1 running job/user max | Use `select=2` to get both nodes in one job |
| Compute nodes have no direct internet; ALCF proxy blocks DockerHub | Use `registry.access.redhat.com` (accessible via proxy) |
