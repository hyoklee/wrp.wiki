# AI

Ollama + gpt-oss:20b

```
>>> What is 3+3*9?
Thinking...
The user asks: "What is 3+3*9?" We need to compute. According to order of operations: multiplication first: 3*9 =
27, then 3 + 27 = 30. So answer: 30. Maybe mention precedence. Provide answer.
...done thinking.

3 + 3 × 9 = 30
(First compute the multiplication: 3 × 9 = 27, then add 3: 27 + 3 = 30.)[GIN] 2025/08/08 - 00:23:19 | 200 |          1m9s |       127.0.0.1 | POST     "/api/chat"
```

On master, these work:
```
$ollama serve
$ollama list
```

Configure goose to use ollama. Use `gpt-oss:20b` as model.

# Data

HOME is mounted as NFS.

JPSS and TF files are available at `/mnt/common/datasets-staging/`.

| File | Size (G) | Full Name |
|------|----------|-----------|
| TF   | 31       | TERRA_BF_L1B_O10204_20011118010522_F000_V001.h5 |
| JPSS | 19       | GMODO-SVM-20G.h5 |


There are about 10 TF files:

```
du -sh TERRA*.h5
31G     TERRA_BF_L1B_O10204_20011118010522_F000_V001.h5
17G     TERRA_BF_L1B_O10437_20011204010522_F000_V001.h5
43G     TERRA_BF_L1B_O10670_20011220010522_F000_V001.h5
48G     TERRA_BF_L1B_O10903_20020105010522_F000_V001.h5
27G     TERRA_BF_L1B_O11136_20020121010314_F000_V001.h5
16G     TERRA_BF_L1B_O1117_20000304011433_F000_V001.h5
43G     TERRA_BF_L1B_O11369_20020206010314_F000_V001.h5
37G     TERRA_BF_L1B_O11602_20020222010314_F000_V001.h5
23G     TERRA_BF_L1B_O11835_20020310010314_F000_V001.h5
3.9G    TERRA_BF_L1B_O12068_20020326010207_F000_V001.h5
```

# Docker

Use `podman`.

`localstack` works fine on master:

```
hyoklee@ares:~/cae/omni-old/test$ wrp put posix.yml
checking IOWarp runtime...yes
checking existing buffer 'cae'...yes

--- Lambda script output ---
STDOUT:
Successfully wrote data from shared memory 'cae' to cae.parquet
STDERR:

[notice] A new release of pip is available: 24.2 -> 25.2
[notice] To update, run: pip install --upgrade pip
-----------------------------------
Lambda script exited with status: 0
Creating bucket: iowarp
Bucket created successfully!
Successfully uploaded object to iowarp/cae.parquet
```

## Datahub

Use `deploy datahub using podman` for Claude prompt.

Claude can launch Datahub on master but some containers exit:

``` Error: journald logging only enabled with systemd on linux: no support for this OS yet```

```
  Failed:
  - Kafka Broker: ✗ (exited with error)
  - Schema Registry: ✗ (exited with error)
  - Elasticsearch-setup: ✗ (exited with error 123)
  - MySQL-setup: ✗ (exited with error 123)

  Not Started:
  - DataHub GMS (backend): Not running
  - DataHub Frontend (UI): Not running
  - DataHub Actions: Not running

  The main DataHub application services (GMS and Frontend) are not running because they depend on Kafka broker and
  schema-registry, which failed to start. This means the DataHub UI at http://localhost:9002 is not accessible.
```

Please read [Ares Datahub Deployment Guide](Ares_Datahub_deployment_guide.md)
for details.

# Dask

master:

`$ dask-scheduler --host 0.0.0.0 --port 8786`

compute node:

`$ dask-worker tcp://216.47.152.168:8786`
 
# Apche Spark

System java doesn't work with conda-installed pyspark.
Install openjdk and activate the new java enviornment:

