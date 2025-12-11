# doc现有结构
## 传输组件
ascend_direct_transport.md ascend_transport.md heterogeneous_ascend.md
## Design document
Mooncake EP

## AI结果检查
1. build
1.1 PyPI Package Installation Section (lines 5-20 in doc/en)  docs内容更简洁清晰，不需要修改

https://github.com/kvcache-ai/Mooncake/commit/fab657022e35de0c80e0fc454bc95665b0108c4d 遗漏修改:docs/source/getting_started/build.md
1.2 Moore Mthreads GPUDirect Support (lines 109-115 in doc/en) ，需要修改
Section 3 about installing Moore Mthreads GPUDirect support module
Instructions for installing MUSA
Instructions for installing mthreads-peermem
Configuration of LIBRARY_PATH and LD_LIBRARY_PATH for MUSA libraries
1.3 Advanced Compile Option (line 166 in doc/en)，需要修改
Missing option: -DUSE_MUSA=[ON|OFF]: Enable Moore Threads GPUDirect RDMA
1.4 cmake 版本，需要修改
https://github.com/kvcache-ai/Mooncake/commit/20829bc4f45efb913d2d2cb6040244d397563cb0 遗漏修改docs

2. transfer-engin
2.1 etcd Service Default Status Note (line 100 in doc/en)，需要修改
Note: "By default, the use of etcd service is off. To use etcd service in transfer engine, in mooncake-common/common.cmake, change the switch of USE_ETCD from OFF to ON."
https://github.com/kvcache-ai/Mooncake/commit/20829bc4f45efb913d2d2cb6040244d397563cb0  遗漏修改docs

2.2 environment variables missing，需要修改
MC_LOG_DIR Specify the directory path for log redirection files. If invalid, log to stderr instead.
MC_REDIS_PASSWORD The password for Redis storage plugin, only takes effect when Redis is specified as the metadata server. If not set, no authentication will be attempted to log in to the Redis.
MC_REDIS_DB_INDEX The database index for Redis storage plugin, must be an integer between 0 and 255. Only takes effect when Redis is specified as the metadata server. If not set or invalid, the default value is 0.
MC_FRAGMENT_RATIO  In RdmaTransport::submitTransferTask, if the last data piece after division is ≤ 1/MC_FRAGMENT_RATIO of the block size, it merges with the previous block to reduce overhead. The default value is 4
MC_ENABLE_DEST_DEVICE_AFFINITY Enable device affinity for RDMA performance optimization. When enabled, Transfer Engine will prioritize communication with remote NICs that have the same name as local NICs to reduce QP count and improve network performance in rail-optimized topologies. The default value is false
MC_FORCE_MNNVL Force to use Multi-Node NVLink as the active transport regardless whether RDMA devices are installed.
MC_FORCE_TCP Force to use TCP as the active transport regardless whether RDMA devices are installed.
MC_MIN_PRC_PORT Specifies the minimum port number for RPC service. The default value is 15000.
MC_MAX_PRC_PORT Specifies the maximum port number for RPC service. The default value is 17000.

3.mooncake-store.md
3.1. 11月后新增内容均只在docs
3.2. Builtin Metadata Server,在 docs补充

4. troubleshotting.md
4.1 Recommended Troubleshooting Directions 补充
If the error Failed to create QP: Cannot allocate memory is displayed, it typically caused by too many QP have been created, reaching the driver limit. You can use rdma resource to trace how many QP is created. One possible way to resolve this issue:
Update Mooncake to version v0.3.5 or later
Set the environment variable MC_ENABLE_DEST_DEVICE_AFFINITY=1 before starting the application
4.2 SGLang Common Questions 补充



