# gdrive

`gdrive` is a convenient way of accessing and transferring data
from Google Drive.

## Meta

| Id | Name | Type | Size | Created |
|----|------|------|------|---------|
| 1Kim14JAcGOQbEmHEx08POcWtmVHNc5Kl | Colab Notebooks | folder | | 2019-08-02 10:25:18 |
|15vkFeYDHC0ULH5TB3FForJPx9Wb9phmg3QyaOwVRL2s | MICESat-2 | document | 21.3 MB | 2023-04-08 12:29:24 |
|0B40Q1wonBop8OE9sWHNBQUZjSjQxQzdGV1FuSlpwX212Rmpv | HEG_unknown_error.jpg  | regular | 92 KB | 2014-01-01 00:53:19 |

`document` type is Google Docs, Slides, etc.

## Read

List files first.

```$ gdrive files list
Id                                                  Name       ...
...
1h1VqJLbGdaFtJ0HX_jz3ktLtqUC3OVcE                   A46_xx.csv      
```

Use `Id` to download file.

`$ gdrive files download 1h1VqJLbGdaFtJ0HX_jz3ktLtqUC3OVcE`


## Write

`$ gdrive files upload ../data/IOWarp/A46_xx.csv`

## Delete

```$ gdrive files delete 1h1VqJLbGdaFtJ0HX_jz3ktLtqUC3OVcE
Deleted 'A46_xx.csv'
```

# Reference
1. https://block.github.io/goose/docs/tutorials/google-drive-mcp/