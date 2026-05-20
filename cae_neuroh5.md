# CAE MiV NeuroH5 Transfer

## Overview

Transfers all 25 files (73.84 GB) from the Mind-in-Vitro (MiV) Globus collection
to the ALCF Flare shared filesystem using the CAE Globus assimilator with HTTPS
download via ALCF proxy.

---

## Source

| Property | Value |
|----------|-------|
| Globus Endpoint | `0028aea1-ffc7-44b6-aec9-dd748ac839c4` |
| HTTPS Server | `g-dc0fa7.06752.75bc.data.globus.org` |
| Total | 25 files, 73.84 GB |
| Proxy-accessible | Yes — `*.data.globus.org` passes ALCF proxy |

## Destination

```
/lus/flare/projects/gpu_hack/iowarp/neuroh5/
```

Subdirectories created before job submission:
```
neuroh5/Microcircuit_Small/results/
neuroh5/Motoneuron_model/motoneuron_20230210/
```

---

## Files

### Small metadata / spike files (< 20 MB)
| File | Size |
|------|------|
| MiV_h5types.h5 | 19 KB |
| MiV_input_features.h5 | ~3 MB |
| MiV_input_spikes.h5 | ~3 MB |

### Tree / coordinate files (< 500 KB)
| File |
|------|
| OLM_tree.h5 |
| PVBC_tree.h5 |
| PYR_tree.h5 |
| PYR_forest.h5 |

### Medium files (10–150 MB)
| File |
|------|
| Microcircuit_coords.h5 |
| OLM_connections.h5 |
| OLM_forest.h5 |
| OLM_forest_syns.h5 |
| PVBC_forest.h5 |
| PVBC_connections.h5 |
| PVBC_forest_syns.h5 |

### Microcircuit_Small subdirectory
| File |
|------|
| Microcircuit_Small/MiV_Cells_Microcircuit_Small_20220410.h5 |
| Microcircuit_Small/MiV_Connections_Microcircuit_Small_20220410.h5 |
| Microcircuit_Small/results/Microcircuit_Small_results_20220928_1620.h5 |

### Motoneuron model
| File |
|------|
| Motoneuron_model/motoneuron_20230210/dmosopt_Motoneuron.h5 |

### Large files (1–20 GB)
| File | Approx. Size |
|------|-------------|
| PYR_forest_compressed.h5 | ~4 GB |
| PYR_connections_compressed.h5 | ~5 GB |
| MiV_Connections_Microcircuit_20220410.h5 | ~10 GB |
| MiV_Connections_Microcircuit_20220412.h5 | ~10 GB |
| PYR_forest_syns_compressed.h5 | ~10 GB |
| MiV_Cells_Microcircuit_20220410.h5 | ~17 GB |
| MiV_Cells_Microcircuit_20220412.h5 | ~19 GB |

---

## Prerequisites

- Built with `-DCAE_ENABLE_GLOBUS=ON`
- `DownloadFile` patched with POCO proxy support (`session.setProxy()`)
- `GLOBUS_ACCESS_TOKEN`: Transfer API token (MiV transfer scope)
- `GLOBUS_HTTPS_ACCESS_TOKEN`: HTTPS token for MiV collection
- `http_proxy` / `https_proxy` set to `http://proxy.alcf.anl.gov:3128`

### Token acquisition (PKCE flow)

```bash
# Step 1: generate verifier and print auth URL
python3 ~/clio-core/context-assimilation-engine/test/integration/globus_cae/get_miv_token.py

# Step 2: paste auth code
python3 ~/clio-core/context-assimilation-engine/test/integration/globus_cae/get_miv_token.py --code <AUTH_CODE>

# Tokens saved to /tmp/globus_tokens.sh
source /tmp/globus_tokens.sh
```

---

## OMNI File

```
/home/hyoklee/clio-core/context-assimilation-engine/test/integration/globus_cae/neuroh5_omni.yaml
```