`$ conda create --name java_env openjdk && conda activate java_env`

Launch pyspark with an extra security option.

```
(java_env) hyoklee@ares:~$ pyspark --driver-java-options '-Djava.security.manager=allow'
Python 3.13.0 | packaged by conda-forge | (main, Nov 27 2024, 19:18:50) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
WARNING: Using incubator modules: jdk.incubator.vector
Using Spark's default log4j profile: org/apache/spark/log4j2-defaults.properties
25/08/03 22:14:25 WARN Utils: Your hostname, ares.ares.local, resolves to a loopback address: 127.0.1.1; using 216.47.152.168 instead (on interface eno1)
25/08/03 22:14:25 WARN Utils: Set SPARK_LOCAL_IP if you need to bind to another address
Using Spark's default log4j profile: org/apache/spark/log4j2-defaults.properties
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
25/08/03 22:14:26 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /__ / .__/\_,_/_/ /_/\_\   version 4.0.0
      /_/

Using Python version 3.13.0 (main, Nov 27 2024 19:18:50)
Spark context Web UI available at http://ares-ext:4040
Spark context available as 'sc' (master = local[*], app id = local-1754277268298).
SparkSession available as 'spark'.
```

# X-Window

X-Window works for both master and compute node.

`ssh -Y` works after touching `.Xauthority`.

## Firefox

`conda install firefox` works.

Master node works fine but Compute node doesn't work.

```
(base) hyoklee@ares-comp-18:~$ firefox
XPCOMGlubeLoad error for file /mnt/common/hyoklee/miniconda3/bin/FirefoxApp/libmozgtk.so:
libgtk-3.so.0: cannot open shared object file: No such file or directory
Couldn't load XPCOM.
```

Use `conda install gtk3` and
`set LD_LIBRARY_PATH=/mnt/common/hyoklee/miniconda3/lib` on compute node.

## xterm
`spack install xterm` works.


Xming doesn't work on Windows 11. Use WSL instead.

# Master Node

Download speed is 4~9M/s (max 10M/s) from https://terrafusiondatasampler.s3.us-west-2.amazonaws.com/P108/.
It takes about 1 hour to download 30G file.

## AI

Memory (94.1G) is enough for gpt-oss-120b:

```
>>> What is 3+3*9?
Thinking...
User asks simple arithmetic: 3+3*9. According to order of operations, multiplication first: 3*9 = 27, then 3+27 =
30. So answer is 30.
...done thinking.

The expression is evaluated using the order of operations (multiplication before addition):

- First compute the multiplication: \(3 \times 9 = 27\).
- Then add the remaining 3: \(3 + 27 = 30\).

**Answer:** 30.[GIN] 2025/08/08 - 07:57:50 | 200 |         1m25s |       127.0.0.1 | POST     "/api/chat"
```

# Compute Node

## AI

Memory is not enough for gpt-oss-120b:

```
Error: 500 Internal Server Error: model requires more system memory (64.8 GiB) than is available (44.1 GiB)
```
### Claude CLI

It works after `spack install npm`.

### OpenVINO

```
● OpenVINO Distributed Benchmark Results Comparison

  Successfully ran OpenVINO benchmarks across 1, 2, and 3 compute nodes. Here are the comparative results:

  Performance Summary:

  1 Node (1 process):
  - 100 iterations in 0.16s
  - Throughput: 642.90 it/s
  - Per iteration: 1.56ms
  - Baseline performance: 100%

  2 Nodes (2 processes):
  - 100 iterations in 0.11s
  - Throughput: 1,099.02 it/s
  - Per iteration: 1.12ms
  - 1.71x speedup vs 1 node
  - Scaling efficiency: 84.2%

  3 Nodes (3 processes):
  - 150 iterations in 0.16s
  - Throughput: 1,393.10 it/s
  - Per iteration: 1.09ms
  - 2.17x speedup vs 1 node
  - Scaling efficiency: 78.4%

  Key Findings:

  1. Linear scaling observed: Performance increased nearly linearly with additional compute nodes
  2. Good efficiency: 84% efficiency with 2 nodes, 78% with 3 nodes
  3. CPU utilization: Each node had 40 CPUs available, demonstrating the cluster's computational capacity
  4. Matrix operations benefit: The dense neural network model with large matrix multiplications showed clear
  benefit from distributed processing

  The benchmark demonstrates OpenVINO's ability to scale inference workloads across multiple compute nodes
  effectively, with diminishing but still significant returns as nodes are added.
```

