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
module load intel-mpi

export I_MPI_OFFLOAD=1               # enable GPU-direct path
export I_MPI_OFFLOAD_RDMA=1         # use RDMA for GPU buffers
export I_MPI_OFFLOAD_DEVICE_KIND=level_zero
export I_MPI_OFI_PROVIDER=cxi       # HPE Slingshot (CXI) fabric
```

### Code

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

sycl::free(gpu_buf,  q);
sycl::free(recv_buf, q);
MPI_Finalize();
```

---

## Collective Communications: oneCCL

For all-reduce / broadcast across nodes (e.g. distributed training):

```cpp
#include <oneapi/ccl.hpp>

ccl::init();
auto kvs  = ccl::create_main_kvs();
auto comm = ccl::create_communicator(size, rank, kvs);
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
module load oneapi/release/2025.3.1
export CCL_WORKER_COUNT=4
export CCL_ATL_TRANSPORT=ofi
export FI_PROVIDER=cxi
```

---

## One-sided Access: SHMEM

For put/get semantics with irregular access patterns:

```bash
export I_MPI_SHM_HEAP=1
```

```c
#include <shmem.h>

shmem_init();
float* gpu_buf = (float*)shmem_malloc(N * sizeof(float));

// One-sided put directly into remote GPU memory
shmem_float_put(remote_buf, gpu_buf, N, target_pe);
shmem_quiet();

shmem_free(gpu_buf);
shmem_finalize();
```

---

## Summary

| Approach | API | Best for | Peak bandwidth |
|----------|-----|----------|----------------|
| GPU-aware Intel MPI + RDMA | `MPI_Send/Recv` on device pointers | Point-to-point, pipelines | ~100–150 GB/s aggregate |
| oneCCL | `ccl::allreduce`, `ccl::broadcast` | Distributed training collectives | Full HSN bandwidth |
| SHMEM | `shmem_put/get` on GPU buffers | One-sided, irregular access | ~100 GB/s |
| XeLink (intra-node only) | `sycl::memcpy` peer | Fastest within one node | ~87 GB/s per link |

The **practical fastest path** for inter-node is **GPU-aware Intel MPI with
`I_MPI_OFFLOAD_RDMA=1`**, which uses the Slingshot CXI fabric's RDMA engine
to move data between PVC HBM memories without CPU staging.