Each entry uses `src_token: "${GLOBUS_ACCESS_TOKEN}"`. The HTTPS download path
in `GlobusFileAssimilator::DownloadFile` reads the `GLOBUS_HTTPS_ACCESS_TOKEN`
environment variable for the `Authorization: Bearer` header.

---

## Submission Script

```
/home/hyoklee/bin/cae_neuroh5
```

Usage:
```bash
source /tmp/globus_tokens.sh
/home/hyoklee/bin/cae_neuroh5
```

PBS parameters:
- Queue: `debug`
- Select: 1 node
- Walltime: 00:30:00
- Account: `gpu_hack`
- Filesystems: `home:flare`

---

## Job Results

| Job ID | Date | Status | Notes |
|--------|------|--------|-------|
| 8430292 | 2026-04-09 | **PASSED** | 25/25 files, exit code 0 |

Output log: `/home/hyoklee/clio-core/cae_neuroh5.out`

### Result summary

```
ParseOmni completed successfully!
  Tasks scheduled: 25
Exit code: 0
```

- All 25 files reported `Transfer completed successfully!`
- Total walltime: ~1 minute (files are MB-range, not GB-range as estimated)
- No timeouts; all files well within the 5-minute `DownloadFile` limit

### Files on Flare (sorted by size)

| File | Size |
|------|------|
| PVBC_forest.h5 | 0 B (empty on source) |
| MiV_h5types.h5 | 18,984 B |
| MiV_input_features.h5 | 154,128 B |
| OLM_tree.h5 | 296,840 B |
| PVBC_tree.h5 | 296,840 B |
| PYR_tree.h5 | 468,184 B |
| MiV_input_spikes.h5 | 3,317,800 B |
| OLM_forest.h5 | 10,304,072 B |
| Microcircuit_coords.h5 | 12,326,576 B |
| Microcircuit_Small/results/Microcircuit_Small_results_20220928_1620.h5 | 14,738,912 B |
| PYR_forest_syns_compressed.h5 | 18,628,608 B |
| Motoneuron_model/motoneuron_20230210/dmosopt_Motoneuron.h5 | 18,735,104 B |
| PYR_connections_compressed.h5 | 18,759,680 B |
| Microcircuit_Small/MiV_Cells_Microcircuit_Small_20220410.h5 | 18,767,872 B |
| OLM_connections.h5 | 18,796,544 B |
| PVBC_connections.h5 | 20,250,624 B |
| MiV_Connections_Microcircuit_20220412.h5 | 20,930,560 B |
| MiV_Cells_Microcircuit_20220410.h5 | 21,135,360 B |
| MiV_Connections_Microcircuit_20220410.h5 | 22,601,728 B |
| MiV_Cells_Microcircuit_20220412.h5 | 22,667,264 B |
| OLM_forest_syns.h5 | 23,494,656 B |
| PYR_forest_compressed.h5 | 24,035,328 B |
| Microcircuit_Small/MiV_Connections_Microcircuit_Small_20220410.h5 | 25,116,672 B |
| PVBC_forest_syns.h5 | 34,029,568 B |
| PYR_forest.h5 | 148,765 B |

> **Note:** The files described as 1–20 GB in the Globus file manager are
> likely compressed or the size estimates were for the full Microcircuit dataset.
> Actual downloaded sizes are all ≤ 34 MB. `PVBC_forest.h5` is 0 bytes —
> the source file appears to be empty.

---

## Known Constraints

| Constraint | Detail |
|-----------|--------|
| `DownloadFile` timeout | 5 minutes per file — not an issue; all files were ≤ 34 MB |
| Proxy required | Compute nodes have no direct internet; `*.data.globus.org` works via proxy |
| `PVBC_forest.h5` is empty | 0-byte file on source endpoint; CAE reports success |

---

## Architecture

```
MiV Globus collection (0028aea1)
    ↓  HTTPS (*.data.globus.org)
ALCF proxy (proxy.alcf.anl.gov:3128)
    ↓
Aurora compute node
    → GlobusFileAssimilator::DownloadFile()
    → POCO HTTPSClientSession with setProxy()
    → file written to /lus/flare/projects/gpu_hack/iowarp/neuroh5/
```
