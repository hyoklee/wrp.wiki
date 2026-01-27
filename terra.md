# TERRA Fusion HDF5 Lat/Lon Dataset Converter

## Goal

The goal of the experiment is to measure
IOWarp core's I/O performance.

Start with 1 node with 1 task, 2 tasks, 4 tasks, and 8 tasks.
Then, use 2 nodes, 4 nodes and 8 nodes with
1 task, 2 tasks, 4 tasks, and 8 tasks.
A task is equivalent to a thread.

Collect time and I/O bandwidth.
Summarize the results at the end.


## Overview

This document describes how to read 64 latitude/longitude datasets
from a sample TERRA Fusion HDF5 file.

TERRA Fusion integrates data from multiple instruments
on NASA's Terra satellite (ASTER, CERES, MISR, MODIS, MOPITT)
into unified HDF5 files with common geolocation grids.

## Dataset Structure

TERRA Fusion HDF5 files typically contain geolocation data
at different spatial resolutions:

### Common Lat/Lon Dataset Paths

1. **ASTER Geolocation** (15m resolution)
   - `/ASTER/VNIR/Latitude`
   - `/ASTER/VNIR/Longitude`

2. **MODIS Geolocation** (1km resolution)
   - `/MODIS/Geolocation/Latitude`
   - `/MODIS/Geolocation/Longitude`

3. **MISR Geolocation** (275m resolution)
   - `/MISR/Geolocation/Latitude`
   - `/MISR/Geolocation/Longitude`

4. **CERES Geolocation** (20km resolution)
   - `/CERES/Geolocation/Latitude`
   - `/CERES/Geolocation/Longitude`

## Sample File Location

```
/mnt/common/datasets-staging/TERRA_BF_L1B_O10204_20011118010522_F000_V001.h5
```

## Prerequisites

### IOWarp Installation

The IOWarp runtime and tools must be installed. Verify these executables are available:

- `chimaera_start_runtime` - Starts the Chimaera runtime
- `chimaera_compose` - Creates ChiMod containers from YAML config
- `wrp_cae_omni` - Processes OMNI files for data assimilation

### Build Directory

The build directory should contain:
- `bin/chimaera_start_runtime`
- `bin/wrp_cae_omni`
- `bin/test_terra_assim` (test executable)

## Steps

### 1. Write an OMNI File

OMNI (Object Migration and Negotiation Interface) is a YAML-based configuration
format that specifies what datasets to read and how to read them with the
Content Assimilation Engine (CAE).

Pick 8 lat/lon pairs per sensor from 4 sensors totaling 64 datasets
in the sample Terra Fusion file.

#### OMNI File Format

```yaml
version: "1.0"

transfers:
  - name: "terra_lat_lon_assimilation"
    description: "Load TERRA lat/lon datasets into CTE"

    # Source: HDF5 file with dataset path
    # Format: hdf5::/path/to/file.h5
    src: "hdf5::/mnt/common/datasets-staging/TERRA_BF_L1B_O10204_20011118010522_F000_V001.h5"

    # Destination: Tag name in CTE
    # Format: iowarp::<tag_name>
    dst: "iowarp::terra_geolocation"

    # Format type (must be "hdf5" for HDF5 files)
    format: "hdf5"

    # Optional: Dataset filtering using glob patterns
    dataset_filter:
      include_patterns:
        - "*/Geolocation/Latitude"
        - "*/Geolocation/Longitude"
        - "/ASTER/*/Latitude"
        - "/ASTER/*/Longitude"
      exclude_patterns:
        - "*/Calibration/*"
```

#### Example File Location

```
./master/context-assimilation-engine/test/unit/hdf5_assim/hdf5_assim_omni.yaml
```

#### Naming Convention

Save OMNI files as `terra_omni_<nodes>n_<tasks>t.yaml`:
- `terra_omni_1n_1t.yaml` - 1 node, 1 task
- `terra_omni_2n_4t.yaml` - 2 nodes, 4 tasks
- `terra_omni_8n_8t.yaml` - 8 nodes, 8 tasks

