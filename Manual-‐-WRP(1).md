# NAME

  **wrp** - assimilate contents

# SYNOPSIS

  **wrp** [**-q**] *command*  [*file* ...]

# DESCRIPTION

  The **wrp** warps contents in *file*.

The following options are available:

    -q   Suppress output

The following commands are available:

    put
    ls
    get


*file* is a YAML name (e.g., posix.omni.yml) for the *put* command.
  
*file* is not required for the *ls* command.

*file* is a mmap(2) name for the *get* command.

Warping data is necessary for accelerating scientific data workflows 
by optimizing resource utilization.

You can save your frequently used configuration settings and credentials 
in files that are maintained by the wrp CLI.

Environment variables override configuration file.


# EXAMPLES

  Put the content in `posix.yml` into buffer:

```
  $ wrp put posix.yml
  checking IOWarp runtime...no
  launching a new IOWarp runtime...done
  checking existing buffer 'cae'...no
  creating a new buffer 'cae' with 'ai, material science, utah' tags...done
  putting 30 bytes into 'cae' buffer...done
```

  List all available buffers in runtime.

```
  $ wrp ls
  connecting runtime
  cae:ai,material sicence,utah  
```

  Get OMNI file from buffer.

```
  $ wrp get cae
  writing output cae.omni.yaml...done
```

  Run in a quiet mode:

```
  $ wrp -q put posix.yml
```

# SEE ALSO

      omni (5)
    
wrp 0.0.1                        May 1 2025                          wrp(1)
