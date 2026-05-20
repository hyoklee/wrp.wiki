# Sharing GPU Memory Between Aurora Compute Nodes

## Network: HPE Slingshot 11

- 8 NICs × 200 Gb/s = **1.6 Tb/s aggregate per node**
- Dragonfly+ topology; NICs connect via PCIe to CPUs
- GPU memory transfer path: `GPU HBM → PCIe → Slingshot NIC → HSN → NIC → PCIe → GPU HBM`

---

## Intra-node (same node, 6 PVC GPUs)

XeLink connects GPUs directly — no network involved:

```cpp
// SYCL USM peer copy via XeLink
sycl::queue q(device);
auto* src = sycl::malloc_device<float>(N, q);
auto* dst = sycl::malloc_device<float>(N, q_peer);
q.memcpy(dst, src, N * sizeof(float)).wait();  // XeLink path
```

XeLink bandwidth: ~87 GB/s bidirectional per link.

---

## Inter-node (fastest: GPU-aware Intel MPI + RDMA)

Intel MPI on Aurora supports direct GPU-buffer RDMA via Level Zero,
bypassing CPU staging entirely.

### Environment

```bash
module load oneapi/release/2025.3.1
module load mpich/opt/5.0.0.aurora_test.3c70a61

export I_MPI_OFFLOAD=1               # enable GPU-direct path
export I_MPI_OFFLOAD_RDMA=1         # use RDMA for GPU buffers
export I_MPI_OFFLOAD_DEVICE_KIND=level_zero
export FI_CXI_RX_MATCH_MODE=software
export MPIR_CVAR_CH4_OFI_ENABLE_SCALABLE_ENDPOINTS=1
```

### Point-to-point

```cpp
#include <mpi.h>
#include <sycl/sycl.hpp>

sycl::queue q;
float* gpu_buf  = sycl::malloc_device<float>(N, q);
float* recv_buf = sycl::malloc_device<float>(N, q);

// Direct GPU-to-GPU across nodes — no host staging copy
MPI_Sendrecv(gpu_buf,  N, MPI_FLOAT, dest, 0,
             recv_buf, N, MPI_FLOAT, src,  0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

---

## SHMEM-like One-sided (MPI RMA + SYCL USM)

Aurora's MPICH does not include OpenSHMEM (`oshcc`/`shmem.h` are absent).
The equivalent is **MPI RMA** (`MPI_Win_create` + `MPI_Put`/`MPI_Get`) on
SYCL USM shared memory — semantically identical to SHMEM put/get.

### Build

```bash
mpicxx -std=c++17 -fsycl -O2 -o gpu_shmem_test gpu_shmem_test.cpp
```

### Pattern

```cpp
#include <sycl/sycl.hpp>
#include <mpi.h>
#include <unistd.h>

// Allocate USM shared memory — visible to both CPU and GPU
float* win_buf = sycl::malloc_shared<float>(N, q);

// Fill from GPU kernel
q.parallel_for(sycl::range<1>(N), [=](sycl::id<1> i) {
    win_buf[i] = (float)rank;
}).wait();

// Create MPI window on USM buffer
MPI_Win win;
MPI_Win_create(win_buf, N * sizeof(float), sizeof(float),
               MPI_INFO_NULL, MPI_COMM_WORLD, &win);

// SHMEM-like put into peer's window
int peer = 1 - rank;
MPI_Win_lock(MPI_LOCK_EXCLUSIVE, peer, 0, win);
MPI_Put(win_buf, N, MPI_FLOAT, peer, 0, N, MPI_FLOAT, win);
MPI_Win_unlock(peer, win);

// SHMEM-like get from peer into GPU device buffer
float* gpu_work = sycl::malloc_device<float>(N, q);
MPI_Win_lock(MPI_LOCK_SHARED, peer, 0, win);
MPI_Get(gpu_work, N, MPI_FLOAT, peer, 0, N, MPI_FLOAT, win);
MPI_Win_unlock(peer, win);

MPI_Win_free(&win);
sycl::free(win_buf, q);
sycl::free(gpu_work, q);
```

### Source

```
/home/hyoklee/clio-core/gpu_shmem_test/gpu_shmem_test.cpp
/home/hyoklee/bin/gpu_shmem_test
```

---

## Test Result (Job 8429827, 2026-04-09)

```
=== GPU SHMEM Test (MPI RMA + SYCL USM) ===
Nodes: x4519c2s3b0n0  x4519c2s4b0n0

[rank 0] GPU: Intel(R) Data Center GPU Max 1550
[rank 1] GPU: Intel(R) Data Center GPU Max 1550
[rank 0] win_buf initialised: 1.0 x 1024
[rank 1] win_buf initialised: 2.0 x 1024
[rank 0] MPI_Put PASSED: received 2.0 x 1024 from rank 1
[rank 1] MPI_Put PASSED: received 1.0 x 1024 from rank 0
[rank 0] MPI_Get PASSED: got 2.0 x 1024 from rank 1 into GPU buffer
[rank 0] Bandwidth (MPI_Put 32MB x 10): 1.19 GB/s  (0.283 s total)

GPU SHMEM TEST PASSED
```

---

## Collective Communications: oneCCL

For all-reduce / broadcast across nodes (e.g. distributed training):

```cpp
#include <oneapi/ccl.hpp>

ccl::init();
auto kvs    = ccl::create_main_kvs();
auto comm   = ccl::create_communicator(size, rank, kvs);
auto stream = ccl::create_stream(queue);

float* send_buf = sycl::malloc_device<float>(N, queue);
float* recv_buf = sycl::malloc_device<float>(N, queue);

// All-reduce directly on GPU HBM buffers across all nodes
ccl::allreduce(send_buf, recv_buf, N,
               ccl::datatype::float32,
               ccl::reduction::sum,
               comm, stream).wait();
```

```bash
export CCL_WORKER_COUNT=4
export CCL_ATL_TRANSPORT=ofi
export FI_PROVIDER=cxi
```

---

## Summary

| Approach | API | Best for | Measured / Peak BW |
|----------|-----|----------|--------------------|
| GPU-aware MPI point-to-point | `MPI_Sendrecv` on device ptrs | Pipelines, halo exchange | ~100–150 GB/s peak |
| MPI RMA (SHMEM-like put/get) | `MPI_Put`/`MPI_Get` on USM | One-sided, irregular access | 1.19 GB/s (serialized lock) |
| oneCCL | `ccl::allreduce` etc. | Distributed training collectives | Full HSN bandwidth |
| XeLink (intra-node only) | `sycl::memcpy` peer | Fastest within one node | ~87 GB/s per link |

> **Note on RMA bandwidth:** The 1.19 GB/s measured result uses
> `MPI_Win_lock`/`MPI_Win_unlock` per transfer, which serializes each
> operation. Using `MPI_Win_lock_all` + `MPI_Win_flush` in a pipeline,
> or switching to `MPI_Isend`/`MPI_Irecv`, would approach the
> Slingshot theoretical peak.
