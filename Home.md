Welcome to the Content Assimilation Engine (CAE) wiki!

# Introduction

Data for scientists are spread all over the places:

  * Scientist's laptops and desktops
  * Workstations in labs
  * NAS (Network Attached Storage) in organization
  * Parallel File System in HPC centers
  * Cloud storage
  * Publications available on Internet

IOWarp's Content Assimilation Engine (CAE) brings them for scientists.

CAE maps data to ingest using Content. 
Data can be local or remote.
Data can be a file or an event (e.g., streaming data over network).

# Why CAE?

  Science is about observation for a long period time to discover something new.
Observation produces a lot of data and notes.
Nowadays, scientific applications or AIs consume those data to assist scientists.

  The hard part is to locate data and use them efficiently because
computing resources are almost always finite due to cost - space and time.

# Content

Content is a metadata about raw data plus optionally assimilated data from the raw data.
It has a set of key-value pairs.

| Key  | Example Value |
|------|---------------|
| name | foo |
| tags | ai, material_science, utah |
| id | uuid |
| hash | ffffabd9999 |
| src  | https://example.com/test.csv or /root/data/test.csv |
| run  | lambda.sh or lambda.bat |
| dst  | s3://bucket/name |

Depending on `src`, Content can have additional optional keys such as `size`, `offset`, and `length`.

# AI-Generated Content

Use model for `src`.

| Key  | Example Value |
|------|---------------|
| name | bar |
| tags | ai, llm|
| src  | gemini-2.5-flash |
| run  | prompt.txt |
| dst  | s3://bucket/out.md |
