# OMNI

`dst: memcached://<host>:<port>/<key>`

# Ares

Here's how to deploy memcached on 2 compute nodes using `srun`:

```
  # Allocate 2 nodes and start memcached on each
  srun -N 2 --ntasks-per-node=1 memcached -m 1024 -p 11211 \
  -u $(whoami) -l 0.0.0.0 -v
```

  Or if you want more control with separate instances:

```
  # Option 1: Interactive allocation then run
  salloc -N 2
  srun --nodes=2 --ntasks-per-node=1 memcached -m 1024 -p 11211 \
  -u $(whoami) -l 0.0.0.0

  # Option 2: Run in background with specific hostnames
  srun -N 2 --ntasks-per-node=1 -w node1,node2 memcached -m 1024 -p 11211 \
  -u $(whoami) -l 0.0.0.0 &
```

  Parameters:
  - -m 1024: 1GB memory per instance
  - -p 11211: default memcached port
  - -u $(whoami): run as your user
  - -l 0.0.0.0: listen on all interfaces
  - -v: verbose output

  To connect to them:
```  
  # Get the node names
  squeue -u $(whoami)

  # Connect using hostname:11211 from your application
```

# Can they be accessed as a uniform 2G memory buffer?

No, not automatically.
Each memcached instance operates independently with its own 1GB namespace.
However, you can achieve uniform 2GB access using consistent hashing:

Use a memcached client library with consistent hashing to
distribute keys across both nodes:

##  Python example:
  
```  
  from pymemcache.client.hash import HashClient

  client = HashClient([
      ('node1', 11211),
      ('node2', 11211)
  ])
  # Automatically distributes keys across 2GB total
```

##  C/libmemcached:
  
```  
  memcached_st *memc = memcached_create(NULL);
  memcached_server_add(memc, "node1", 11211);
  memcached_server_add(memc, "node2", 11211);
  memcached_behavior_set(memc, MEMCACHED_BEHAVIOR_DISTRIBUTION,
                          MEMCACHED_DISTRIBUTION_CONSISTENT);
```
