# dlopen() and dlsym()

`hermes_shm/util/real_api.h` uses `dlfcn.h`.

Windows doesn't support `dlfcn.h`.

```
Cannot open include file: 'dlfcn.h': No such file or directory
```