## Network

Mercury RPC with RDMA (verbs) works! ✓

  Available Network Adapters Between Compute Nodes:

  1. Standard Ethernet (1 Gbps)

  - eno1, eno2 - Intel X722
  - Protocol: tcp:// or ofi+tcp:// or ofi+sockets://

  2. Mellanox ConnectX-4 Lx (40 Gbps RDMA) ✓

  - enp47s0np0 - 40 Gbit/s
  - RDMA Capable via RoCE (RDMA over Converged Ethernet)
  - Protocol: ofi+verbs:// (uses InfiniBand verbs API)

  Test Results Summary:

  | Protocol            | Speed      | Nodes   | Result | Address                        |
  |---------------------|------------|---------|--------|--------------------------------|
  | TCP                 | 1 Gbps     | 2 nodes | ✓ PASS | tcp://172.20.101.5:12345       |
  | RDMA (verbs)        | 40 Gbps    | 2 nodes | ✓ PASS | ofi+verbs://172.25.101.5:12345 |
  | Sockets (localhost) | shared mem | 1 node  | ✓ PASS | ofi+sockets://127.0.0.1:12345  |

  Performance Characteristics:

  - ofi+verbs: RDMA - lowest latency, highest bandwidth, direct memory access bypass kernel
  - tcp: Standard network - higher latency, goes through kernel network stack
  - ofi+sockets (localhost): Shared memory optimized for same-node communication

  The RDMA verbs provider provides direct memory access between nodes using your Mellanox hardware, which is ideal
  for high-performance distributed memory operations.
  
## SSH

A node is down if you can't ssh to it:
```
username@ares-comp-08: Permission denied (publickey).
```

Use `sinfo -N -l` for status.

Use SSH forwarding to browse web services on compute node.
```
Host ares
  HostName ares.cs.iit.edu
  User llogan
Host ares-comp-27
  HostName ares-comp-27
  User llogan
  ProxyJump ares
  LocalForward 8082 localhost:8082
```

## SSD Disk
It has `/mnt/ssd/`, which master node doesn't have.

## Internet Access
`ssh orgjam.hdfgroup.org` doesn't work.
`curl` works.


## Performance

### UNIX cat

Command is `time cat <filename> > /dev/null`.

Output is `/dev/null`.

| File |Time (s) |
|------|---------|
| TF   |       32|
| JPSS |       17| 


### POSIX Adapter

| File |Time (s) |
|------|---------|
| TF   |       45|
| JPSS |       25| 


It varies on system. E.g., it took 33s for comp-23 via `jarvis ppl run`.

## 10 Files

`ares-comp-18` reports 9m 28s for 47.5G when 10 TF files are read in parallel via wildcard test:
```
Rank 0   [TERRA_BF_L1B_O10903_20020105010522_F000_V001.h5] [==================================================] 100.0% (47.5GB/47.5GB) 85.6MB/s Time: 9m 28s
```

## IOR

