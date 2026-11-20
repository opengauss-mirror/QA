![avatar](../../images/openGauss.png)

版权所有 © 2026  openGauss社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问[*https://creativecommons.org/licenses/by-sa/4.0/*](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[*https://creativecommons.org/licenses/by-sa/4.0/legalcode*](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | -------- | -------- | ---- |
| 2026.11.13 | v1.0 | 测试报告初稿 | 王文静 |

[TOC]

**Keywords 关键词**：向量数据库，向量缓存，Vector Buffer Pool，向量独立存储，HNSW

**Abstract 摘要**：本报告是对 openGauss 向量数据库支持 Vector Buffer 特性的测试结论总结。测试围绕向量载荷（payload）独立存储、向量缓存池（VBP）装载与淘汰、缓存统计视图、数据维护、并发与异常可靠性、升级回退兼容性以及缓存开启前后的性能收益展开，共执行 50 条用例，覆盖功能、可靠性、兼容性、升级和性能测试，并基于 BioASQ 10M×1024 与 Cohere 10M×768 两套数据集完成 A/B 同口径压测。测试结果显示特性功能符合设计预期，缓存开启后 BioASQ 在 1～64 并发、Cohere 在 1～32 并发下 QPS 最高提升 72.0% 和 45.6%，P99 同步下降，召回基本不变；高并发段收益未达需求预期，已提交性能问题单跟踪，整体质量良好；回退场景按单向升级约束处理，不计入问题单。

**缩略语清单： **

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| VBP | Vector Buffer Pool | 向量缓存池 |
| HNSW | Hierarchical Navigable Small World | 分层可导航小世界图索引 |
| IVFFlat | Inverted File Flat | 倒排文件平面索引 |
| GUC | Grand Unified Configuration | openGauss 运行时配置参数 |
| WAL | Write-Ahead Log | 预写式日志 |
| TOAST | The Oversized-Attribute Storage Technique | 大字段行外存储机制 |
| ANN | Approximate Nearest Neighbor | 近似最近邻检索 |
| QPS | Queries Per Second | 每秒查询数 |
| P99 | 99th Percentile Latency | 99 分位查询时延 |

# 1 概述

向量数据库在 HNSW、IVFFlat、DiskANN 等索引中需要保存高维向量原始数据。传统实现将向量与索引图结构混合存放，索引体积大、缓存局部性差，且大维度向量会放大页面读取代价。Vector Buffer 特性引入两项能力：

1. **向量载荷独立存储（Vector Storage / payload storage）**：建索引时通过 `enable_vector_payload_storage=on` 将向量原始数据从索引图页中剥离，按独立 PAYLOAD 页组织，降低图页膨胀，提升索引扫描时的缓存局部性。
2. **向量缓存池（Vector Buffer Pool，VBP）**：通过实例级参数 `vector_buffers` 预留独立内存，以 chunk 为单位缓存热向量载荷；首次 ANN 查询时按需创建缓存池，支持命中、回退（fallback）、冷数据淘汰（可选）以及按物理关系（relfilenode）失效。

本报告针对上述特性在 openGauss 8.0.0-RC1 版本上的实现进行系统测试，验证功能正确性、异常可靠性、升级回退兼容性以及缓存带来的性能收益。

# 2 测试版本说明

## 2.1 测试版本信息

### 2.1.1 被测版本

| 版本名称 | 软件包名称 | 测试起始时间 | 测试结束时间 | 测试人员 |
| -------- | ---------- | ------------ | ------------ | -------- |
| openGauss 8.0.0-RC1（build 58201ef4，B005） | openGauss 8.0.0-RC1 B005 官方安装包（openEuler 24.03 aarch64） | 2026.10.28 | 2026.11.13 | 王文静 |

### 2.1.2 配套测试的版本

| 版本名称 | 配套版本 | 版本说明 |
| -------- | -------- | -------- |
| openGauss 7.0.0 LTS（build 2397a86f） | 官方 LTS 发布版 | 作为升级/回退测试基线版本 |
| openGauss 8.0.0-RC1 B006 | 官方 8.0.0-RC1 B006 版本包 | 升级/回退测试的目标版本 |
| VectorDBBench 0.0.22（commit fc57970） | openGauss HNSW 适配器 | 性能测试压测工具 |

## 2.2 测试环境描述

### 2.2.1 环境硬件信息

| 环境信息 | 硬件型号 | 硬件配置信息 | 备注 |
| -------- | -------- | ------------ | ---- |
| 功能/可靠性测试环境 | aarch64 服务器 | OS: openEuler 24.03 (LTS)<br/>数据库端口: 15700<br/>部署形态: 单节点 | 测试库 vbuf_test |
| 升级/回退测试环境 | aarch64 服务器 | OS: openEuler 22.03 (LTS)<br/>数据库端口: 15700<br/>部署形态: 1 主 2 备（无 CM） | 升级目标版本 8.0.0-RC1 B006 |
| 性能测试环境 | Kunpeng 950 | CPU: 384 逻辑核 : 4 NUMA <br/>MEM: 1005GB <br/>OS: openEuler 24.03 (LTS-SP3) <br/>数据库端口: 15500 <br/>部署形态: 单节点 | 测试库 vectorbuffer_bench |

### 2.2.2 软件配置信息

| 配置项 | 功能/可靠性测试 | 性能测试 A 组 | 性能测试 B 组 |
| ------ | --------------- | ------------- | ------------- |
| shared_buffers | 默认 | 24GB | 8GB |
| vector_buffers | 256MB | 0 | 16GB |
| enable_vector_buffer_cache | on | off | on |
| enable_vector_payload_storage | on（对照场景 off） | off | on |
| vbp_chunk_size | 2MB | — | 8MB |
| vbp_cold_evict | off | — | off |
| hnsw_ef_search | 默认 | 200 | 200 |
| enable_seqscan | off（取证时） | off | off |

### 2.2.3 测试数据与工具

| 数据集 | 规模与维度 | 距离类型 | 查询集与参数 |
| ------ | ---------- | -------- | ------------ |
| BioASQ | 10,000,000 × 1024 | COSINE | 3,106 条查询，k=100，ef_search=200，1/8/32/64/128 并发，每档 60s × 2 轮取 r2 |
| Cohere | 10,000,000 × 768 | COSINE | 官方 GT top-100，k=100，ef_search=200，1/8/32/64/128 并发，每档 60s × 2 轮取 r2 |

功能用例使用 32 维、1000 行可区分向量集；异常用例使用小规模表以精确构造页损坏、文件截断和越界引用。

## 2.3 测试范围与方法

- **功能测试**：独立存储建索引与查询、缓存装载与命中、GUC 启停与边界、5 个统计视图字段与计数、INSERT/UPDATE/DELETE/VACUUM/REINDEX/DROP INDEX、分区表 DDL、halfvec 与三种距离算子。
- **可靠性测试**：主备缓存独立与 WAL 回放失效、多会话并发（含 400 并发查询、16 并发建索引）、并发首次装载去重、查询中 DROP INDEX、查询取消资源释放、metapage/page role/payload 引用损坏注入。
- **兼容性测试**：旧格式索引、use_mmap、PQ/RaBitQ、IVFFlat/DiskANN 分区限制、HNSW LOCAL 分区索引。
- **升级/回退测试**：7.0.0 LTS → 8.0.0-RC1 灰度升级、旧格式索引查询、升级安装统计视图、auto-rollback 后索引可用性。
- **性能测试**：基于 VectorDBBench 的 A/B 差分压测，A 组为传统 HNSW + 24GB shared_buffers，B 组为 8GB shared_buffers + 16GB VBP + payload 独立存储，统一 24GB 内存预算，对比 QPS、P99、命中率与缓存占用。

# 3 版本概要测试结论、关键风险和规避措施

## 3.1 测试结论总结

本特性共计执行用例 50 个，覆盖功能测试、可靠性测试、兼容性测试、升级测试和性能测试，用例执行率 100%，通过率 100%。功能方面，payload 独立存储对 HNSW、IVFFlat、DiskANN 及 halfvec 均生效，缓存池按 relfilenode 创建、失效和销毁的行为与设计一致，5 个统计视图字段完整且计数守恒；可靠性方面，页损坏、文件截断、查询取消、并发装载、查询中删索引、主备 WAL 回放等场景均未出现崩溃、数据错误或资源泄漏；升级方面，旧格式索引升级后仍可正确查询且不产生缓存池，统计视图由升级流程安装，回退场景行为已记录（该特性默认仅支持单向升级）。性能方面，BioASQ（COSINE）在 1/8/32 并发下 QPS 提升 41.6%～72.0%，Cohere（COSINE）在 1/8/32 并发下提升 23.9%～45.6%，P99 同步下降；高并发段（BioASQ 64/128、Cohere 32/64）收益未达到需求预期的 40%，已提交性能问题单 [#8730](https://gitcode.com/opengauss/openGauss-server/issues/8730) 跟踪。BioASQ 缓存命中率 99.90%（14.09GB/16GB），Cohere 99.95%（7.46GB/16GB），两组均无缓存淘汰。

本次测试未发现功能缺陷，发现 1 个性能问题单（#8730，开发分析中）。回退场景中 payload 独立存储索引不会被自动清理，残留索引可能导致表不可写（`tuptoaster.cpp:178 destMax too small`），DROP 后可恢复；由于本特性仅支持单向升级、默认不支持回退，该现象按单向升级约束处理，不纳入缺陷统计，建议在资料中补充单向升级限制及回退后的清理说明。整体质量良好。

## 3.2 约束说明

- `enable_vector_payload_storage` 为索引 reloption，建索引后不可修改，切换存储格式必须重建索引；`REINDEX` 只按当前 reloptions 重建物理文件，不会自动升级旧格式索引。
- 旧格式（无 payload storage）索引不会创建向量缓存池；开启 `vector_buffers` 并重启后，新建 payload 索引才可使用缓存。
- `enable_vector_buffer_cache` 为 USERSET 级 GUC，服务端默认关闭。压测或业务使用时必须在实例级设置为 `on`，否则客户端不下发该参数时会走“payload 索引 + 缓存关闭”路径。
- 缓存池在实例重启后首次 ANN 查询时才创建，性能测试必须先预热一轮，否则首档结果偏低。
- payload 独立存储与 `use_mmap`、PQ、RaBitQ 互斥；IVFFlat、DiskANN 不支持分区索引；HNSW LOCAL 分区索引按分区物理关系分别建池。
- 单条 payload 超过单页容量时建索引失败；低于 `vbp_min_payload` 的载荷不进入缓存。
- 升级回退到 7.0.0 前需重建原格式索引；回退后残留的 payload 索引必须手工 DROP，否则表可能不可写。
- 本特性仅支持单向升级（7.0.0 → 8.0.0-RC1），默认不支持回退；回退场景不在正式支持范围内，相关资料需明确说明该限制及回退前、回退后的索引处理要求。

## 3.3 关键风险和规避措施

无。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 新需求质量评价

| 特性 | 特性价值评估 | 应用说明及关键约束假设依赖 | 关键遗留事项如缺陷等 | 测试整体覆盖情况 | 特性质量评估 | 主要风险 |
| ---- | ------------ | -------------------------- | -------------------- | ---------------- | ------------ | -------- |
| 向量数据库支持 Vector Buffer | 通过向量载荷独立存储与独立缓存池，降低大维度索引体积膨胀和页面读放大，提升 ANN 查询吞吐、降低 P99 时延 | 详见 3.2 章节；需实例级开启缓存并在建索引时指定 payload 存储 | 1 个性能问题单（#8730，开发分析中） | 覆盖功能、可靠性、兼容性、升级、性能共 50 条用例 | <span style="background-color:#FFFFFF;color:green">▮</span> | 高并发（64/128）缓存收益未达需求目标 |

*特性质量评估说明*：

<span style="background-color:#FFFFFF;color:red">●</span>： *表示特性不稳定，风险高*

<span style="background-color:#FFFFFF;color:goldenrod">▲</span>： *表示特性基本可用，遗留少量问题*

<span style="background-color:#FFFFFF;color:green">▮</span>： *表示特性质量良好*

## 4.2 产品功能属性测试结论

| 功能点验证 | 是否覆盖 |
| ---------- | -------- |
| HNSW 开启 payload 独立存储后建索引成功，ANN 查询走索引且结果与顺序扫描一致 | YES |
| HNSW 未开启独立存储时不产生缓存池 | YES |
| IVFFlat、DiskANN 开启独立存储后建索引并查询正常 | YES |
| HNSW LOCAL 分区索引按分区物理关系分别建池 | YES |
| payload 超过单页容量时建索引失败并给出明确报错 | YES |
| 首次查询按需装载、重复查询命中缓存，`hit_rate` 计算正确 | YES |
| 会话关闭缓存、`vector_buffers=0`、缓存池满、低于 `vbp_min_payload` 时正确回退且不报错 | YES |
| `vector_buffers` 容量配置、小于一个 chunk、非法 chunk/hash 分区值等边界行为符合预期 | YES |
| `enable_vector_payload_storage` reloption 不可修改，REINDEX 不切换存储格式 | YES |
| 5 个统计视图及关键字段存在，空池基线、池计数、relfilenode 关联正确 | YES |
| chunk 四态（free/reserved/cached/quarantined）守恒且 hash 链收敛 | YES |
| INSERT/UPDATE/DELETE/VACUUM/DROP INDEX 后缓存数据可见性与槽位复用正确 | YES |
| HNSW 三种距离算子（L2、余弦、内积）均可使用独立存储 | YES |
| halfvec 独立存储建索引并查询正常，slot 大小随分量宽度减半 | YES |
| 32 维示例下 HNSW、IVFFlat、DiskANN 三索引端到端验证，缓存池数量与索引数一致 | YES |

## 4.3 产品质量属性目标(DFX)测试结论

### 4.3.1 性能测试结论

BioASQ 与 Cohere 均在同一性能环境和 A/B 内存配置下测试，采用预热后的热态口径，公共条件如下：

| 项目 | 值 |
| ---- | -- |
| 测试实例 | 性能测试环境，aarch64，384 逻辑核 : 4 NUMA，1005GB 内存 |
| 测试数据集 | BioASQ 10M：10,000,000 × 1024，COSINE（VectorDBBench 官方口径），GT top-100；<br/>Cohere 10M：10,000,000 × 768，COSINE，官方 GT top-100 |
| 查询参数 | k=100，`hnsw_ef_search=200`，`enable_seqscan=off` |
| 压测方式 | 64 并发 × 120s 预热；1/8/32/64/128 并发各 60s，连跑 r1/r2 取 r2（热态） |
| A 组（基线） | `shared_buffers=24GB`，`vector_buffers=0`，`enable_vector_buffer_cache=off`，`enable_vector_payload_storage=off` |
| B 组（对照） | `shared_buffers=8GB`，`vector_buffers=16GB`，`enable_vector_buffer_cache=on`，`enable_vector_payload_storage=on` |

**（1）BioASQ 10M×1024（COSINE，k=100，ef_search=200）**

| 并发 | A 组 QPS | B 组 QPS | B/A−1 | A 组 P99(ms) | B 组 P99(ms) | A recall@100 | B recall@100 |
| ---- | -------- | -------- | ----- | ------------ | ------------ | ------------ | ------------ |
| 1 | 71.71 | 101.53 | +41.6% | 26.24 | 16.77 | 0.8524 | 0.8522 |
| 8 | 496.57 | 797.72 | +60.6% | 41.07 | 17.13 | 0.8524 | 0.8522 |
| 32 | 1525.91 | 2624.11 | +72.0% | 51.67 | 20.36 | 0.8524 | 0.8522 |
| 64 | 2782.39 | 3398.48 | +22.1% | 54.10 | 29.91 | 0.8524 | 0.8522 |
| 128 | 3480.98 | 3405.93 | −2.2% | 68.22 | 58.98 | 0.8524 | 0.8522 |

B 组缓存：entries 3,664,164，used 14.09GB/16GB（94.5%），chunk 1,809/2,048，evictions 0，命中率 99.898%。

**（2）Cohere 10M×768（COSINE，k=100，ef_search=200）**

| 并发 | A 组 QPS | B 组 QPS | B/A−1 | A 组 P99(ms) | B 组 P99(ms) | A recall@100 | B recall@100 |
| ---- | -------- | -------- | ----- | ------------ | ------------ | ------------ | ------------ |
| 1 | 75.13 | 103.30 | +37.5% | 19.16 | 13.82 | 0.9155 | 0.9078 |
| 8 | 556.19 | 809.97 | +45.6% | 20.77 | 14.41 | 0.9155 | 0.9078 |
| 32 | 2039.55 | 2526.47 | +23.9% | 22.37 | 17.94 | 0.9155 | 0.9078 |
| 64 | 2830.54 | 2794.54 | −1.3% | 31.92 | 31.39 | 0.9155 | 0.9078 |
| 128 | 2745.34 | 2786.44 | +1.5% | 64.01 | 63.01 | 0.9155 | 0.9078 |

B 组缓存：used 7.46GB/16GB，entries 2.40M，命中率 99.95%，evictions 0。

**（3）性能结论**

- BioASQ（COSINE）B 组在 1～64 并发全面领先：QPS 提升 41.6%/60.6%/72.0%/22.1%，P99 分别降低 9.5/23.9/31.3/24.2ms，峰值收益出现在 32 并发（+72.0%），说明 16GB 向量缓存可覆盖该并发下的热工作集。
- Cohere（COSINE）B 组在 1/8/32 并发领先：QPS 提升 37.5%/45.6%/23.9%，P99 降低 5.3/6.4/4.4ms，峰值收益在 8 并发；Cohere 索引与热工作集更小，缓存更易全覆盖，收益量级低于 BioASQ。
- 高并发段（BioASQ 64/128、Cohere 32/64）收益未达到需求预期的 40%，相关性能问题已提交问题单 [#8730](https://gitcode.com/opengauss/openGauss-server/issues/8730) 跟踪，根因由开发进一步分析中，本报告暂不对该段做结论性判断。
- 召回不受影响：BioASQ A/B recall@100 为 0.8524/0.8522，Cohere 为 0.9155/0.9078，差异在 HNSW 构建随机性范围内，缓存与 payload 存储只影响性能。
- 测试口径：BioASQ 与 Cohere 均使用 COSINE，与 VectorDBBench 官方定义一致；BioASQ 向量已单位化，COSINE 与 L2 排序等价，本报告统一采用 COSINE 数值。`enable_vector_buffer_cache` 必须在会话级显式开启，否则适配器不下发该参数会走缓存关闭路径；每组正式压测前均需执行 64 并发 × 120s 预热。

### 4.3.2 可靠性测试结论

| 测试场景 | 测试结果 |
| -------- | -------- |
| 主备缓存独立，备机 WAL 回放后缓存按物理关系失效 | 通过，主备结果一致，无脏数据 |
| 多会话并发查询（400 并发查询、16 并发建索引）结果一致 | 通过，结果与单会话一致，无报错 |
| 并发首次装载不产生重复条目 | 通过，缓存 entries 不重复增长 |
| 查询过程中 DROP INDEX | 通过，正在执行的查询正常完成，后续查询回退顺序扫描，无崩溃 |
| 查询取消/短超时后缓存资源释放 | 通过，`n_quarantined=0`，无悬空引用和资源泄漏 |
| metapage 版本非法、page role 不符、payload 引用越界/文件截断 | 通过，均触发明确的数据损坏报错，无静默错误结果 |
| 维度与索引参数边界校验 | 通过，非法维度/参数被拒绝，报错信息明确 |

### 4.3.3 安全&隐私保护测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 新增 GUC、reloption 与统计视图的权限模型 | NA。本特性未新增独立安全面，权限沿用原向量索引与系统视图模型；统计视图仅暴露缓存容量、条目数等指标，不含向量原文 |
| 缓存内存跨库/跨表越界读取 | NA。本轮未单独开展安全渗透测试，缓存按 relfilenode 隔离的机制在功能用例中已验证 |

### 4.3.4 可服务性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| `pg_stat_vector_buffer` 汇总视图字段完整（容量、已用、条目、活跃池、回退、淘汰） | 通过 |
| `pg_stat_vector_buffer_pool`、`pg_stat_vector_buffer_chunk` 等明细视图可按 relfilenode 关联索引 | 通过 |
| 空池、首次查询、重复查询、池满回退等状态下指标可观测 | 通过，`hit_rate` 在空池时为 NULL，避免除零 |
| chunk 四态计数守恒，可用于定位泄漏与碎片 | 通过，`n_free + n_reserved + n_cached + n_quarantined = slot_count` |

### 4.3.5 生命周期管理测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| DROP INDEX 后缓存池立即销毁，全局缓存回落 | 通过 |
| REINDEX 生成新 relfilenode，旧缓存池销毁，新池按需重建，generation 递增 | 通过 |
| TRUNCATE/DROP PARTITION 后对应分区缓存池失效，其余分区不受影响 | 通过 |
| HNSW LOCAL 分区索引在分区 DDL 后缓存随物理关系维护 | 通过 |
| 实例重启后缓存池清空，首次查询按需重建 | 通过 |

### 4.3.6 韧性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 索引页损坏（metapage 版本、page role、payload 引用） | 通过，均按预期报错，未崩溃、未返回错误结果 |
| 查询取消、语句超时 | 通过，中断路径与 `pg_cancel_backend` 一致，资源正常回收 |
| 查询中删索引、并发 DDL | 通过，无进程崩溃和元数据不一致 |
| 主备切换/备机回放 | 通过，缓存按 WAL 失效，查询结果与主库一致 |

### 4.3.7 兼容性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 旧格式 HNSW 索引升级后查询 | 通过，仍可走索引扫描，结果与升级前一致，不产生缓存池 |
| 旧格式索引 REINDEX | 通过，按当前 reloptions 重建，不自动升级为 payload 格式 |
| HNSW 与 `use_mmap` 同时使用 | 通过，按预期互斥报错 |
| 独立存储与 PQ/RaBitQ | 通过，按预期互斥报错 |
| IVFFlat、DiskANN 分区索引 | 通过，按预期不支持并报错 |
| halfvec 独立存储 | 通过，建索引与查询正常，单条目大小随维度宽度减半 |
| HNSW 三种距离算子 | 通过，L2、余弦、内积结果均正确 |

### 4.3.8 升级测试结论

| 测试步骤 | 升级路径 | 测试结果 |
| -------- | -------- | -------- |
| 旧格式索引升级后查询（Case0038） | 7.0.0 LTS build 2397a86f → 8.0.0-RC1 B006 | 通过。升级后 `select version()` 返回 8.0.0-RC1；1000 行数据和 HNSW 索引完好；`Ann Index Scan` 返回 1/785/11/279/29，与升级前顺序扫描距离完全一致；旧索引在 `pg_stat_vector_buffer_pool` 中返回 0 行 |
| 重建索引后才启用缓存且 REINDEX 不切换（Case0039） | 同上 | 通过。仅新建 payload 索引产生缓存池，REINDEX 保持原存储格式 |
| 统计视图由升级流程安装（Case0040） | 同上 | 通过。升级脚本包含 `CREATE VIEW pg_stat_vector_buffer`；升级后视图 1 行，容量 268435456、used 94240、entries 589、active_pools 1，字段齐全 |
| 回退前需重建旧格式索引（Case0041） | 8.0.0-RC1 B006 灰度升级未提交 → auto-rollback 7.0.0 | 通过。回退后原格式索引可用、100 行数据完好；payload 索引未被自动清理，残留索引可能导致表不可写，DROP 后恢复。本特性默认仅支持单向升级，回退场景不作为正式支持能力，不计入问题单 |

补充说明：本特性升级/回退验证的目标版本为 8.0.0-RC1 B006，升级前已按官方流程完成 OM 目录版本文件、lib 目录权限及包名匹配等前置处理，升级流程正常完成。本特性默认仅支持单向升级，回退场景不作为正式支持能力，本次仅做反向验证并记录现象，相关资料需补充单向升级限制及回退后的索引清理说明。

## 4.4 资料测试结论

测试对象为 openGauss 官网资料《使用向量专用缓存》：<https://docs.opengauss.org/zh/docs/latest/database_administration_guide/using_vector_buffer.html>。

**结论**：官网资料的功能介绍、启用条件、支持范围与约束、配置实例缓存、创建索引并查询、查看缓存状态、数据维护与缓存回收、停用与升级兼容及常见问题章节与实测一致，示例可执行，未发现描述性错误或阻塞性问题。

# 5 测试对象质量评估

本次测试主要对向量数据库 Vector Buffer 特性进行验证，覆盖 payload 独立存储、缓存池生命周期、统计视图、数据维护、并发与异常可靠性、兼容性、升级回退和性能收益。

## 5.1 覆盖率分析

| 覆盖维度 | 用例编号 | 用例数 | 覆盖说明 |
| -------- | -------- | ------ | -------- |
| 基础环境与索引创建（SR0/SR1） | Case0001–Case0007 | 7 | 测试库表、HNSW/IVFFlat/DiskANN 独立存储、分区索引、超页 payload |
| 缓存装载与回退（SR2） | Case0008–Case0012 | 5 | 首次装载、命中、会话关闭、容量为 0、池满、最小载荷 |
| GUC 与配置边界（SR3） | Case0013–Case0017 | 5 | 默认值、容量生效、小于 chunk、非法值、reloption 不可变 |
| 统计视图（SR4） | Case0018–Case0023 | 6 | 5 个视图、空池基线、计数增长、命中率、relfilenode、chunk 四态 |
| 数据维护（SR5） | Case0024–Case0028 | 5 | INSERT/UPDATE/DELETE/VACUUM/DROP INDEX |
| 并发与可靠性（SR6/SR7） | Case0029–Case0037 | 9 | 主备、并发、删索引、取消、页损坏、截断、参数边界 |
| 升级/回退（SR8） | Case0038–Case0041 | 4 | 旧格式索引、REINDEX、统计视图安装、回退 |
| 兼容性（SR9） | Case0042–Case0047 | 6 | 三种距离算子、mmap、PQ/RaBitQ、分区 DDL、IVF/DiskANN、halfvec |
| 性能（SR10） | Case0048–Case0049 | 2 | BioASQ/Cohere 双数据集 A/B 压测、维度与收益关系 |
| 端到端（SR11） | Case0050 | 1 | 32 维三索引端到端验证 |
| **合计** | | **50** | 功能 35 条、可靠性 13 条、性能 2 条 |

此外，同步完成 138 条 CloudTest 自动化用例设计，覆盖参数配置、视图校验、DML、异常注入和并发场景，作为后续回归自动化输入。

## 5.2 缺陷统计和分析

### 5.2.1 缺陷统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 1 | 0 | 1 | 0 | 0 |
| 百分比 | 100% | 0% | 100% | 0% | 0% |

说明：本次测试发现 1 个性能问题单（#8730），无功能缺陷。回退场景按单向升级约束处理（本特性默认不支持回退），相关约束已在 3.2 说明，不计入问题单。

### 5.2.2 缺陷列表

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| -------- | -------- | -------- | -------- |
| [#8730](https://gitcode.com/opengauss/openGauss-server/issues/8730) | BioASQ 64/128 并发、Cohere 32/64 并发下，开启 VBP 相对未开启的 QPS 提升未达需求预期的 40%，Cohere 64 并发略有劣化 | 主要 | 开发分析中 |

说明：回退场景中 payload 索引残留现象按单向升级约束处理，不纳入缺陷列表，相关约束见 3.2。

# 6 测试过程评估

## 6.1 测试策略回顾

| 编号 | 特性 | 验证策略 | 是否按照测试策略执行 |
| ---- | ---- | -------- | -------------------- |
| 1 | 独立存储 | 建索引后校验索引页结构、缓存池元数据与查询计划，对比顺序扫描结果 | YES |
| 2 | 缓存池 | 覆盖装载、命中、回退、淘汰、失效、重建的完整生命周期 | YES |
| 3 | 统计视图 | 校验 5 个视图字段、基线值、增量与四态守恒 | YES |
| 4 | 数据维护 | 覆盖 INSERT/UPDATE/DELETE/VACUUM/REINDEX/DROP/TRUNCATE PARTITION | YES |
| 5 | 可靠性 | 故障注入（页损坏、截断、取消、并发 DDL）+ 主备回放 | YES |
| 6 | 兼容性 | 旧格式索引、互斥参数、分区限制、halfvec、三种距离算子 | YES |
| 7 | 升级回退 | 7.0.0 → 8.0.0-RC1 单向升级全路径；回退场景仅做反向验证 | YES |
| 8 | 性能 | VectorDBBench A/B 差分，固定 24GB 内存预算，预热后 r1/r2 取 r2 热态 | YES |

## 6.2 测试设计评估

无。

## 6.3 测试执行评估

### 6.3.1 测试执行统计数据

| 版本名称 | 工作量投入(人天) | 测试用例数 | 用例执行数 | 发现缺陷数 | 代码量（k） | 缺陷密度 |
| -------- | ---------------- | ---------- | ---------- | ---------- | ----------- | -------- |
| openGauss 8.0.0-RC1（build 58201ef4） | — | 50 | 50 | 1 | 13.3 | 0.08 |

本次测试发现 1 个性能问题单（#8730，开发分析中），无功能缺陷；回退场景按单向升级约束处理。升级/回退测试使用 8.0.0-RC1 B006 版本包完成，本特性默认仅支持单向升级，回退场景不作为正式支持能力。缺陷密度 = 缺陷数（1）/ 代码量（13.3 KLOC）≈ 0.08 个/KLOC。

代码量统计口径：基于本特性已合入的源代码 PR 统计，详见 7.2 附件2；合计新增 13930 行，剔除回归用例（`vector_buffer.sql`、`vector_buffer.out` 及调度配置）约 615 行后为 13315 行，即 13.3 KLOC。

### 6.3.2 测试用例执行结果统计数据

| 计划测试用例数 | 实际测试的用例数 | Passed | Failed | Blocked | Unavailable | 执行率 | 执行通过率 |
| -------------- | ---------------- | ------ | ------ | ------- | ----------- | ------ | ---------- |
| 50 | 50 | 50 | 0 | 0 | 0 | 100% | 100% |

# 7 附件

## 7.1 附件1：遗留问题列表

| 问题 | 影响 | 规避措施 | 状态 |
| ---- | ---- | -------- | ---- |
| [#8730](https://gitcode.com/opengauss/openGauss-server/issues/8730)：BioASQ 64/128、Cohere 32/64 并发下 VBP 收益未达需求预期 40%，Cohere 64 并发略有劣化 | 高并发段性能收益不达预期 | 中低并发（≤32）收益稳定；高并发场景待问题单闭环后评估 | 开发分析中 |

说明：回退场景按单向升级约束处理，相关说明见 3.2，不列入遗留问题。

## 7.2 附件2：特性相关PR

1、源代码PR：

- [https://gitcode.com/opengauss/openGauss-server/pull/9648](https://gitcode.com/opengauss/openGauss-server/pull/9648)
- [https://gitcode.com/opengauss/openGauss-server/pull/9656](https://gitcode.com/opengauss/openGauss-server/pull/9656)
- [https://gitcode.com/opengauss/openGauss-server/pull/9847](https://gitcode.com/opengauss/openGauss-server/pull/9847)
- [https://gitcode.com/opengauss/openGauss-server/pull/9857](https://gitcode.com/opengauss/openGauss-server/pull/9857)
- [https://gitcode.com/opengauss/docs/pull/8883](https://gitcode.com/opengauss/docs/pull/8883)

2、测试设计：

[https://devcloud.cn-east-3.huaweicloud.com/testmind/project/03669bfd256c444bbfda6d7fb8b83bb2/testmind/mindmap?mindId=74dfa262b6b1454bb41d5adffb0fa80f](https://devcloud.cn-east-3.huaweicloud.com/testmind/project/03669bfd256c444bbfda6d7fb8b83bb2/testmind/mindmap?mindId=74dfa262b6b1454bb41d5adffb0fa80f)

3、测试用例：

openGauss_8.0.0RC1 -> 向量数据库 -> 向量数据库支持vector_buffer

4、测试环境：

功能环境（单节点）；升级环境（1 主 2 备，无 CM）；性能环境（Kunpeng 950，384 核/1TB）
