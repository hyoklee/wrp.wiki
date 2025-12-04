# Know Your System

  Data comes in various sizes and shapes like food and water.
  Your memory is a very limited resource.
  Thus, you need to know limits of your system.

```mermaid
flowchart TB
    c[CPUs]<--BUS-->g[GPUs]
    d[Disks]<--BUS-->c
    m[DDRs]<--BUS-->c
    m3[GDDRs]<--BUS-->g
    m2[HBMs]<--BUS-->g
    c<--BUS-->n[Network]
    n<-->o((SHMs))
    style o fill:yellow
    g<--BUS-->n
    subgraph SHM
     d
     m2
     subgraph DRAMs
       m
       m3
     end
    end
```

  Please ask yourself:

  * How much memory do you have? E.g., With 48-bit virtual addresses,
  the machine can address up to 256 terabytes of memory.
  * What are the clock speeds and throughputs of your devices?

  If you want to run CAE in a cluster on HPC or Cloud, ask:

  * What are the speeds of networks among nodes?
  * Can your resources in container instances be shared?
  * Can your resources in cluster nodes be shared?


# Know Your Data

  Once you know your system, you can now estimate
  how much data you can accommodate 
and how long it will take to process your data.
For example, if your AI model of interest for your scientific application 
needs 100G memory but you have only total 10G memory on your system, 
it's not worth downloading and trying the AI model.

