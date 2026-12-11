![avatar](../../images/openGauss.png)

版权所有 © 2026  openGauss社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问[*https://creativecommons.org/licenses/by-sa/4.0/*](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[*https://creativecommons.org/licenses/by-sa/4.0/legalcode*](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | -------- | -------- | ---- |
| 2026.12.04 | v1.0 | 初版：基于唯一键的冗余 DISTINCT 优化特性测试报告 | liuzhen001 |

[TOC]

**Keywords 关键词**：openGauss，SELECT DISTINCT，DISTINCT ON，唯一键，部分索引，GPI，unique_checks，主键晋升

**Abstract 摘要**：本报告总结 openGauss「基于唯一键的冗余 DISTINCT 优化」特性测试。范围覆盖单基表 DISTINCT / DISTINCT ON 在完整可信唯一键上消除去重，以及证明失败时保留去重；同时覆盖 B 模式写入检查收紧和主键晋升存量校验。正式用例 48 条（全部通过，失败 0）。特性质量良好。

**缩略语清单：**

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| DISTINCT | Distinct | 查询去重 |
| GPI | Global Partition Index | 全局分区索引 |
| GUC | Grand Unified Configuration | 数据库配置参数 |

# 1 概述

单基础表查询的 DISTINCT 键覆盖完整可信唯一键时，每个分组最多一行。优化器可以省去普通 DISTINCT 或 DISTINCT ON 的冗余去重，不改 SQL 文本。B 模式只把主键当作证明；A、C、PG、D 还可以使用合格的非空唯一索引、部分唯一索引和有效 GPI。写入侧把 `unique_checks=off` 收紧为：仅 B 模式、非主键唯一索引、表主或超级用户可以跳过检查。B 模式把已有唯一索引晋升为主键时，先重建索引校验存量唯一性，再检查非空。

本报告为该特性测试活动总结。需求来源 [issue #8398](https://gitcode.com/opengauss/openGauss-server/issues/8398)，设计说明书 v1.1（2026-11-25，测试版本版本 8.0.0-RC1 B008，内核 c734d682）。。

# 2 测试版本说明

## 2.1 测试版本信息

### 2.1.1 被测版本

| 版本名称 | 软件包名称 / build | 测试起始时间 | 测试结束时间 | 测试人员 |
| -------- | ------------------ | ------------ | ------------ | -------- |
| openGauss 8.0.0-RC1 | B008               | 2026-12-01 | 2026-12-04 | liuzhen001 |

### 2.1.2 配套测试的版本

| 版本名称 | 配套版本 | 版本说明 |
| -------- | -------- | -------- |
| dolphin | 6.0 | 本集群从 template0 创建的 B 库自带 dolphin，且不能 DROP EXTENSION。本轮每条用例自建的 B 库和 B+Dolphin 库都带该插件，做不出未加载 dolphin 的原生 B |

## 2.2 测试环境描述

### 2.2.1 环境硬件信息

| 环境信息 | 硬件型号 | 硬件配置信息 | 备注 |
| -------- | -------- | ------------ | ---- |
| 企业版三节点 | aarch64 | OS：openEuler 24.03（arm）<br />集群：1 主 2 备 | 主库执行。`pg_is_in_recovery()=f`。夹具建在 schema `bench` |

### 2.2.2 OS版本

| 操作系统 | OS版本 | 版本说明 |
| -------- | ------ | -------- |
| openEuler | 24.03 aarch64 | 与 8.0.0-RC1 arm 安装包平台一致 |

# 3 版本概要测试结论、关键风险和规避措施

## 3.1 测试结论总结

本报告主要测试基于唯一键的冗余 DISTINCT 优化。正式用例 48 条：功能测试 29 条，兼容性测试 10 条，可靠性测试 9 条。48 条全部通过，失败 0 条，执行率 100%，执行通过率 100%。未发现功能缺陷。

命中场景的计划去掉了服务于该 DISTINCT 的 HashAggregate、GroupAggregate 或 Unique，行数与同一投影的 GROUP BY 一致。证明失败的场景保留去重，重复投影被折叠。B 模式非主键唯一索引即使当前数据唯一也不消除。`unique_checks=off` 只允许 B 模式表主或超级用户跳过非主键唯一检查；主键在各模式都继续报 duplicate key。主键晋升在存量重复或 NULL 时失败，失败后索引仍有效。

## 3.2 约束说明

- 只处理当前查询块的普通 DISTINCT 或 DISTINCT ON。查询块里还有聚合、GROUP BY、窗口、集合操作或目标列表 SRF 时保留去重。
- FROM 必须是单张基础表。JOIN、VALUES、函数、普通继承扫描不消除。
- 列上必须有 NOT NULL。`WHERE col IS NOT NULL` 不能代替列约束。可空唯一键、表达式键、延迟唯一约束不作为证明。
- B 模式只用主键，含合格的 local 主键和 GPI 主键。非主键唯一索引不能消除 DISTINCT。
- 部分唯一索引必须证明查询条件蕴含索引谓词。纯参数的 generic 计划不能单凭 `status=$1` 证明 `status=1`。
- 分区 local 键必须带上分区键。单分区唯一不能当成全表唯一。有效 GPI 可以证明跨分区唯一。
- 没有关掉本优化的专用 GUC。`unique_checks` 是写入参数。
- 没有 ORDER BY 时不比较行序。

## 3.3 关键风险和规避措施

无。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 新需求质量评价

| 特性 | 特性价值评估 | 应用说明及关键约束假设依赖 | 关键遗留事项如缺陷等 | 测试整体覆盖情况 | 特性质量评估 | 主要风险 |
| ---- | ------------ | -------------------------- | -------------------- | ---------------- | ------------ | -------- |
| 基于唯一键的冗余 DISTINCT 优化 | 满足：完整可信唯一键上省去冗余去重，结果仍符合 DISTINCT 语义 | 见 3.2。B 模式只信任主键。无专用开关。升级对照不涉及 | 无 | 正式用例 48 条，全部执行并通过 | <font color=green>▮</font> | 无 |

*特性质量评估说明*：

<font color=red>●</font>：表示特性不稳定，风险高

<font color=yellow>▲</font>：表示特性基本可用，遗留少量问题

<font color=green>▮</font>：表示特性质量良好

## 4.2 产品功能属性测试结论

| 功能点验证 | 是否覆盖 | 测试结果摘要 |
| ---------- | -------- | ------------ |
| AR-1 单列/复合主键消除普通 DISTINCT | YES | 通过。计划消除，行数与 GROUP BY 一致 |
| AR-1 非 B 非空唯一索引、INCLUDE、多索引选择 | YES | 通过。只投影 INCLUDE 列时保留去重 |
| AR-1 部分唯一索引谓词蕴含 | YES | 通过。OR 扩围、范围放宽、NULL 语义不蕴含时保留去重 |
| AR-1 有效 GPI 与 local 分区主键 | YES | 通过。GPI 失效或键不完整时保留 |
| AR-1 DISTINCT ON，含隐藏 ON 键 | YES | 通过。ON 键不完整、表达式或可空时保留                        |
| AR-1 必须保留去重的反例 | YES | 通过。可空、缺列、JOIN、聚合、窗口、SRF、security_barrier 均未误消除 |
| AR-1 计划缓存与 DDL 后重规划 | YES | 通过。DROP INDEX / DROP NOT NULL 后同一 PREPARE 改回 HashAggregate |
| AR-2 unique_checks 写入范围 | YES | 通过。主键始终 23505；B 模式 owner/超级用户可在 off 时写入重复非主键。列存重复非主键查询保留 Vector Sonic Hash Aggregate |
| AR-2 权限 | YES | 通过。非 owner、列级 INSERT、SET ROLE 都不能绕过非主键唯一检查 |
| AR-3 B 模式主键晋升 | YES | 通过。重复键或 NULL 晋升失败，索引保持有效；空 GTT 可晋升 |
| A/C/PG/D 与 B+Dolphin | YES | 通过。B 与 Dolphin 的非主键唯一索引保留去重 |

## 4.3 产品质量属性目标(DFX)测试结论

### 4.3.1 性能测试结论

实验在同一源码基线上做配套 ON/OFF。ON 保留内核和 Dolphin 的消除入口，OFF 只去掉这两个入口，数据、主键、索引和统计相同。条件是单 CPU、`query_dop=1`、`shared_buffers=64GB`、强制 SeqScan、热缓存（`shared read` 为 0）。计时用 `EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)` 的服务端 Total runtime，不含规划，也不含把结果传到客户端的时间。

命中时计划从 `HashAggregate → Seq Scan` 变成 `Seq Scan`。24 个正向配置的加速比（OFF 均值 / ON 均值）为 6.654～56.528 倍。千万行一组是 8.791～56.528 倍，耗时减少 88.62%～98.23%。最大的一组是 B 模式、`work_mem=64MB`、主键宽行：OFF 159614.588 ms，ON 2823.625 ms，56.528 倍，耗时减少 98.23%。`work_mem=64MB` 时，命中场景的 ON 侧临时文件为 0。

无键等负向控制两端都保留去重，计划签名一致。ON 相对 OFF 的耗时变化为 −6.62%～−0.31%，不能算作本优化带来的加速。上述倍数只对应这次热缓存、单会话、SeqScan 条件。

### 4.3.2 可靠性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 两会话并发写同一主键 | 通过。一侧成功，一侧唯一冲突（CON-01） |
| 两会话在 unique_checks=off 下写重复非主键 | 通过。两次都成功，之后 DISTINCT 仍保留去重（CON-02） |
| 查询与 DROP INDEX、REINDEX 并发 | 通过。实例未崩溃，结束后查询仍能返回（CON-03、CON-04） |
| query_dop 与列存 DISTINCT | 通过。主键消除、无键保留。计划未进入并行，与当前数据量相符（CON-05～09） |
| 事务回滚、VACUUM 后计划 | 通过。ROLLBACK 后连接可继续；历史重复在 VACUUM/ANALYZE 后仍保留去重（WR-23、WR-24） |

### 4.3.3 安全&隐私保护测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 非 owner 在 unique_checks=off 时写重复非主键 | 通过。仍报 duplicate key（PERM-02、PERM-07、PERM-09、WR-07） |
| 超级用户 off 时写重复主键 | 通过。主键不被该参数跳过（PERM-10） |
| 内部证明函数是否暴露为 SQL | 通过。`check_distinct_redundant_by_unique(integer)` 不存在（OPS-06） |

### 4.3.4 可服务性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| 用 EXPLAIN (COSTS OFF) 区分消除与保留 | 通过。48 条正式用例都按去重节点判定 |
| 重复键 SQLSTATE | 通过。错误为 duplicate key value violates unique constraint（OPS-04） |
| 无特性专用开关 | 通过。pg_settings 中没有新增 DISTINCT 消除参数（OPS-05） |
| unique_checks 描述 | 通过。说明覆盖 B 模式与非主键，context 仍为 user（OPS-08、OPS-10、PR-50） |
| 库级 unique_checks 默认值 | 通过。`ALTER DATABASE SET unique_checks=off` 后，新连接读到 off，`RESET` 后新连接读到 on（WR-22）。同一会话里的 `SHOW` 不会跟着库级默认值变 |

### 4.3.5 生命周期管理测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| pg_dump 备份主键表再恢复后 DISTINCT | 通过。计划消除（OPS-03） |
| 升级 | 不涉及 |

### 4.3.6 韧性测试结论

本需求不新增算子或协议。

### 4.3.7 兼容性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| A 模式主键、非空唯一、部分索引、GPI | 通过 |
| B 模式主键消除，非主键唯一索引、部分索引、非主键 GPI 保留 | 通过。库上带 dolphin 6.0 |
| B+Dolphin 与 B 库行为一致 | 通过（MOD-09～11、OPS-12） |
| C、PG、D 主键 / 非空唯一 / 部分索引 / GPI 消除，无键保留 | 通过（POS-33～35、MOD-06～08、NEG-34） |
| C、PG、D 在 unique_checks=off 时主键和非主键重复都失败 | 通过（WR-04、WR-11、PR-53） |

### 4.3.8 升级测试结论

本需求本次不涉及升级对照。

## 4.4 资料测试结论

| 序号 | 测试章节 | 测试结论 |
| ---- | -------- | -------- |
| 1 | GUC `unique_checks` 说明，覆盖 B 模式与非主键 | 通过。OPS-08、OPS-10、PR-50 读到的描述与设计一致，没有新增 DISTINCT 消除开关 |
| 2 | SQL 参考中的 DISTINCT / DISTINCT ON、部分索引、GPI、B 模式只用主键 | 通过 |
| 3 | 管理员指南：恢复 on 不清理历史重复、晋升主键检查存量 | 通过                                                         |

# 5 测试对象质量评估

## 5.1 覆盖率分析

正式用例 48 条覆盖需求三条，且全部通过。AR-1 覆盖主键、唯一索引、部分索引、GPI、DISTINCT ON、计划缓存和 A/B/C/PG/D。AR-2 覆盖行存、列存、COPY、MERGE、OpFusion 和权限。AR-3 覆盖重复键、NULL、USTORE、GPI、GTT 和并发插入期间的晋升。

## 5.2 缺陷统计和分析

本轮无功能缺陷。资料问题 1 个，记入下表，与 6.3.1 的发现缺陷数一致。

### 5.2.1 缺陷统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 1 | 0 | 0 | 1 | 0 |
| 百分比 | 100% | 0% | 0% | 100% | 0% |

### 5.2.2 缺陷列表

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| -------- | -------- | -------- | -------- |
| [7375](https://gitcode.com/opengauss/docs/issues/7375) | SELECT 语法说明中 DISTINCT ON 存在多余的中括号 | 次要 | 待回归。2026-12-09 B010 已自验通过 |

# 6 测试过程评估

## 6.1 测试策略回顾

| 编号 | 特性 | 验证策略 | 是否按照测试策略执行 |
| ---- | ---- | -------- | -------------------- |
| 1 | AR-1 去重消除 | EXPLAIN 看去重节点，行数与同一投影 GROUP BY 对照 | YES |
| 2 | AR-1 反例 | 可空、缺列、谓词不蕴含、JOIN、聚合必须保留去重 | YES |
| 3 | AR-2 写入 | 按模式、是否主键、是否 owner、执行路径验收 23505 或允许写入 | YES |
| 4 | AR-3 晋升 | 存量重复和 NULL 必须失败，失败后索引仍有效 | YES |
| 5 | 兼容模式 | A/B/C/PG/D 以及 B+Dolphin | YES。B 库带 dolphin，已标明 |
| 6 | 性能对照 | 本轮在同一个数据实例完成 50 个 ON/OFF 配对配置。A 库 45 个配置，原生 B 库 5 个配置。两侧查询结果一致，去重计划均符合预期 | 见 4.3.1 |
| 7 | 升级、重启、崩溃、分布式 | 不在本次用例范围 | 不涉及 |

## 6.2 测试设计评估

## 6.3 测试执行评估

统计口径是 48 条正式用例。本轮（build bb3289db，2026-12-04）48 条全部执行并通过，失败 0 条。上一轮（build 7dabc204，2026-11-26）结论相同。

执行率 = 48 / 48 = 100%。执行通过率 = 48 / 48 = 100%。

### 6.3.1 测试执行统计数据

| 版本名称 | 工作量投入(人天) | 测试用例数 | 用例执行数 | 发现缺陷数 | 代码量（KLOC） | 缺陷密度 |
| -------- | ---------------- | ---------- | ---------- | ---------- | -------------- | -------- |
| openGauss 8.0.0-RC1 build bb3289db | 待补充 | 48 | 48 | 1 | 4k             | NA |

1个资料问题。

### 6.3.2 测试用例执行结果统计数据

|  | 计划测试用例数 | 实际测试的用例数 | Passed | Failed | Blocked | Unavailable | 执行率 | 执行通过率 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 第一轮（2026-11-26，build 7dabc204，2026-12-04 裁成 48 条） | 48 | 48 | 48 | 0 | 0 | 0 | 100% | 100% |
| 第二轮（2026-12-04，build bb3289db，正式用例重跑） | 48 | 48 | 48 | 0 | 0 | 0 | 100% | 100% |

| 模块 | 用例数 | 通过 | 失败 |
| ---- | ------ | ---- | ---- |
| 功能测试 | 29 | 29 | 0 |
| 兼容性测试 | 10 | 10 | 0 |
| 可靠性测试 | 9 | 9 | 0 |

无异常用例。升级对照、重启、崩溃恢复和分布式不涉及。

# 7 附件

## 7.1 附件1：遗留问题列表

| 序号 | 问题单号 | 问题描述 | 分类 | 问题级别 | 问题分析与影响 | 规避措施 |
| ---- | -------- | -------- | ---- | -------- | -------------- | -------- |
| 无 | 无 | 本轮无遗留功能缺陷 | NA | NA | NA | NA |

## 7.2 附件2：特性相关PR

1、源代码PR

​      https://gitcode.com/opengauss/openGauss-server/pull/9578

​      https://gitcode.com/opengauss/openGauss-server/pull/9603 

​      https://gitcode.com/opengauss/openGauss-server/pull/9842

​      https://gitcode.com/opengauss/openGauss-server/pull/9889

​     https://gitcode.com/opengauss/openGauss-server/pull/9943

2、文档PR：

​     https://gitcode.com/opengauss/docs/pull/8802

3、测试设计

​    https://devcloud.cn-east-3.huaweicloud.com/testmind/project/03669bfd256c444bbfda6d7fb8b83bb2/testmind/mindmap?mindId=68673d20c7924856916f19c3bf4c6ceb

4、文本用例

​    openGauss 8.0.0RC1 /内核/RBO功能增强，distinct消除
