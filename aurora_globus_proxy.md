# Aurora: Data Transfer and Internet Access

**Date:** 2026-03-26

## Data Transfer Node (DTN)

Aurora does not have a traditional DTN hostname (e.g., `aurora-dtn.alcf.anl.gov`). Data transfers are handled via Globus endpoints:

| Filesystem | Globus Endpoint |
|------------|----------------|
| Flare (`/lus/flare`) | `alcf#dtn_flare` |
| Home (`/home`) | Globus Connect Personal only |

**References:**
- https://docs.alcf.anl.gov/aurora/data-management/moving_data_to_aurora/globus/
- https://docs.alcf.anl.gov/data-management/data-transfer/using-globus/

## Internet Access from Compute Nodes

Compute nodes have no direct outbound internet access. HTTP/HTTPS downloads can be routed through the ALCF proxy:

```bash
export http_proxy="http://proxy.alcf.anl.gov:3128"
export https_proxy="http://proxy.alcf.anl.gov:3128"
export ftp_proxy="http://proxy.alcf.anl.gov:3128"
```

Login nodes have direct internet access with no proxy required.

## Summary

| | Login Node | Compute Node |
|---|:---:|:---:|
| Direct internet (HTTP/HTTPS) | Yes | No |
| Via `proxy.alcf.anl.gov:3128` | N/A | Yes |
| Globus transfers | Yes | N/A |

## Relevance to CDash Submission

`ctest -D ExperimentalSubmit` must run from the login node (or use the proxy on a compute node). The `~/bin/core` script handles this by polling `qstat` from the login node and running `ExperimentalSubmit` after the PBS job finishes.