However, if you can [shard](https://lordzuko.github.io/posts/lm_sharding/)
 large language model data, you can use the data on your system.

  Please ask yourself:
 
  * Can you shard your data?
  * Can you process each piece of sharded data independently?
  * If not, can you determine dependencies among the pieces in advance?

# IOWarp Components

  There are 3 key components to remember as a CAE developer.

| *Component* | *GitHub repository name*  |
|-------------|---------------------------|
| Jarvis      | platform-plugins-interface|
| Chmaera     | iowarp-runtime            |
| Hermes      | content-transfer-engine   |
  
```mermaid
graph TD
subgraph Jarvis
  P["platform-plugins-interface"]
  subgraph Hermes
    H["content-transfer-engine"]  
    subgraph Chimaera
       I["iowarp-runtime"]
    end
  end
end
```

# Jarvis

## Repo

```mermaid

graph TD
  R[Repo]--has-->P[Package]
  R--has-->L[Pipeline]
  L--appends-->P
  L--has-->E[Environment]
  P--needs-->M[Module]
  M--loads-->S[scspkg package]
```

## Pipeline

```mermaid

graph LR
  subgraph Pipeline
    subgraph Environment
        B["~/.jarvis/config/env/*.yaml"]
    end
    subgraph Package
        A[Task]
    end
  end
```

## Environment

```mermaid
graph TD
  E[Enviornment]--has-->C[CMAKE_PREFIX_PATH]
  E--has-->L[LD_LIBRAY_PATH]
  E--has-->P[PATH]
  E--has-->Y[PYTHONPATH]
  E--has-->N[env_name]
```

## Local

```mermaid

flowchart TD
K[bootstrap from local]-->H
H[rg build]
H-->I["spack load [pkg]"]
I-->R{"Does [pkg]_ppl exist?"}
R--N-->O["ppl create [pkg]_ppl"]
O-->J["env build [pkg]_env"]
J-->L["ppl env copy [pkg]_env"]
L-->M["ppl append [dependent_pkg]"]
M-->M
M-->N["ppl append [pkg]"]
N-->P["ppl run"]
R--Y-->Q["ppl load yaml /path/to/[pkg]_ppl.yaml"]
R--Y-->S["ppl run yaml /path/to/[pkg]_ppl.yaml"]
R--Y-->T{Is ppl indexed?}
T--Y-->U["ppl index copy path.to.[pkg]_ppl.yaml"]
U-->Q
U-->S
Q-->P["ppl run"]

```


## Cluster

```mermaid

flowchart TD
A["init [c] [p] [s]"]--configures-->B[conf]
A--configures-->C[private]
A--configures-->D[shared]
E["hostfile set [h]"]--reads-->F("/path/to/hostfile")
E--needs-->G[ppl update]
G-->H[rg build]
H-->I["spack load [pkg]"]
I-->R{"Does [pkg]_ppl exist?"}
R--N-->O["ppl create [pkg]_ppl"]
O-->J["env build [pkg]_env"]
A-->E
K[bootstrap from local]-->E
K--?-->H
A--?-->K
J-->L["ppl env copy [pkg]_env"]
L-->M["ppl append [dependent_pkg]"]
M-->M
M-->N["ppl append [pkg]"]
N-->P["ppl run"]
R--Y-->Q["ppl load yaml /path/to/[pkg]_ppl.yaml"]
R--Y-->S["ppl run yaml /path/to/[pkg]_ppl.yaml"]
Q-->P

```



# Runtime

## chimaera_start_runtime error

Q: What should I do if `jarvis` can't find `chimaera_start_runtime`?

```
/bin/sh: 1: chimaera_start_runtime: not found
```

It's definitely in my `PATH` environment via Spack install.

A: 

Run `jarvis ppl env build`.
If `jarvis ppl run` still fails, run `spack load iorwarp-runtime`.

First, make sure that chimaera runtime actually exists:
```
spack find --paths iowarp-runtime
ls $runtime/bin
```

[Build](https://grc.iit.edu/docs/jarvis/jarvis-cd/pipelines/#build-environment)
 environment. 

Edit pipeline's `env.yml` file directly and
add the path to `chimaera_start_runtime`.

```
 ~/p/hermes_unit_hermes_mpiio_basic_large/
```

[Update](https://grc.iit.edu/docs/jarvis/jarvis-cd/pipelines#updating-a-pipline)
 pipeline.

## assertion failure

Q: Assertion `p_global->p_xstream_head == ((void *)0)' failed. Why?

A: This error is [benign](https://github.com/iowarp/ppi-chi-nettest/issues/2#issuecomment-2872703234) and comes from thallium during the finalization.

# Spack

## IOWarp Update 

```
$ spack uninstall --dependents iowarp-base
$ spack install iowarp
```

## External Packages

`spack external find` has a certain priority in search path.
If there are 2 CMake installations of same versions,
one under `/usr/local` will be picked instead of another
installed by `get-cmake` GitHub Action.

If there's a version mismatch between system `cmake` and custom one, 
Spack will pick up `get-cmake` one.

Some Spack packages may not work with the system-installed packages.
To be safe, it's better to use Spack installed packages.
Thus, minimize the use of `apt install` and `spack external find` for IOWarp.

On the other hand, Spack may fail to install a certain package.
For example, git package may fail on CentOS 7.
In such case, use `spack external find git`.
Use specific system package to continue iowarp package installation.

## lmod

Spack has `lmod` package for `module` command.
`source`-ing is important after installation.
```
spack config add "modules:default:enable:[lmod]"
spack install lmod
source $(spack location -i lmod)/lmod/lmod/init/bash
```

GitHub Action will fail if you call `which module`.
It returns 1, not 0.

# YAML

Use `snake_case`.

# Building Adapters

```
$ sudo apt install liblz4-dev
$ spack load iowarp
$ spack load iowarp-cte # For old versions
$ cmake -DCMAKE_INSTALL_PREFIX:STRING="/tmp" -DHermes_CLIENT_DEPS="hermes::hermes_core_client" ..
```

# System Calls

```mermaid
graph TD
    A[Your CAE App] --decides--> B{Can system calls be intercepted?};
    B -- Yes --> C[Use LD_PRELOAD];
    B -- No --> D["Call buffer Put()/Get() directly"];
```

# POSIX Adapter

```mermaid
graph TD
    B[posix adapter] -- needs --> A[filesystem adapter];
```
