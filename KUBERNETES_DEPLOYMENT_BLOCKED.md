# Kubernetes Deployment Blocked - System Requirements

## Summary
Unable to deploy Kubernetes cluster on this HPC system due to missing system configurations required for rootless containers.

## What Was Attempted

### 1. Multi-Node K3s on SLURM Nodes (ares-comp-[11-14])
- **Status**: Failed
- **Error**: "delegated cgroup v2 controllers are required for rootless"
- **Reason**: Compute nodes lack cgroup v2 delegation

### 2. KIND (Kubernetes in Docker)
- **Status**: Failed
- **Error**: "requires setting systemd property Delegate=yes"
- **Reason**: Podman (masquerading as docker) lacks proper delegation

### 3. Minikube
- **Status**: Failed
- **Error**: "cpu controller needs to be delegated"
- **Reason**: Same cgroup v2 delegation issue

### 4. Single-Node K3s on Head Node (ares.ares.local)
- **Status**: Failed
- **Error**: Same cgroup v2 delegation error
- **Reason**: System-wide configuration issue

## Root Cause

**Missing System Configuration**: cgroup v2 controller delegation

All modern container runtimes (Docker, Podman, containerd) running in rootless mode require the system to delegate cgroup v2 controllers to user sessions. This is a kernel/systemd configuration that must be set by the system administrator.

## Solutions

### Option 1: Request Admin Support (Recommended for HPC)
Contact your system administrator and request ONE of the following:

#### A. Enable cgroup v2 Delegation (Best for multi-user)
Add to `/etc/systemd/system/user@.service.d/delegate.conf`:
```ini
[Service]
Delegate=yes
DelegateSubgroup=yes
```

Then reload: `systemctl daemon-reload`

#### B. Grant Sudo Access for K3s (Simpler, single-user)
Add to sudoers:
```
hyoklee ALL=(ALL) NOPASSWD: /home/hyoklee/.local/bin/k3s
```

### Option 2: Use Cloud Kubernetes
- **AWS EKS**: Managed Kubernetes on AWS
- **Google GKE**: Managed Kubernetes on Google Cloud
- **Azure AKS**: Managed Kubernetes on Azure
- **Digital Ocean**: Simple managed Kubernetes

### Option 3: Use HPC-Native Tools Instead
Consider alternatives better suited for HPC environments:

- **MPI** (Message Passing Interface)
  - Standard for HPC distributed computing
  - Works natively with SLURM
  - `module load openmpi` or `module load intel-mpi`

- **Dask** (Python distributed computing)
  - Already have conda: `conda install dask distributed`
  - Works with SLURM via dask-jobqueue
  - Great for data analysis workloads

- **Spark** (Already Installed!)
  - Located at: `/home/hyoklee/miniconda3/pkgs/pyspark-4.0.0`
  - Can run in SLURM standalone mode
  - Good for big data processing

- **SLURM Native**
  - Job arrays for parallel tasks
  - `srun` for MPI-style execution
  - `sbatch` for batch jobs

### Option 4: Development Environment Only
Set up kubectl locally to manage remote clusters:

```bash
# Install kubectl (already have: /usr/bin/kubectl)

# Add kubeconfig for remote cluster
mkdir -p ~/.kube
# Copy kubeconfig from your cloud provider or remote cluster
cp /path/to/remote-kubeconfig ~/.kube/config

# Test connection
kubectl get nodes
```

## Current System Status

- **Allocated SLURM Nodes**: ares-comp-[11-14] (4 nodes, Job ID: 5564)
- **Runtime**: 7+ hours remaining
- **Tools Available**:
  - k3s v1.33.5
  - kubectl v1.33.2
  - kind v0.24.0
  - minikube v1.37.0
  - Docker (actually podman 5.6.2)

## Recommendations

Given this is an HPC environment:

1. **For production**: Request admin to enable cgroup v2 delegation system-wide
2. **For development**: Use cloud-based Kubernetes (EKS, GKE, AKS)
3. **For HPC workloads**: Use Dask or MPI instead of Kubernetes

## Contact

If you need Kubernetes for container orchestration specifically, you'll need to work with your HPC administrator to enable the required system configurations.