### 2. Create a Runtime Configuration File

Create a YAML configuration file for the Chimaera runtime:

```yaml
---
# Terra HDF5 Test Configuration

workers:
  sched_threads: 8      # Adjust based on task count
  slow_threads: 8

memory:
  main_segment_size: 8GB
  client_data_segment_size: 4GB
  runtime_data_segment_size: 4GB

networking:
  port: 8080
  neighborhood_size: 32
  hostfile: /path/to/hostfile

logging:
  level: info
  file: /tmp/chimaera_terra.log

runtime:
  stack_size: 65536
  queue_depth: 10000
  lane_map_policy: round_robin
  heartbeat_interval: 1000

compose:
  - mod_name: wrp_cte_core
    pool_name: wrp_cte_core
    pool_query: local
    pool_id: "512.0"

    storage:
      - path: /tmp/terra_storage/device0
        bdev_type: file
        capacity_limit: 20GB
        score: 0.25

    dpe:
      dpe_type: max_bw

    targets:
      neighborhood: 4
      default_target_timeout_ms: 60000
      poll_period_ms: 5000
```

### 3. Read Data and Write a CSV File

After reading a dataset, dump the content into a CSV file
under `/mnt/common/hyoklee/data/`.

The CSV file name should start with the IP address of a node.

Example:

```
172_20_101_25_terra_distributed_test_ASTER_granule_01052002014209_Geolocation_Longitude_chunk_0_tag0_1.csv
```

### 4. Distribute Tasks via SLURM

Each test run in the experiment should be submitted via a SLURM job.

#### SLURM Script Template

Create `run_terra_test.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=terra_test
#SBATCH --nodes=4                    # Number of nodes
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=8            # Number of tasks (threads)
#SBATCH --time=02:00:00
#SBATCH --output=terra_%j.out
#SBATCH --error=terra_%j.err
#SBATCH --exclusive

set -e

# Configuration
BUILD_DIR="${SLURM_SUBMIT_DIR}/build"
CONFIG_DIR="${SLURM_SUBMIT_DIR}/terra_config_${SLURM_JOB_ID}"
HOSTFILE="${CONFIG_DIR}/hostfile"
TERRA_CONFIG="${CONFIG_DIR}/terra_config.yaml"
RESULTS_DIR="${SLURM_SUBMIT_DIR}/terra_results"
STORAGE_DIR="/tmp/terra_${SLURM_JOB_ID}"

mkdir -p "$CONFIG_DIR" "$RESULTS_DIR"

# Generate hostfile from SLURM allocation
scontrol show hostnames "$SLURM_JOB_NODELIST" > "$HOSTFILE"
NUM_NODES=$(wc -l < "$HOSTFILE")

# Create storage directories on all nodes
srun --nodes=$NUM_NODES --ntasks=$NUM_NODES \
    mkdir -p "${STORAGE_DIR}/device0"

# Start runtime on all nodes
START_TIME=$(date +%s)

srun --nodes=$NUM_NODES --ntasks=$NUM_NODES \
    --output="${RESULTS_DIR}/runtime_%t.log" \
    bash -c "export CHI_SERVER_CONF=$TERRA_CONFIG; \
             ${BUILD_DIR}/bin/chimaera_start_runtime" &

RUNTIME_PID=$!
sleep 15  # Wait for runtime initialization

# Run the OMNI processing
${BUILD_DIR}/bin/wrp_cae_omni /path/to/terra_omni.yaml \
    > "${RESULTS_DIR}/omni_output.log" 2>&1

END_TIME=$(date +%s)
ELAPSED_TIME=$((END_TIME - START_TIME))

# Calculate bandwidth
# DATA_SIZE_BYTES should be calculated from the datasets read
DATA_SIZE_MB=1000  # Replace with actual size
BANDWIDTH_MBps=$(echo "scale=2; $DATA_SIZE_MB / $ELAPSED_TIME" | bc)

echo "Execution time: ${ELAPSED_TIME} seconds"
echo "Bandwidth: ${BANDWIDTH_MBps} MB/s"

# Cleanup
kill $RUNTIME_PID 2>/dev/null || true
srun --nodes=$NUM_NODES --ntasks=$NUM_NODES rm -rf "${STORAGE_DIR}"
rm -rf "${CONFIG_DIR}"
```

