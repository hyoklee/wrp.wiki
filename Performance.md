# h5dump

Output to `/dev/null`.

| Machine | File | Time       | 
|---------|------|----------- |
| Jelly   | JPSS | 2h 26m 42s |

# HTTPS Range-GET

|Method|Time (ms)|
|------|----|
|Full  | 40 |
|Range | 0.3|


# ydata

Only HDF5 uses more memory than others.

Total size in memory (KiB):

|CSV*|HDF5|
|----|----|
|  74| 104|

*CSV = Parquet = Arrow = Feather


File size:

|Type|Size| 
|----|----|
|CSV |     106922|
|HDF5|     113704|
|HDF5+zlib| 62734|
|Parquet|   31045|
|Arrow|     35206|
|Feather|   30346|