```
● Bash(salloc -N 1 -p compute --time=10:00 sh -c 'mpirun -np 1 ior -a POSIX -t 1m -b 16m -s 10')
  ⎿  IOR-3.3.0: MPI Coordinated Test of Parallel I/O
     Began               : Mon Sep 15 19:38:27 2025
     Command line        : ior -a POSIX -t 1m -b 16m -s 10
     … +53 lines (ctrl+o to expand)
     
● Complete Performance Comparison:

  1 Node:
  - Write: 1,479.83 MiB/sec (1,551.72 MB/sec)
  - Read: 5,713.70 MiB/sec (5,991.25 MB/sec)
  - Aggregate: 160 MiB

  2 Nodes:
  - Write: 1,308.12 MiB/sec (1,371.66 MB/sec)
  - Read: 9,148.10 MiB/sec (9,592.48 MB/sec)
  - Aggregate: 320 MiB

  3 Nodes:
  - Write: 410.58 MiB/sec (430.52 MB/sec)
  - Read: 10,779.24 MiB/sec (11,302.85 MB/sec)
  - Aggregate: 480 MiB

  Key Findings:
  - Write performance decreases with more nodes (1 > 2 > 3 nodes)
  - Read performance increases with more nodes (3 > 2 > 1 node)
  - Single node has highest write throughput but lowest read throughput
  - MPI coordination overhead appears to impact write performance significantly
 ```

## h5bench

```
● Bash(./h5bench sync-write-1d-contig-contig.json) timeout: 3m
  ⎿  (No content)

● Bash(ls -lt | grep "h5bench.log" | head -1)
  ⎿  -rw-rw-r--  1 hyoklee hyoklee  79044 Sep 15 20:27 sync-write-1d-contig-contig-h5bench.log

● Bash(tail -10 sync-write-1d-contig-contig-h5bench.log)
  ⎿  2025-09-15 20:25:46,820 h5bench - WARNING - Base directory already exists: storage
     2025-09-15 20:25:46,831 h5bench - INFO - Lustre support not detected
     2025-09-15 20:25:46,832 h5bench - INFO - h5bench [write] - Starting
     … +9 lines (ctrl+o to expand)

● Read(~/h5bench.hpc-io/build/storage/6282bd59/output.csv)
  ⎿  Read 14 lines (ctrl+o to expand)
  
● Performance Comparison: Scaling Results

  17 Nodes (34 MPI ranks) - Maximum Available:
  - Runtime: 120.24 seconds
  - Observed rate: 5.671 MB/s
  - Raw rate: 5.688 MB/s

  3 Nodes (6 MPI ranks):
  - Runtime: 24.38 seconds
  - Observed rate: 37.285 MB/s

  2 Nodes (4 MPI ranks):
  - Runtime: 17.23 seconds
  - Observed rate: 62.880 MB/s

  Key Findings:

  Performance decreases dramatically with more nodes:
  - 2 nodes: 62.88 MB/s (best performance)
  - 3 nodes: 37.29 MB/s (1.69x slower)
  - 17 nodes: 5.67 MB/s (11.1x slower than 2 nodes)

  This demonstrates poor scaling characteristics for this workload:
  - Fixed 640 MB data size spread across more processes reduces per-process work
  - Communication overhead increases significantly with more nodes
  - Network contention and synchronization costs dominate performance
  - Optimal configuration: 2 nodes for this specific workload size

  The test shows that more compute nodes ≠ better performance for small, fixed-size workloads in HDF5 I/O
  benchmarks.
```

### Subfiling

