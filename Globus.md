# User Problem

* A personal Globus client takes 8 hours to download data from Purdue to Utah. 
* Globus is all or nothing for data transfer (GridFTP).
* A scientist needs only 10% of 80TB of Abaqus ODB data and raw data from
  Purdue. 
* Proprietary Python script is necessary to convert Abaqus ODB to NumPy
  (or HDF5).
* Once HDF5 is generated from ODB, Purdue can run an OPeNDAP server or HSDS to
  allow subsetting dataset from HDF5.
* Utah CHPC doesn't provide 80TB `/scratch` for individual researcher.

# Multiple Endpoints

```mermaid
flowchart TD
A[Globus ThickClientApp Python] -->|requests data transfer to| B[PC Globus Personal Endpoint]
A -->|requests data transfer to| C[Mac Globus Personal Endpoint]
B -->|writes data to| E[Microsoft One Drive]
C -->|writes data to| E[Microsoft One Drive]
```

# ECS

ECS = Elastic Common Schema

| Globus       | ECS         |
|--------------|-------------|
| permissions  | file.mode   |
| user         | file.owner  |
| group        | file.group  |
| size         | file.size   |
| last modified| file.mtime  |
| file type    | file.type   |
| filename     | file.name   |

# CLI

Use `globus login --no-local-server` if `globus login` can't open a web browser.

`ls` command can cause a timeout error.

```bash

$ globus ls -lrv 82f1b5c6-6e9b-11e5-ba47-22000b92c6ec
Globus CLI Error: A Transfer API Error Occurred.
HTTP status:      502
request_id:       zaDmoSbrv
code:             ExternalError.DirListingFailed.Timeout
message:
                  Command Failed: Error (list)
                  Endpoint: globuspublish#mdf-publications (82f1b5c6-6e9b-11e5-\
ba47-22000b92c6ec)
                  Server: 141.142.218.119:443
                  Command: MLSC ~/collections/gdb9_14/dsgdb9nsd.xyz/
                  Message: The operation timed out
                  ---
                  Details: Timeout waiting for response

```

Use `transfer` command to read or write data.

```bash

$ globus transfer 82f1b5c6-6e9b-11e5-ba47-22000b92c6ec:afrl-challenge-data/musinski_afrl_am_package_v2.1/Calibration\ Data/Strain\ Data/A46_xx.csv 785fc086-9e01-11ef-866f-73df88a31e55:/~/data/IOWarp/A46_xx.csv
```
Do not put quotes("") for paths. 
You will get file not found error.

```bash
$ ~/globusconnectpersonal-3.2.6/globusconnectpersonal -start
```

## GUI

```bash
$ ~/globusconnectpersonal-3.2.6/globusconnectpersonal -gui
```

# SDK

Destination needs proper permission.

```python

task_data.add_item(
    "/apache_test/index.html",   # source
    # "/test.html",  # Permission Error!
    "/~/data/IOWarp/test.html",  # destination is OK
)
```

# FUSE

GlobusFS doesn't work. 
It's based on Python 2.
You can fix a few places to make it work for Python 3.
However, PIP-installed dependency package has the following issue:
```
Traceback (most recent call last):
  File "/Users/hyoklee/src/GlobusFS/globusfs.py", line 15, in <module>
    import api
  File "/Users/hyoklee/src/GlobusFS/api.py", line 5, in <module>
    from globusonline.transfer import api_client
  File "/Users/hyoklee/miniconda3/lib/python3.9/site-packages/globusonline/transfer/api_client/__init__.py", line 45, in <module>
    from urlparse import urlparse
ModuleNotFoundError: No module named 'urlparse'
```
`urlparse` is part of the standard Python 2 library.

# Reference

* https://www.globusid.org/
* https://www.chpc.utah.edu/documentation/software/globus.php
