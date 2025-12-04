# Sharing Memory Buffers

There are several ways to share memory buffers between Kubernetes pods:

  1. Shared Memory via emptyDir with medium: Memory

  volumes:
  - name: shared-memory
    emptyDir:
      medium: Memory
      sizeLimit: 1Gi
  Mount this volume in both pods.
  Note: This only works for pods on the same node.

  2. Persistent Volume with ReadWriteMany

  Use a PV with accessMode: ReadWriteMany
  (requires storage class that supports it, like NFS or CephFS):
  accessModes:
    - ReadWriteMany

  3. hostPath Volume (not recommended for production)

  Share a path on the host node between pods scheduled on the same node.

  4. Shared Memory IPC (same pod, multiple containers)

  If your containers can be in the same pod:
  spec:
    containers:
    - name: container1
      volumeMounts:
      - name: dshm
        mountPath: /dev/shm
    volumes:
    - name: dshm
      emptyDir:
        medium: Memory

  5. Network-based solutions

  - Redis with memory-mapped files
  - Memcached
  - Apache Arrow Flight/Plasma store
  - gRPC with zero-copy optimizations

  Which approach do you need? The best solution depends on:
  - Do pods need to be on the same node or different nodes?
  - What's the size of the buffer?
  - Do you need true shared memory or just fast data transfer?

# Ares

  Ares cannot run kagent.

  After exploring multiple approaches (kind+docker, kind+podman,
minikube+podman, k3s server, k3s in containers),
all require one of:

  1. Docker group membership
  2. Systemd cgroup delegation (sudo required)
  3. Podman 4.9.0+ (current is 4.2.1, upgrade requires complex build)