# Meta

`git lfs ls-files -s` output:

| hash | * | path | size |
|------|---|------|-------|
| 50abab1414 | * |data/IN625InitialConditions.dream3d |(135 MB)|


# LFS

Git LFS (Large File Storage) is necessary to transfer a large (> 25M) data file.

Here are 3 steps for downloading 331M HDF5 file from LFS-enabled repo:

1. `git clone https://github.com/iowarp/content-assimilation-engine`
2. `git lfs ls-files -s`
3. `git lfs pull https://github.com/iowarp/content-assimilation-engine/data/IN625InitialConditions.dream3d`

There is no C++ API for Git LFS transfer.

Use `git lfs track "*.dream3d"`.

There is 1G storage limit per personal GitHub account, not per repository.

# Raw

GitHub can transfer large file in raw mode:

`$ curl -O -L  https://github.com/iowarp/content-assimilation-engine/raw/refs/heads/main/data/IN625InitialConditions.dream3d`