## 重复内容
1. doc/en/architecture.md vs docs/source/design/architecture.md 
1. doc/en/build.md vs docs/source/getting_started/build.md
1. doc/en/error-code.md vs docs/source/troubleshooting/error-code.md
1. doc/en/lmcache-integration.md vs docs/source/getting_started/examples/lmcache-integration.md
1. doc/en/lmcacheV1-deployment.md vs docs/source/getting_started/examples/vllm-integration/vllmv1-lmcache-integration.md
1. doc/en/lmdeploy-integration-v0.9.mdv vs docs/source/getting_started/examples/lmdeploy-integration-v0.9.md
1. doc/en/mooncake-store.md vs docs/source/design/mooncake-store.md
1. doc/en/p2p-store.md vs docs/source/design/p2p-store.md
1. doc/en/sglang-benchmark-results-v1.md vs docs/source/performance/sglang-benchmark-results-v1.md
1. doc/en/sglang-hicache-benchmark-results-v1.md vs docs/source/performance/sglang-hicache-benchmark-results-v1.md
1. doc/en/sglang-integration-v1.md vs docs/source/getting_started/examples/sglang-integration/hicache-integration-v1.md
1. doc/en/transfer-engine-python.md vs docs/source/python-api-reference/transfer-engine.md
1. doc/en/transfer-engine.md vs docs/source/design/transfer-engine.md
1. doc/en/troubleshooting.md vs docs/source/troubleshooting/troubleshooting.md
1. doc/en/vllm-benchmark-results-v1.md vs docs/source/performance/vllm-benchmark-results-v1.md
1. doc/en/vllm-benchmark-results-v0.2.md vs docs/source/performance/vllm-benchmark-results-v0.2.md
1. doc/en/vllm-integration-v0.2.md vs docs/source/getting_started/examples/vllm-integration/vllm-integration-v0.2.md
1. doc/en/vllm-integration-v1.md vs docs/source/getting_started/examples/vllm-integration/vllm-integration-v1.md
1. doc/en/transfer-engine-bench-tuning.md vs docs/source/design/transfer-engine.md Transfer Engine Bench

## 建议解决方案
1. 将ascend_direct_transport.md ascend_transport.md heterogeneous_ascend.md transfer-engine-bench-tuning.md 放在Design document/Transfer Engine路径下，
2. 将Mooncake EP放在Design document路径下，



# docs现有结构
```mermaid
graph LR
    %% 根节点（最左侧）
    A["Mooncake 文档中心"]:::root

    %% 一级分组（根节点右侧，横向排列）
    A --> B["Getting Started<br/><small>maxdepth: 2</small>"]:::group
    A --> C["Performance<br/><small>maxdepth: 1</small>"]:::group
    A --> D["Python API Reference<br/><small>maxdepth: 1</small>"]:::group
    A --> E["Design Documents<br/><small>maxdepth: 1</small>"]:::group
    A --> F["Troubleshooting<br/><small>maxdepth: 1</small>"]:::group
    A --> G["Deployment<br/><small>maxdepth: 1</small>"]:::group

    %% Getting Started 二级目录（向右展开，支持嵌套）
    B --> B1["Build"]:::item
    B --> B2["Quick Start"]:::item
    B --> B3["Plugin Usage"]:::item
    B3 --> B31["3FS-USRBIO Plugin"]:::item
    B --> B4["Examples"]:::item
    B4 --> B41["LMCache Integration"]:::item
    B4 --> B42["LMDeploy Integration v0.9"]:::item
    B4 --> B43["SGLang Integration v1"]:::item
    B4 --> B44["SGLang Integration"]:::item
    B4 --> B45["vLLM Integration"]:::item

    %% Performance 一级目录（向右展开，无嵌套）
    C --> C1["SGLang Benchmark Results v1"]:::item
    C --> C2["vLLM Benchmark Results v0.2"]:::item
    C --> C3["vLLM Benchmark Results v1"]:::item
    C --> C4["SGLang HiCache Benchmark Results v1"]:::item
    C --> C5["Allocator Benchmark Result"]:::item

    %% Python API Reference 一级目录
    D --> D1["Mooncake Store"]:::item
    D --> D2["Transfer Engine"]:::item
    D --> D3["HTTP Service"]:::item

    %% Design Documents 一级目录
    E --> E1["Architecture"]:::item
    E --> E2["Mooncake Store"]:::item
    E --> E3["P2P Store"]:::item
    E --> E4["Transfer Engine"]:::item
    E --> E5["HiCache Design"]:::item

    %% Troubleshooting 一级目录
    F --> F1["Error Code"]:::item
    F --> F2["Troubleshooting Guide"]:::item

    %% Deployment 一级目录
    G --> G1["Mooncake Store Deployment Guide"]:::item



