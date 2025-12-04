Scientists running experiments on High-Performance Computing (HPC) systems
face several challenges  that can hinder their research. 
HPC systems, which include supercomputers or large computer clusters, 
are designed to tackle complex computational tasks,
such as simulations and large-scale data analysis. 
However, the intricacies of these systems introduce specific pain points.
We want to identify pain points related to scientific data collection,
transformation, and management.

# Material Science Workflow

  OMNI format and `wrp` CLI tool can connect
 any data source, any runtime, and any AI
 with unique design [philosophy](OMNI-Design).

## Extract, Transform, and Load

Collect on PC as ODB, simulate on HPC as H5, analyze on Cloud as Parquet.

* [odb_h5.yml](https://raw.githubusercontent.com/hyoklee/content-assimilation-engine/refs/heads/main/omni/test/odb_h5.yml)
* [h5_pq.yml](https://raw.githubusercontent.com/hyoklee/content-assimilation-engine/refs/heads/main/omni/test/h5_pq.yml)

```mermaid

    flowchart LR
    X[[Xray Machine]] -->|ABAQUS|A[ODB/PC]
    A -->|odb_h5.yml|B[HDF5/HPC]
    B -->|h5_pq.yml|C[Parquet/S3]

```

## Data Migration

Pull data from Globus and ship it to HPC directly or via scp.

* [globus.yml](https://raw.githubusercontent.com/hyoklee/content-assimilation-engine/refs/heads/main/omni/test/globus.yml)
* [scp.yml](https://raw.githubusercontent.com/hyoklee/content-assimilation-engine/refs/heads/main/omni/test/scp.yml)

```mermaid

    flowchart LR
    G[CSV/Globus] -->|globus.yml|A[CSV/PC or Mac]
    A -->|scp.yml|B[CSV/HPC]
    G -->|globus.yml|B
```

# Data Collection

* Use one platform: [In my use case I have several repositories of 100s of TBs
in different locations which I would like to combine into one data analysis
platform.](https://groups.google.com/a/globus.org/g/discuss/c/-hwHgVViuA8)
* Use an intelligent crawler agent to download data from publication.

## AI

* Use a search agent that finds the relevant publications
given a material science problem.
* Use [Anthropic’s new “Computer Use” feature](https://venturebeat.com/ai/anthropics-agentic-computer-use-is-giving-people-superpowers/) to bypass OAUTH
in Globus and UBox.
* Use [Data Science Agent in Colab](https://developers.googleblog.com/en/data-science-agent-in-colab-with-gemini/). HDF5 file is not supported yet.

# Data Transformation

* Covert [CSV to HDF5](https://ipyrad.readthedocs.io/en/master/API-analysis/cookbook-vcf2hdf5.html) to make analyses run a bit faster.
* Convert HDF5 to Parquet on S3 for Bigdata stack.
* Convert PDF to M4A using Notebook LM and then convert M4A to MP3.
  * Convert podcast MP3 to text script.
  
# Data Management

## Interoperability
* Use [Azure BLOB storage as Parquet destination via Arrow](https://lists.osgeo.org/pipermail/gdal-dev/2025-April/060425.html).
* Use [Arrow for HDF5](https://github.com/PyTables/PyTables/issues/1108).
* Use IOWarp as a replacement for Apache Spark.

# HDF5

Optimization is a function of storage x file size x processing environment.

| storage | file size | environment |
|---------|-----------|-------------|
| S3      | medium    | cloud       |
| Lustre  | large     | mpi         |
| Globus  | small     | local       |

# Reference

* https://chatgpt.com/use-cases/students
