There are only two hard things in Computer Science:
 cache invalidation and **naming** things. - *Phil Karlton*
 
# Text

## Index
It has a list of buffers.
Each buffer line has buffer `name` and `tags` seperated by `|`.

```
cae|ai,material sicence,utah
```

## YAML

Each buffer can be in a YAML file format.

### AI

Use `prompt` instead of `run`.

```
name: claude
tags:
  - prompt
  - generated
  - data
  - excel
  - columns
  - sum
src: Downloads/sample.xlsx
prompt: calculate sum for each column and save it in MarkDown key value format.
dst: summary.md
```


### Hugging Face
```
name: openai
tags:
  - ai 
  - gpt
  - oss
  - 120b
src: hf://openai/gpt-oss-120b
```

### POSIX
```
name: cae

tags:
  - ai
  - material sicence
  - utah

src: "../../data/A46_xx.csv"

# SHA256
hash: a4580e7e8b49255a3e10599c5222a021bdc9efec6b36c2e6c99f9f05b6dc63f3

# bytes
size: 106922

# lseek()
offset: 39

# pread, read()
nbyte: 30

# lambda script
# run: "../test/lambda.bat"
run: "../test/lambda.sh"

dst: "s3://iowarp/cae.parquet"

```

The maximum value for `nbyte` is `2147483647`(=2G).

### HDF5

```
name: point
tags:
  - "my first data point"
  - "my first 3D dataset"
  - "my HDF5 file"

src: "hdf5:://../../data/my.h5/dset1"
start: [0,0,0]
count: [1,1,1]
stride: [1,1,1]

run: h5topq.sh

dst: s3://mybucket/point.parquet
```
#### Limits

* max. dims: 32
* max. dim size: 2^64 - 1
* max. chunk size: 4G

### Globus (TBD)

Use Globus UUID for id.

```
name: strain
tags:
  - AFRL
  - challenge
  - calibration
  - csv
  
src: globus://82f1b5c6-6e9b-11e5-ba47-22000b92c6ec/afrl-challenge-data/musinski_afrl_am_package_v2.1/Calibration Data/Strain Data/A46_xx.csv
dst: gloubs://785fc086-9e01-11ef-866f-73df88a31e55/data/iowarp/a46_xx.csv
```

Check `Options->Info` for `Relay Server`, `Endpoint Name`, and `Endpoint ID`
from Globus Personal Connect.

### MCP (TBD)
```
host:
  - name: openai
    api_url: https://api.openai.com/v1/chat/completions
    api_key: sk-xxxx
    model: gpt-3.5-turbo
  - name: local-llm
    api_url: http://localhost:8000/generate
    api_key: ""
    model: llama-cpp

prompts:
  - name: analyze code
    description: Analyze code for potential improvements
    arguments:
      - name: language
        description: Programming language
        required: true
  - name: explain code
    description: Explain code functionality
    arguments:
      - name: file
        description: File path to explain
        required: true

sampling:
  model_preferences:
    hints:
      - name: gpt-3.5-turbo
    costPriority: 0.5
    speedPriority: 0.7
    intelligencePriority: 0.8
  system_prompt: You are a helpful coding assistant.
  include_context: thisServer
  temperature: 0.7
  max_tokens: 2048
  stop_sequences: []

roots:
  - uri: file:///home/user/projects/frontend
    name: Frontend Repository
  - uri: https://api.example.com/v1
    name: API Endpoint

transports:
  type: json-rpc
  version: "2.0"
  formats:
    - request:
        id: string
        method: string
        params: object
    - response:
        id: string
        result: object
        error:
          code: number
          message: string
          data: object
    - notification:
        method: string
        params: object

server:
  name: example mcp server
  resources:
    - name: echo
      uri: echo://{msg}
      return_type: std::string
      description: Echo message
      params:
        - name: msg
          type: std::string
  tools:
    - name: add
      return_type: int
      params:
        - name: a
          type: int
        - name: b
          type: int
client:
  name: example mcp client
  calls:
    - resource: echo
      params:
        msg: "Hello"
    - tool: add
      params:
        a: 2
        b: 3

```


# Binary (TBD)

```mermaid

packet-beta
    title OMNI File Format
        0-31: "OMNI File Signature"
```


# Reference

* https://github.com/ggml-org/ggml/blob/master/docs/gguf.md
* https://block.github.io/goose/docs/guides/config-file/#example-configuration
* https://iceberg.apache.org/puffin-spec/
* https://yaml.org/spec/1.2.2/