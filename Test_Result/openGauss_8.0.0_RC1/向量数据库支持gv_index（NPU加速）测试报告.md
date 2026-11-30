![avatar](../../images/openGauss.png)

版权所有 © 2026  openGauss社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问[*https://creativecommons.org/licenses/by-sa/4.0/*](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[*https://creativecommons.org/licenses/by-sa/4.0/legalcode*](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | -------- | -------- | ---- |
| 2026.11.19 | v1.0 | 测试报告初稿 | 王文静 |
| 2026.11.25 | v1.1 | 性能测试补充数据导入耗时（11062s，3h04m22s）及入库+构图总耗时 | 王文静 |
| 2026.11.25 | v1.2 | 删除 GV-PF-005（容量数据采集类）用例，用例数 70→69，通过数 65→64 | 王文静 |
| 2026.11.27 | v1.3 | 补充资料问题单 docs#7378，缺陷数 6→7；补充工作量投入 10 人天 | 王文静 |

[TOC]

**Keywords 关键词**：向量数据库，gv_index，gv_graph，NPU 加速，昇腾 910B，SPQ 分布式，Vamana，量化

**Abstract 摘要**：本报告是对 openGauss 8.0.0-RC1 向量数据库 gv_index（gv_graph 索引 + NPU 加速）特性的测试结论总结。测试覆盖功能、参数边界、数据维护、可靠性、分布式、资料与性能七类场景，跨 CPU、NPU、分布式三套环境共执行 69 条用例，通过 64 条、失败 5 条，执行率 100%。功能层面，gv_graph 在 ASTORE/USTORE 表上的建索引、检索、召回与构建参数边界校验基本完整，NPU 通路真实生效，1 亿向量数据入库及 10 分区 LOCAL 索引构建在 10h 内完成；分布式（SPQ v2，1CN+2DN）主链路可用。测试发现段页式表建索引触发 PANIC（P1）、NPU 版安装包 create extension 失败等共 7 张问题单；另 1 张 gs_dump 工具问题不计入缺陷密度。整体功能可用，建议修复阻断项后再发布。

**缩略语清单： **

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| ANN | Approximate Nearest Neighbor | 近似最近邻检索 |
| NPU | Neural Processing Unit | 昇腾神经网络处理器 |
| CANN | Compute Architecture for Neural Networks | 昇腾异构计算架构 |
| HBM | High Bandwidth Memory | 高带宽显存 |
| GUC | Grand Unified Configuration | openGauss 运行时配置参数 |
| SPQ | Shared-nothing Parallel Query | 分布式查询插件 |
| CN / DN | Coordinator Node / Data Node | 分布式协调节点 / 数据节点 |
| LOCAL | Local Partition Index | 分区表的本地分区索引 |
| lvq / pq | Locally-constrained Vector Quantization / Product Quantization | 局部约束量化 / 乘积量化 |
| QPS | Queries Per Second | 每秒查询数 |
| P99 | 99th Percentile Latency | 99 分位查询时延 |

# 1 概述

gv_index 是 openGauss 向量数据库提供的磁盘图向量索引扩展，其索引访问方法 `gv_graph` 基于 Vamana/DiskANN 类磁盘图算法，支持 ASTORE/USTORE 表、LOCAL 分区索引，并可选通过昇腾 NPU（`prune_alg=npu_knn`）加速图构建与剪枝。8.0.0-RC1 版本新增/完善了以下能力：

1. **NPU 加速**：通过 `enable_npu`、`npu_device_mask`、`npu_device_max_mem` 等 GUC 控制 NPU 参与索引构建，使用 `prune_alg=npu_knn` 走 NPU 剪枝通路。
2. **构建参数体系**：开放 `storage_type`、`quantization_type`、`graph_degree`、`subgraph_count`、`num_parallels`、`prune_alg`、`enable_vector_copy`、`build_with_quantized_vector` 共 8 个构建参数。
3. **分布式支持**：在 SPQ v2（1CN+2DN）集群上支持分布式建索引下发、查询下推与 DML 同步。
4. **数据维护**：支持 INSERT/UPDATE/DELETE/VACUUM 等表数据操作下的索引可用性。

本报告针对上述能力在 openGauss 8.0.0-RC1 上的实现进行系统测试，验证功能正确性、参数边界、NPU 真实生效性与性能收益、分布式可用性以及资料完备性，并对测试中发现的问题给出定级与修复建议。

# 2 测试版本说明

## 2.1 测试版本信息

### 2.1.1 被测版本

| 版本名称 | 软件包名称 | 测试起始时间 | 测试结束时间 | 测试人员 |
| -------- | ---------- | ------------ | ------------ | -------- |
| openGauss 8.0.0-RC1（CPU 版，单机主备） | openGauss 8.0.0-RC1 企业版（openEuler 24.03 aarch64） | 2026.11.18 | 2026.11.19 | 王文静 |
| openGauss 8.0.0-RC1（NPU 版，build 44e00817） | NPU 版安装包（2026-11-11 编译） | 2026.11.13 | 2026.11.19 | 王文静 |
| openGauss 8.0.0-RC1（SPQ 分布式，build 03e37f1c） | SPQ 版安装包（2026-11-09 编译） | 2026.11.19 | 2026.11.19 | 王文静 |

### 2.1.2 配套测试的版本

| 版本名称 | 配套版本 | 版本说明 |
| -------- | -------- | -------- |
| GaussVector 组件（CPU 版） | 随 8.0.0-RC1 安装包提供 | 不含 npu_knn 通路 |
| GaussVector 组件（NPU 版） | [GaussVector_26.2](https://www.hikunpeng.com/boostkit/download)（BoostKit 下载，libannlite.so） | 含 npu_knn 通路 |
| SPQ 插件 | 2.0.0 | 提供分布式 CN/DN 与 SET 传播机制 |
| gv_index 扩展 | 1.0 | gv_graph 索引访问方法 |
| VectorDBBench | [VectorDBBench-gv-index](https://gitcode.com/Setname/VectorDBBench-gv-index)（gv_index 适配分支） | 100M 召回与 QPS 压测 |
| Ascend 驱动 / CANN | 驱动 25.2.2 / [CANN 8.5.2](https://support.huawei.com/enterprise/zh/atlas-computing/cann-pid-251168373/software) | 910B4 双卡 |

## 2.2 测试环境描述

### 2.2.1 环境硬件信息

| 环境信息 | 硬件型号 | 硬件配置信息 | 备注 |
| -------- | -------- | ------------ | ---- |
| 功能/可靠性测试环境 | aarch64 服务器 | OS: openEuler 24.03 (LTS)<br/>部署形态: 1 主 1 备 | 测试库 gvdb，CPU 版组件 |
| NPU 功能/性能环境 | 昇腾服务器 | NPU: 2 × 910B4<br/>驱动: 25.2.2<br/>OS: openEuler 24.03<br/>部署形态: 单节点 | build 44e00817，NPU 版组件 |
| 分布式测试环境 | 单机多实例 | 1CN + 2DN<br/>OS: openEuler 24.03 | SPQ v2，build 03e37f1c |

### 2.2.2 软件配置信息

| 配置项 | CPU 功能环境 | NPU 环境 | 分布式环境 |
| ------ | ------------ | -------- | ---------- |
| shared_buffers | 默认 | 270GB | 默认 |
| max_process_memory | 默认 | 680GB | 默认 |
| work_mem / maintenance_work_mem | 默认 | 2GB / 2GB | 默认 |
| enable_npu | — | on（NPU 用例） | on（SET LOCAL 下发） |
| npu_device_mask | — | 3 | 3 |
| npu_device_max_mem | — | 默认 64MB，用例内会话级设置 | 16GB（D-009） |
| gv_graph_nprobes | 128 | 128 | 128 |
| graph_degree / subgraph_count | 默认（48 / 1） | 48 / 1 | 默认 |
| quantization_type / prune_alg | lvq / vamana | lvq / vamana 或 npu_knn | vamana 或 npu_knn |
| num_parallels | 32 | 32 / 64 | 8 |

### 2.2.3 测试数据与工具

| 数据集 | 规模与维度 | 距离类型 | 查询集与参数 |
| ------ | ---------- | -------- | ------------ |
| 功能用例集 | 2000 行 × 8 维（另有 1 万行 × 768 维） | L2（`<->`） | k=1～10，含距离并列样本 |
| npu_t1m | 1,000,000 × 768 | L2 | 真精确基线 90 条查询，k=10 |
| LAION | 100,000,000 × 768，10 分区 p0～p9 | L2 | 1000 外部 query，k=10，8/32/64 并发 |
| 分布式用例集 | 2000 行 × 8 维，8 分片 | L2 | k=10 |

功能用例使用 8 维可构造并列值的小规模数据；性能用例使用 LAION 公开数据集，召回以真精确 L2 结果为基线。

# 3 版本概要测试结论

## 3.1 测试结论总结

本次共 69 条用例（唯一用例，套件条次合计 72），跨 CPU、NPU、分布式三套环境全部执行：通过 64 条、失败 5 条，执行率 100%，执行通过率 92.8%。

功能方面，`gv_graph` 在 ASTORE 表上的建索引、top-k 检索、召回一致性与 DML 后索引可用性符合设计；8 个构建参数的合法边界与越界值校验基本完整，`quantization_type` 缺少非法值白名单，UStore 表 DML 未适配（详见 5.2.2 问题 [#8707](https://gitcode.com/opengauss/openGauss-server/issues/8707)、[#8732](https://gitcode.com/opengauss/openGauss-server/issues/8732)）。

NPU 方面，通路真实生效（构建期 AICore 忙、HBM 峰值 32882MB）；1 亿向量数据入库及 10 分区 LOCAL 索引构建在 10h 内完成（导入 11062s，即 3h04m22s；NPU 32 并发建索引 8157s，即 2h15m57s；合计 19219s，即 5h20m19s），并发 32 时 NPU 建索引较 CPU 有明显加速。

分布式方面，SPQ v2 的 1CN+2DN 集群主链路可用：CN 建索引可自动下发至全部分片、查询计划为分片 Index Scan 无全表扫描、DML 与 VACUUM 后索引同步正常、扩容重分布与 REINDEX 可用；14 条用例中 13 条通过，1 条段页式失败（详见 [#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)）。

本次共提交 7 张问题单（详见 5.2.2），其中段页式表建索引触发 PANIC（P1）与 NPU 版安装包 create extension 失败为发布阻断项；另 1 张 gs_dump 工具问题（[openGauss-server#8738](https://gitcode.com/opengauss/openGauss-server/issues/8738)）与 gv_index 功能无关，不计入缺陷密度。综合判断：功能主体可用，**建议修复阻断项后再发布**。

## 3.2 约束说明

- `gv_graph` 仅支持 ASTORE / USTORE 表，不支持段页式表（`WITH (segment=on)`）。
- `gv_graph` 索引不支持 `ALTER INDEX SET`。
- `quantization_type` 仅支持 `lvq`、`pq`。
- 查询期 GUC `gv_graph_nprobes` 默认 128；性能数据须固定该值并做热态预热。
- `gv_graph` 仅支持 L2、余弦两种距离度量。
- `gv_graph` 仅支持 `vector` 类型，维度须显式声明且范围 1～4096；halfvec/sparsevec/bit 无对应 opclass。
- NPU 仅加速索引构图，查询路径与 CPU 一致；`npu_device_max_mem` 低于整图模式下限（512MB）时回退 CPU（建议 ≥1GB，或 `subgraph_count=64`）。
- 数据库运行用户需加入 NPU 设备用户组，否则无法使用 NPU 设备。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 新需求质量评价

| 评估项 | 结论 | 说明 |
| ------ | ---- | ---- |
| 功能完整度 | 基本符合 | 建索引/检索/召回/DML/分区/分布式主链路可用；UStore DML 与 ALTER INDEX 未适配 |
| 参数校验 | 部分缺失 | 数值型与枚举型参数校验完整；quantization_type 无白名单 |
| 异常健壮性 | 部分不达标 | 段页式输入直接 PANIC；NPU 资源不足回退 CPU（日志记录） |
| 性能收益 | 符合预期（构图） | 1 亿向量入库（11062s）+ NPU 建索引（8157s）合计 5h20m19s，10h 内完成；召回符合预期；查询侧与 CPU 一致 |
| 资料完备性 | 不达标 | 段页式不支持未说明；CPU/NPU 完整流程、设备组权限缺失 |
| 易用性 | 一般 | 分布式 NPU 需特殊写法 |

## 4.2 产品功能属性测试结论

| 功能项 | 用例 | 结果 | 说明 |
| ------ | ---- | ---- | ---- |
| ASTORE 表建 gv_graph 索引 | CPU 套件 | 通过 | 建索引、Index Scan、top-k 正常 |
| 操作符类支持范围 | GV-F-028 | 通过 | L2、余弦索引有效且 top-20 与顺序扫描一致；L1/内积无 gv_graph opclass，建索引明确报错，算子查询退化为 Seq Scan |
| 类型与维度边界 | GV-F-032 | 通过 | 仅 vector 支持；未声明维度、4097 维构建报错；4096 维可用；halfvec/sparsevec/bit 建索引报 opclass 不存在 |
| 导入导出（跨库迁移） | GV-RL-011/012/013 | 通过 | 目标库未装扩展时表与数据可恢复、创建索引报错提示找不到 gv_graph 访问方法；装扩展后索引重建有效且 top10 一致；COPY 数据通道可用、查询退化为顺序扫描 |
| USTORE 表建索引 | CPU 套件 | 通过 | 索引可建、SELECT 可用 |
| USTORE 表 DELETE/UPDATE | GV-F-061 | **失败** | `ERROR: the current index method is not supported, please check`，行未被删除 |
| 构建参数边界（30 次建索引） | CPU 套件 | 部分通过 | 8/256、1/64、lvq/pq、vamana 等合法边界均可建成；数值/枚举/布尔/storage_type 越界正确拒绝；quantization_type 非法值被接受 |
| 段页式表建索引 | GV-D-012 | **失败** | 建索引未报错，checkpoint 触发 PANIC（[#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)） |
| ALTER INDEX SET | CPU 套件 | **失败** | 执行成功但参数不生效（问题单 [#8711](https://gitcode.com/opengauss/openGauss-server/issues/8711)） |
| NPU on/off 一致性 | GV-P-053 / GV-N-003 | 通过 | top-10 一致，召回 10/10 |

## 4.3 产品质量属性目标(DFX)测试结论

### 4.3.1 性能测试结论

**NPU：LAION 100M×768，10 分区 LOCAL 索引**

热态结果（nprobes=128，64 并发、60s、k=10、每档 3 轮取热态）：

| 场景 | num_parallels | 导入数据的时间 | 建索引耗时 | QPS（并发64，热态） | recall@10 | 串行 p50 | p95 | p99 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| NPU | 64 | 11062s（3h04m22s） | 7661s（2h07m41s） | 164.34–165.05 | 0.9640 | 0.1149s | 0.1422s | 0.1496s |
| CPU | 64 | 11062s（3h04m22s） | 7836s（2h10m36s） | 158.81–166.25 | 0.9600 | 0.1180s | 0.1382s | 0.1453s |
| NPU | 32 | 11062s（3h04m22s） | 8157s（2h15m57s） | 141.99–143.56 | 0.9631 | 0.1407s | 0.1738s | 0.1838s |
| CPU | 32 | 11062s（3h04m22s） | 11649s（3h14m09s） | 156.75–160.28 | 0.9605 | 0.1167s | 0.1362s | 0.1435s |

结论：
1. 并发 32 时 NPU 构建确有加速：建索引 8157s（2h15m57s）vs CPU 11649s（3h14m09s），耗时下降约 30%；
2. 1 亿向量数据入库（11062s，3h04m22s）及索引构建（NPU 32 并发 8157s，2h15m57s）合计 19219s（5h20m19s），在 10h 内完成（见 [org-issue#1412](https://gitcode.com/opengauss/org-issue/issues/1412)），余量 4h39m41s。

### 4.3.2 可靠性测试结论

- **持久性**：DROP INDEX、ASTORE 表 DELETE、CN/DN 重启后索引与数据均一致。
- **并发**：分布式 3 会话 × 20 次、NPU 5 会话 × 200 次并发查询，无 error/timeout/OOM。

### 4.3.3 安全&隐私保护测试结论

本特性未新增网络面与权限模型。数据库运行用户须加入 NPU 设备用户组（如 `HwHiAiUser`）并重启实例，否则无法使用 NPU；该要求未在文档中说明（7370）。`npu_device_mask` 按数据库用户权限模型管理。

### 4.3.4 可服务性测试结论

- NPU 组件不支持时明确报错并给出 `HINT: Install an NPU-enabled component or use prune_alg=vamana.`。
- `npu_device_max_mem` 不足时回退 CPU，日志记录 `Falling back to CPU build`，开发确认为预期行为。

### 4.3.5 生命周期管理测试结论

- CREATE / DROP / REINDEX / 扩容重分布后 REINDEX 均可用。
- ALTER INDEX SET 执行成功但参数不生效（[#8711](https://gitcode.com/opengauss/openGauss-server/issues/8711)）。
- 分布式扩容至 8 分片后 top-10 正常。

### 4.3.6 韧性测试结论

- 段页式 + gv_graph 触发 PANIC 且不可自愈，见 [#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)。
- UStore DML 报错为事务级失败，不损坏索引（[#8732](https://gitcode.com/opengauss/openGauss-server/issues/8732)）。

### 4.3.7 兼容性测试结论

| 兼容维度 | 结论 |
| ---- | ---- |
| 表存储格式 | ASTORE、USTORE 可建索引；段页式不支持 |
| 分区表 | 10 分区 LOCAL 索引构建与查询正常 |
| 分布式 | SPQ v2 1CN+2DN：建索引下发、查询下推、DML 同步、扩容均通过 |
| NPU 组件 | CPU 版组件无 npu_knn（报错清晰）；NPU 版组件可用 |
| 其他索引 | gv_graph 专属参数（如 `nprobes`、`enable_npu`）只对 gv_graph 索引生效，其他索引会拒绝，不会相互干扰 |

向量类型、维度与距离算子的支持范围见 4.2。

### 4.3.8 升级测试结论

不涉及。gv_index 为 8.0.0-RC1 新增扩展，之前版本无存量 gv_graph 索引，不存在升级/回退兼容场景。

## 4.4 资料测试结论

对照官方文档《[gv_graph](https://docs.opengauss.org/zh/docs/latest/datavec/gv_graph.html)》与《[向量引擎参数](https://docs.opengauss.org/zh/docs/latest/database_reference/datavec_vector_engine_parameters.html)》，资料存在以下缺失或与实现不一致：

1. 《[gv_graph](https://docs.opengauss.org/zh/docs/latest/datavec/gv_graph.html)》文档仅声明支持 ASTORE、USTORE，未提醒段页式表建索引会触发 PANIC，用户易误用（[#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)、[docs#7370](https://gitcode.com/opengauss/docs/issues/7370)）。
2. 缺少 CPU/NPU 两种组件的完整使用流程：CANN 环境准备、数据库用户加入 NPU 设备组并重启实例、`enable_npu`/`npu_device_mask`/`npu_device_max_mem` 的配置步骤与排障方法（docs#7370）。
3. 未说明 NPU 加速 gv_index 依赖环境预装 CANN toolkit，用户按文档部署后无法启用 NPU 通路（[docs#7378](https://gitcode.com/opengauss/docs/issues/7378)）。

# 5 测试对象质量评估

## 5.1 覆盖率分析

| 覆盖维度 | 用例范围 | 用例数 | 覆盖说明 |
| -------- | -------- | ------ | -------- |
| CPU 功能套件（含参数边界） | Case0001–Case0045、Case0061–Case0063（不含 Case0033） | 45 | 建索引/检索/召回、8 参数合法与越界、ALTER/DROP/REINDEX、AStore/UStore、分区、跨库导入导出（gs_dump / COPY） |
| UStore DML 专项 | GV-F-061（Case0046） | 1 | UStore 表 DELETE/UPDATE 向量列 |
| 分布式套件 | GV-D-001～014（Case0047–Case0060） | 14 | 建索引落地、下推、全局 top-k、DML、回滚、VACUUM、NPU 构建、并发、NPU 不可用、段页式、扩容、参数语义 |
| NPU 套件 | GV-N-001/003/005/006、GV-P-007/022/044/048/051/052/053、GV-PF-015 | 12 | NPU 通路、一致性、掩码、显存上限与边界、组合参数；GV-PF-015 为 LAION 100M×768 端到端 |
| **合计（条次）** | | **72** | 去重后唯一用例 69：GV-P-007、GV-P-022、GV-PF-015 在 CPU 与 NPU 套件各执行一次，重复 3 条 |

依赖 NPU/1 亿行数据的 CPU 用例在 NPU/基准环境执行；GV-D-011 原为 N/A，已补测通过。

## 5.2 缺陷统计和分析

### 5.2.1 缺陷统计

统计口径：仅统计已在 GitCode 提交的问题单。

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 7 | 2 | 3 | 2 | 0 |
| 百分比 | 100% | 29% | 43% | 29% | 0% |

另：gs_dump 工具问题已提单 [openGauss-server#8738](https://gitcode.com/opengauss/openGauss-server/issues/8738)，不属于 gv_index 功能缺陷，不计入上表与缺陷密度。

### 5.2.2 缺陷列表

| 序号 | 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| ---- | -------- | -------- | -------- | -------- |
| 1 | [openGauss-server#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724) | gv_graph 不支持段页式表但未做代码拦截；建索引成功，checkpoint 时 `PANIC: SegmentCheck failed`（bufmgr.cpp:6794），重启后复现，需重建实例；其他表类型需同步排查 | 严重 | 已提单，待修复验证 |
| 2 | [openGauss-server#8687](https://gitcode.com/opengauss/openGauss-server/issues/8687) | 使用 NPU 版 gaussvector 编译安装包安装后，登录数据库执行 `create extension gv_index` 报错，NPU 环境无法部署 | 严重 | 已提单，待修复验证 |
| 3 | [openGauss-server#8711](https://gitcode.com/opengauss/openGauss-server/issues/8711) | gv_graph 索引可执行 `ALTER INDEX SET` 且不生效，预期应明确报“不支持” | 主要 | 已提单，待修复验证 |
| 4 | [openGauss-server#8707](https://gitcode.com/opengauss/openGauss-server/issues/8707) | `quantization_type` 无非法值校验：`fp32`、`abc` 建索引成功并静默按 lvq 处理，`reloptions` 仍记录原值 | 主要 | 已提单，待修复验证 |
| 5 | [docs#7370](https://gitcode.com/opengauss/docs/issues/7370) | 资料缺失：未补充 CPU/NPU 完整使用流程；未提醒数据库用户需加入 NPU 设备用户组 | 次要 | 已提单，待补充 |
| 6 | [openGauss-server#8732](https://gitcode.com/opengauss/openGauss-server/issues/8732) | UStore 表建 gv_graph 索引后 DML 异常：`DELETE`/`UPDATE` 向量列报 `the current index method is not supported, please check`；另一表现为 DELETE 正常执行但重启后索引仍能检索到已删除向量 | 主要 | 已提单，待修复验证 |
| 7 | [docs#7378](https://gitcode.com/opengauss/docs/issues/7378) | 资料缺失：未说明 NPU 加速 gv_index 依赖环境预装 CANN toolkit，用户按文档部署后无法启用 NPU 通路 | 次要 | 已提单，待补充 |
| 8 | [openGauss-server#8738](https://gitcode.com/opengauss/openGauss-server/issues/8738) | gs_dump 导出的索引访问方法 DDL 缺 `TYPE INDEX`，回放报 `syntax error at or near "HANDLER"`；加 `--include-extensions` 后数据与索引均可正常恢复 | 次要 | 已提单（gs_dump 工具问题，不计入 gv_index 缺陷密度） |

### 5.2.3 缺陷分析

- **输入校验缺失为主**：[#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)、[#8711](https://gitcode.com/opengauss/openGauss-server/issues/8711)、[#8707](https://gitcode.com/opengauss/openGauss-server/issues/8707) 均为“能力不支持但入口未拒绝”，分别导致崩溃、静默无效、静默降级；建议在 `gv_graph` 入口统一补齐存储格式、参数枚举与 DDL 支持矩阵校验。
- **UStore 适配不完整**：`index_delete`/`index_update` 未适配，且删除标记未在索引侧生效（重启后仍可检索到已删除向量），见 [#8732](https://gitcode.com/opengauss/openGauss-server/issues/8732)。
- **资料问题集中在部署**：CPU/NPU 双组件、CANN toolkit 依赖、设备组权限三项缺失，都会直接导致用户“照文档做却失败”。

# 6 测试过程评估

## 6.1 测试策略回顾

| 编号 | 特性 | 验证策略 | 是否按照测试策略执行 |
| ---- | ---- | -------- | -------------------- |
| 1 | 基础建索引与检索 | 小规模可区分数据集建索引，对比暴力距离计算校验召回与计划 | YES |
| 2 | 构建参数 | 每个参数覆盖合法边界、越界、非法字符串、0/负数，共 30 次建索引 | YES |
| 3 | 数据维护 | INSERT/COPY/DELETE/UPDATE/事务回滚/VACUUM 后校验数据与索引一致性 | YES |
| 4 | UStore 适配 | 隔离表对比有无 gv_graph 索引下 DML 行为 | YES |
| 5 | NPU 通路 | AICore/HBM 采样 + 日志初始化 + 回退计数 + on/off 一致性 | YES |
| 6 | NPU 参数 | mask、显存上限、非法/极小值、组合参数，逐项构造 | YES |
| 7 | 分布式 | SPQ v2 三实例部署，覆盖建索引下发、下推、DML、NPU、扩容、异常分支 | YES |
| 8 | 性能 | VectorDBBench，固定参数与并发档位，预热取热态，做 nprobes 与 NPU/CPU 对照 | YES |
| 9 | 资料 | 对照官方文档逐项核对参数、支持范围与流程 | YES |
| 10 | 升级 | 跨版本升级与旧索引兼容 | 不涉及（8.0.0-RC1 新增特性，无存量索引） |
| 11 | 导入导出 | gs_dump 全量迁移到装/未装扩展的目标库、COPY 数据通道迁移，对比数据与 top-k | YES |

## 6.2 测试设计评估

- 参数边界用例按“文档取值范围 × 合法边界值 / 越界值”构造，可有效暴露“校验遗漏”类问题；建议后续把“能力不支持矩阵”（如存储格式 × DDL 类型）固化为独立用例集。
- 性能用例需预热取热态并固定 nprobes，已固化为前置条件。
- 分布式用例基于单机多实例部署，缺少真实多机与备 DN；主备 switchover 已在 CPU 主备环境验证，分布式环境未重复执行。

## 6.3 测试执行评估

### 6.3.1 测试执行统计数据

| 版本名称 | 工作量投入(人天) | 测试用例数（唯一） | 用例执行数 | 发现缺陷数 | 代码量（k） | 缺陷密度 |
| -------- | ---------------- | ---------- | ---------- | ---------- | ---------- | -------- |
| openGauss 8.0.0-RC1（CPU 版 + NPU 版 + SPQ 分布式） | 10 | 69 | 69 | 7 + 1（[#8738](https://gitcode.com/opengauss/openGauss-server/issues/8738)，不计入） | 4.5 | 1.6 |

> 工作量：2 周 × 5 工作日/周 = 10 人天。
>
> 代码量：`contrib/gv_index` 源码 4467 行（4.5 KLOC，含 SQL 与构建脚本，排除回归用例）；缺陷密度 = 7 / 4.5 ≈ 1.6。

### 6.3.2 测试用例执行结果统计数据

| 计划测试用例数 | 实际测试的用例数 | Passed | Failed | Blocked | Unavailable | 执行率 | 执行通过率 |
| -------------- | ---------------- | ------ | ------ | ------- | ----------- | ------ | ---------- |
| 69 | 69 | 64 | 5 | 0 | 0 | 100% | 92.8% |

> Case0038（磁盘写满建索引）开发确认不修改，不计入统计。

失败 5 条：Case0013/0022/0023（[#8707](https://gitcode.com/opengauss/openGauss-server/issues/8707)）、GV-F-061（[#8732](https://gitcode.com/opengauss/openGauss-server/issues/8732)）、GV-D-012（段页式 PANIC，[#8724](https://gitcode.com/opengauss/openGauss-server/issues/8724)）。套件覆盖范围见 5.1。

# 7 附件

## 7.1 附件1：特性相关PR

1、源代码 PR：

- [openGauss-server#10061](https://gitcode.com/opengauss/openGauss-server/pull/10061)
- [openGauss-server#10007](https://gitcode.com/opengauss/openGauss-server/pull/10007)
- [openGauss-server#9618](https://gitcode.com/opengauss/openGauss-server/pull/9618)
- 资料：[openGauss-docs#8810](https://gitcode.com/opengauss/docs/pull/8810)

2、测试设计：

[gv_index 支持 NPU 加速测试设计（TestMind）](https://devcloud.cn-east-3.huaweicloud.com/testmind/project/03669bfd256c444bbfda6d7fb8b83bb2/testmind/mindmap?mindId=8417845612644139bd6830ec448784d0)

3、测试用例：

openGauss_8.0.0RC1 -> 向量数据库 -> gv_index支持npu加速
