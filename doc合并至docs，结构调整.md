# doc现有结构
## 传输组件
ascend_direct_transport.md ascend_transport.md heterogeneous_ascend.md
## Design document
Mooncake EP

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
1. 将ascend_direct_transport.md ascend_transport.md heterogeneous_ascend.md放在Design document/Transfer Engine路径下，同时不在资料中体现ascend_transport.md
2. 将Mooncake EP放在Design document路径下，
3. doc/en/transfer-engine-bench-tuning.md与docs/source/design/transfer-engine.md内容多有重复，建议删除
4. 其余均删除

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