```
● Bash(./h5bench sync-write-1d-contig-contig.json) timeout: 3m
  ⎿  (No content)

● Bash(ls -lt | grep "h5bench.log" | head -1)
  ⎿  -rw-rw-r--  1 hyoklee hyoklee  80918 Sep 15 21:19 sync-write-1d-contig-contig-h5bench.log

● Bash(tail -10 sync-write-1d-contig-contig-h5bench.log)
  ⎿  2025-09-15 21:19:04,523 h5bench - WARNING - Base directory already exists: storage
     2025-09-15 21:19:04,534 h5bench - INFO - Lustre support not detected
     2025-09-15 21:19:04,534 h5bench - INFO - h5bench [write] - Starting
     … +9 lines (ctrl+o to expand)

● Read(~/h5bench.hpc-io/build/storage/98aeda9b/output.csv)
  ⎿  Read 1 line (ctrl+o to expand)

● Bash(ls -la storage/98aeda9b/)
  ⎿  total 16
     drwxrwxr-x  2 hyoklee hyoklee   91 Sep 15 21:19 .
     drwxrwxr-x 45 hyoklee hyoklee 4096 Sep 15 21:19 ..
     … +4 lines (ctrl+o to expand)

● Read(~/h5bench.hpc-io/build/storage/98aeda9b/stdout)
  ⎿  Read 137 lines (ctrl+o to expand)

● Update(~/h5bench.hpc-io/build/sync-write-1d-contig-contig.json)
  ⎿  Updated ../../../../../home/hyoklee/h5bench.hpc-io/build/sync-write-1d-contig-contig.json with 1 addition and
      removal
       19                    "FILE_PATTERN": "CONTIG",
       20                    "TIMESTEPS": "5",
       21                    "DELAYED_CLOSE_TIMESTEPS": "2",
       22 -                  "COLLECTIVE_DATA": "YES",
       22 +                  "COLLECTIVE_DATA": "NO",
       23                    "COLLECTIVE_METADATA": "YES",
       24                    "EMULATED_COMPUTE_TIME_PER_TIMESTEP": "1 s",
       25                    "NUM_DIMS": "1",

● Bash(./h5bench sync-write-1d-contig-contig.json) timeout: 3m
  ⎿  (No content)

● Bash(ls -lt | grep "h5bench.log" | head -1)
  ⎿  -rw-rw-r--  1 hyoklee hyoklee  81823 Sep 15 21:19 sync-write-1d-contig-contig-h5bench.log

● Bash(tail -10 sync-write-1d-contig-contig-h5bench.log)
  ⎿  2025-09-15 21:19:29,924 h5bench - WARNING - Base directory already exists: storage
     2025-09-15 21:19:29,929 h5bench - INFO - Lustre support not detected
     2025-09-15 21:19:29,930 h5bench - INFO - h5bench [write] - Starting
     … +9 lines (ctrl+o to expand)

● Read(~/h5bench.hpc-io/build/storage/e45d7eaa/output.csv)
  ⎿  Read 14 lines (ctrl+o to expand)

● Excellent Results! Subfiling Performance on 17 Nodes:

  17 Nodes with Subfiling (COLLECTIVE_DATA=NO):
  - Runtime: 15.29 seconds
  - Observed rate: 78.024 MB/s
  - Raw rate: 269.405 MB/s
  - Subfiling: YES

  Performance Comparison Summary:

  Best to Worst Performance:
  1. 17 nodes + Subfiling: 78.02 MB/s ⭐ (NEW BEST)
  2. 2 nodes: 62.88 MB/s
  3. 3 nodes: 37.29 MB/s
  4. 17 nodes (no subfiling): 5.43 MB/s

  Key Findings:

  Subfiling dramatically improves scaling:
  - 14.4x performance improvement over regular 17-node test
  - 1.24x better than the previous best (2 nodes)
  - Raw rate of 269 MB/s shows excellent I/O capability

  Critical configuration requirement:
  - Subfiling incompatible with collective data buffering
  - Required COLLECTIVE_DATA=NO for successful operation
  - Collective metadata still works with subfiling

  Subfiling enables effective utilization of many nodes for parallel I/O workloads, overcoming the scaling
  bottlenecks seen in traditional configurations.
```

# Jarvis Pipeline

Run pipeline on compute node, not master node.

1. spack load iowarp
2. Bootstrap scspkg:
```
 SCSPKG_MODULE_DIR=$(scspkg module dir)
 echo "module use ${SCSPKG_MODULE_DIR}" >> ~/.bashrc
 module use ${SCSPKG_MODULE_DIR}
```