#### Submitting Jobs

```bash
# Submit the job
sbatch run_terra_test.sh

# Monitor job status
squeue -j <JOB_ID>

# View output logs
tail -f terra_<JOB_ID>.out
```

#### Test Configurations

| Run | Nodes | Tasks/Node | Total Tasks |
|-----|-------|------------|-------------|
| 1   | 1     | 1          | 1           |
| 2   | 1     | 2          | 2           |
| 3   | 1     | 4          | 4           |
| 4   | 1     | 8          | 8           |
| 5   | 2     | 1          | 2           |
| 6   | 2     | 2          | 4           |
| 7   | 2     | 4          | 8           |
| 8   | 2     | 8          | 16          |
| 9   | 4     | 1          | 4           |
| 10  | 4     | 2          | 8           |
| 11  | 4     | 4          | 16          |
| 12  | 4     | 8          | 32          |
| 13  | 8     | 1          | 8           |
| 14  | 8     | 2          | 16          |
| 15  | 8     | 4          | 32          |
| 16  | 8     | 8          | 64          |

### 5. Handle Errors

If a SLURM job fails, check the error logs:

```bash
# View error log
cat terra_<JOB_ID>.err

# View runtime logs
cat terra_results/runtime_*.log
```

Common errors and solutions:

| Error | Solution |
|-------|----------|
| "Chimaera IPC not initialized" | Ensure runtime is started before running tests |
| "Failed to load OMNI file" | Check YAML syntax and file paths |
| "Module not found: wrp_cae_core" | Verify LD_LIBRARY_PATH includes build directory |
| "Pool already exists" | Destroy existing pool or use different pool ID |

Keep fixing the code until all 16 runs succeed.
Use previous code fixes from ../core.20251230/ or ../core.20260109/
if necessary.

### 6. Summarize in a .md File

Once all tests succeed, summarize the results in the `terra_result.md` file.

#### Result Table Format

```markdown
# TERRA Fusion I/O Performance Results

## Test Environment
- Date: YYYY-MM-DD
- HDF5 File: TERRA_BF_L1B_O10204_20011118010522_F000_V001.h5
- Total Datasets: 64 (16 lat/lon pairs × 4 sensors)
- Total Data Size: XXX GB

## Results

| Nodes | Tasks | Total Tasks | Time (s) | Bandwidth (MB/s) |
|-------|-------|-------------|----------|------------------|
| 1     | 1     | 1           |          |                  |
| 1     | 2     | 2           |          |                  |
| 1     | 4     | 4           |          |                  |
| 1     | 8     | 8           |          |                  |
| 2     | 1     | 2           |          |                  |
| 2     | 2     | 4           |          |                  |
| 2     | 4     | 8           |          |                  |
| 2     | 8     | 16          |          |                  |
| 4     | 1     | 4           |          |                  |
| 4     | 2     | 8           |          |                  |
| 4     | 4     | 16          |          |                  |
| 4     | 8     | 32          |          |                  |
| 8     | 1     | 8           |          |                  |
| 8     | 2     | 16          |          |                  |
| 8     | 4     | 32          |          |                  |
| 8     | 8     | 64          |          |                  |

## Analysis
- [Observations about scaling behavior]
- [Bottlenecks identified]
- [Recommendations]
```

## Reference Documentation

- [OMNI File Format](../core.20251230/context-assimilation-engine/docs/omni.md)
- [CAE Launch Guide](../core.20251230/context-assimilation-engine/docs/launch.md)
- [Distributed Test README](../core.20251230/context-transfer-engine/test/unit/distributed/README.md)
