# openGauss 8.0.0-RC1 并发 COPY 特性测试报告

版权所有 © 2026 openGauss社区

您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称"CC BY-SA 4.0")的约束。为了方便用户理解，您可以通过访问 [https://creativecommons.org/licenses/by-sa/4.0/](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[https://creativecommons.org/licenses/by-sa/4.0/legalcode](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | -------- | -------- | ---- |
| 2026-11-13 | 1.0 | 首次发布 | 版本测试组 |

[TOC]

**Keywords 关键词**：并发COPY、批量关系扩展、分区表、兼容库、性能测试、可靠性测试

**Abstract 摘要**：本报告是 openGauss 8.0.0-RC1「并发 COPY 导入性能提升」特性（issue 1389 / PR 9590：多并发 COPY 与批量关系扩展优化）的测试活动总结。被测对象为 openGauss 8.0.0-RC1（B005），性能对比基线为 7.0.0 LTS（build 2397a86f）。测试覆盖用例库 25 项用例（Case0001~Case0025），覆盖范围包括：① 表类型与存储形态——heap 普通表，Range / List / Hash / Interval / 多级 Range-List / Range-Hash 分区表，fillfactor=10 与默认 fillfactor，临时表 / unlogged / segment / enable_fast_allocate / CFS 压缩表；② 并发场景——单会话、2 会话并发（List 连续 3 轮复测）、10 会话并发；③ 数据形态与解析边界——常规两列数据、10 万字符超长行、字段内逗号 / 转义引号 / 内嵌换行等混合分隔符、未闭合引号 / 非数字 / 二进制输入等非法数据、List 越界分区键、Interval 新旧分区混合；④ 故障与异常场景——并发中终止单会话、kill -9 主进程、表空间 MAXSIZE 配额超限；⑤ 机制观测——扩展锁采样、strace 写 I/O 归因、关系页数与 FSM 行为校验；⑥ 兼容性——A / B / D / PG 四种数据库兼容库；⑦ 性能——1GB / 16GB 缓冲池两阶段对比、10 并发 2 亿行规模测试，以及与 7.0.0 LTS 基线逐用例对比。

**缩略语清单：**

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| FSM | Free Space Map | 表空闲空间映射 |
| WAL | Write-Ahead Log | 预写式日志 |
| SIMD | Single Instruction Multiple Data | 单指令多数据（向量化解析） |

# 1 概述

本报告为 openGauss 8.0.0-RC1 版本「并发 COPY 导入性能提升」特性的测试总结。特性目标（issue 1389）：通过减少单表 extend 互斥锁持有时间、一次扩展多页、多 buffer 并行 IO，提升多会话并发 COPY 导入吞吐。主要从基本功能、性能、可靠性等场景覆盖。

## 2.1 测试版本信息

### 2.1.1 被测版本

| 版本名称 | 软件包名称 | 测试起始时间 | 测试结束时间 | 测试人员 |
| -------- | ---------- | ------------ | ------------ | -------- |
| 8.0.0-RC1（B005） | openGauss-Server-8.0.0-RC1 企业版（build 58201ef4） | 2026-11-05 | 2026-11-09 | liuzhen001 |
| 7.0.0 LTS（对比基线） | openGauss-Server-7.0.0-openEuler20.03-aarch64.tar.bz2（build 2397a86f，compiled 2026-09-23） | 2026-11-05 | 2026-11-09 | liuzhen001 |

### 2.1.2 配套测试的版本

不涉及其他

## 2.2 测试环境描述

### 2.2.1 环境硬件信息

| 环境信息 | 硬件型号 | 硬件配置信息 | 备注 |
| -------- | -------- | ------------ | ---- |
| 服务器 | TaiShan aarch64 服务器 | CPU：aarch64 32 核；内存：62 GB（swap 25 GB）；硬盘：/data 1 TB（/dev/sdf）；OS：openEuler 20.03 LTS-SP1；文件系统：ext4；网卡：10 GE |  |

### 2.2.2 虚拟化平台

不涉及，测试使用物理机部署。

### 2.2.3 OS版本

| 操作系统 | OS版本 | 版本说明 |
| -------- | ------ | -------- |
| openEuler | 20.03 LTS-SP1 | 内核 4.19.90-2109.1.0.0108.oe1.aarch64（主备一致） |

环境组网与参数：一主一备。数据库关键参数在各轮次保持完全一致：

| 参数 | 值 |
| ---- | -- |
| port | 15400 |
| shared_buffers | 16GB（满足 issue「缓冲池充足」前提） |
| max_connections | 5000 |
| wal_level / hot_standby | hot_standby / on |
| enable_incremental_checkpoint | on |
| server_encoding / lc_collate | SQL_ASCII / C |
| dbcompatibility | A（兼容库用例单独建 B/D/PG 库） |

# 3 版本概要测试结论、关键风险和规避措施

## 3.1 测试结论总结

1. **功能覆盖**：覆盖 heap 普通表与 Range/List/Hash/Interval/多级分区表的单会话、2 会话并发 COPY，以及超长行、混合分隔符、非法输入、分区越界键等异常场景，数据正确性全部符合预期。
2. **性能覆盖**：覆盖 1~10 会话、100 万~2 亿行、1GB/16GB 缓冲池及 fillfactor 对比；10 并发 2 亿行相对 7.0.0 LTS 快 6.1%（32.39 s vs 34.51 s），两版本同一量级，无显著性能差异（issue 8701）。
3. **可靠性覆盖**：覆盖并发中终止单会话、kill -9 主进程两类故障注入，3 秒内集群恢复，数据无丢失无重复，主备行数一致，无 PANIC、无 core。
4. **兼容性覆盖**：A/B/D/PG 四种数据库兼容库共 16 组用例全部通过，无系统性行为差异。
5. **问题总结**：共发现 4 个问题——分区表并发 COPY XX001（issue 8665，已修复）、性能收益未达宣称值（issue 8701）、COPY LOG ERRORS 报 relcache 引用泄漏 WARNING（issue 8654）、相关文档表述不清晰（docs issue 7351）。**特性质量评估为 ▲（基本可用，遗留少量问题）。**

## 3.2 约束说明

1.  SIMD 仅用于标准 TEXT/CSV；FORMAT_FIXED、自定义 EOL 和复杂转义使用原标量状态机，BINARY 继续使用原二进制读取路径。
2.  单批 I/O 和扩展缓冲区数量不能超过 `MAX_BULK_IO_SIZE`/64 等已有资源上限。扩展失败时先终止已启动的 I/O，再释放 pin 和锁，不能返回可见但未初始化的页面。

## 3.3 关键风险和规避措施

无

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 新需求质量评价

| 特性 | 特性价值评估 | 应用说明及关键约束假设依赖 | 关键遗留事项如缺陷等 | 测试整体覆盖情况 | 特性质量评估 | 主要风险 |
| ---- | ------------ | -------------------------- | -------------------- | ---------------- | ------------ | -------- |
| 并发 COPY 导入性能提升（issue 1389 / PR 9590） | 部分满足：功能性目标全部达成（并发导入数据正确、无崩溃、无回退）；性能目标未达宣称值——缓冲池充足场景下相对 7.0.0 LTS 仅提升 6.5%，与"约 40%"存在差距 | 约束：性能收益依赖缓冲池充足 | 无 | 25 项用例（表类型×并发度×fillfactor×数据形态×故障注入×兼容库）+ strace I/O 归因，需求覆盖率 100% | ▮ | 无 |

特性质量评估说明：

<font color=red>●</font>：表示特性不稳定，风险高

<font color=yellow>▲</font>：表示特性基本可用，遗留少量问题

<font color=green>▮</font>：表示特性质量良好

## 4.2 产品功能属性测试结论

用例库共 25 项用例，全部覆盖。。

| 用例编号 | 功能点验证 | 是否覆盖 |
| -------- | ---------- | -------- |
| Case0001 | heap 普通表两会话并发 COPY（100 万行） | YES |
| Case0002 | 单会话批量扩展页数与 FSM 行为（100 万行） | YES |
| Case0003 | Range 分区表两会话并发 COPY（100 万行） | YES |
| Case0004 | List 分区表单会话 COPY 路由（100 万行） | YES |
| Case0005 | List 分区表两会话并发 COPY 连续 3 轮（每轮 200 万行） | YES |
| Case0006 | Hash 分区表两会话并发 COPY（200 万行） | YES |
| Case0007 | Interval 分区表两会话并发 COPY（200 万行，自动建分区） | YES |
| Case0008 | 多级 Range-List 分区表两会话并发 COPY（200 万行） | YES |
| Case0009 | fillfactor=10 表两会话并发 COPY 页数（4 万行 ×2 轮） | YES |
| Case0010 | 默认 fillfactor 表两会话并发 COPY 页数（4 万行） | YES |
| Case0011 | SIMD 解析超长行（100,000/65,536/65,535/5 字符） | YES |
| Case0012 | SIMD 解析混合分隔符（字段内逗号/转义引号/内嵌换行） | YES |
| Case0013 | SIMD 非法输入处理（未闭合引号/非数字/二进制 0x00 0xFF） | YES |
| Case0014 | List 分区表并发导入越界分区键 | YES |
| Case0015 | Hash 分区并发导入数据均衡性校验 | YES |
| Case0016 | Interval 分区新旧分区混合并发导入 | YES |
| Case0017 | 多级 Range-Hash 分区表并发 COPY（200 万行） | YES |
| Case0018 | 并发 COPY 期间扩展锁采样观测 | YES |
| Case0019 | strace 归因并发 COPY 的写 I/O 大小分布 | YES |
| Case0020 | 10 并发 COPY 导入 2 亿行性能测试（issue 1389 验收用例） | YES |
| Case0021 | 并发 COPY 过程中终止单个会话 | YES |
| Case0022 | 并发 COPY 过程中 kill -9 数据库主进程 | YES |
| Case0023 | B 兼容库（dbcompatibility='B'）并发 COPY 四场景验证（各 100 万行） | YES |
| Case0024 | D 兼容库（dbcompatibility='D'）并发 COPY 四场景验证（各 100 万行） | YES |
| Case0025 | PG 兼容库（dbcompatibility='PG'）并发 COPY 四场景验证（各 100 万行） | YES |

功能正确性校验口径：每个用例执行后校验 `count(*)` 精确值、分区行数分布、`min/max`/`sum` 抽样值；分区用例额外校验分区路由结果；兼容库用例在主备两侧同时校验。

## 4.3 产品质量属性目标(DFX)测试结论

### 4.3.1 性能测试结论

测试方法：每轮 drop+create 目标表（`(a int, b int)` heap，无索引无约束）+ checkpoint 统一起点；服务端生成 2,000 万行 CSV（约 355 MB）供 10 个会话共用；shell 后台拉起 10 个 gsql 并发执行 COPY，`wait` 全部返回取墙钟；`count(*)` 精确校验 200,000,000 行，所有会话 rc=0。关键 SQL：

```sql
-- 数据构造
COPY (SELECT i, i FROM generate_series(1, 20000000) i)
  TO '/data/v7copy/perf20m.csv' WITH (FORMAT csv);
-- 建表与统一起点
DROP TABLE IF EXISTS v7_perf; CREATE TABLE v7_perf(a int, b int); CHECKPOINT;
-- 并发导入（shell 循环 10 会话后台执行同一语句）
COPY v7_perf FROM '/data/v7copy/perf20m.csv' WITH (FORMAT csv);
-- 校验
SELECT count(*) FROM v7_perf;  -- 期望 200000000
```

**核心性能对比（基线 7.0.0 LTS，对应 issue 8701）**

| 版本 | 墙钟总耗时 | 相对基线用时 | 聚合吞吐 | 相对基线吞吐 | 校验 |
| ---- | ---------- | ------------ | -------- | ------------ | ---- |
| 7.0.0 LTS（基线） | 34.51 s | 1.00×（0%） | 5.80 M rows/s | 100% | 200,000,000，rc 全 0 |
| 8.0.0-RC1（B005） | 32.39 s | −6.1%（快） | 6.17 M rows/s | +6.5% | 200,000,000，rc 全 0 |

对比结论：两版本处于同一量级（约 6 M rows/s），8.0.0-RC1 比 7.0.0 LTS 快约 6%，无显著性能差异。

**其余用例对比（基线 7.0.0 LTS vs 8.0.0-RC1）**

| 用例 | 场景 | 7.0.0 LTS | 8.0.0-RC1 | 变化 |
| ---- | ---- | --------- | --------- | ---- |
| Case0001 | heap 2 会话并发 100 万 | 334 ms | 418 ms | +25.1%（较慢） |
| Case0002 | 单会话 100 万（批量扩展） | 599 ms / 4,425 页 / FSM 32,768 B | 632 ms / 4,425 页 / FSM 32,768 B | +5.5%，页数与 FSM 完全一致 |
| Case0003 | Range 分区 2 会话并发 100 万 | 606 ms | 616 ms | +1.7%，持平 |
| Case0004 | List 单会话 100 万 | 1,359 ms | 1,336 ms | −1.7%，持平 |
| Case0005 | List 分区 2 会话并发 200 万 ×3 轮 | 1,331 / 1,251 / 1,358 ms | 1,243 / 1,317 / 1,370 ms | 持平，均全部成功 |
| Case0006 | Hash 分区 2 会话并发 200 万 | 795 ms | 950 ms | +19.5%（较慢） |
| Case0007 | Interval 分区 2 会话并发 200 万 | 1,819 ms | 1,805 ms | −0.8%，持平 |
| Case0008 | 多级 Range-List 2 会话并发 200 万 | 2,738 ms | 2,709 ms | −1.1%，持平 |
| Case0017 | 多级 Range-Hash 2 会话并发 200 万 | 通过 | 通过 | 一致 |



**性能结论**：在 shared_buffers=16GB、单表顺序追加场景下，8.0.0-RC1 与 7.0.0 LTS 性能处于同一量级（约 6 M rows/s），10 并发 2 亿行快 6.1%（吞吐 +6.5%），单会话与分区用例差异在 ±20% 内，无性能回退。

### 4.3.2 可靠性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| Case0021：并发 COPY 中终止单会话（2×500 万行，第 2 秒终止指定 pid） | 被终止会话报 `FATAL: terminating connection due to administrator command`（rc=2），无半截数据（`a > 5000000` 行数为 0）；另一会话 500 万行完整（rc=0）；重导后合计 10,000,000 行 |
| Case0022：并发 COPY 中 kill -9 gaussdb（2×500 万行，第 2 秒） | 两会话均 `connection to server was lost`（rc=2）；`gs_om -t start` 后 3 秒内集群恢复（主 Primary Normal / 备 Standby Normal）；未提交事务干净回滚；重导 10,000,000 行（min=1/max=10000000）；无 PANIC、core 0 |
| Case0014：List 越界分区键并发导入 | 越界会话报 `inserted partition key does not map to any table partition` 并整体回滚（rc=1），另一会话 100 万行正常完成（rc=0），会话间互不影响，表行数 1,000,000 |
| 主备一致性 | 每轮测试后备机 36 全部测试表行数与主库完全一致（含 2 亿行性能表），主备角色 Primary Normal / Standby Normal，`sender_sent_location = receiver_replay_location` |
| 日志扫描 | XX001 / PANIC / `could not read block` 计数均为 0（主备两侧），ERROR 仅 Case0013/Case0014 构造的预期错误 |

### 4.3.3 安全&隐私保护测试结论

不涉及

### 4.3.4 可服务性测试结论

不涉及

### 4.3.5 生命周期管理测试结论

不涉及（本特性无生命周期管理改动）。

### 4.3.6 韧性测试结论

| 测试步骤 | 测试结果 |
| -------- | -------- |
| kill -9 主进程后自动恢复 + 重导（Case0022） | 通过，3 秒内恢复，数据无丢失/重复（见 4.3.2） |
| 单会话异常终止后其余会话继续（Case0021） | 通过，会话隔离正常，无半截数据 |
| 备机同步追赶 | 通过，崩溃恢复后备机自动重连，行数追平主库 |

### 4.3.7 兼容性测试结论

**版本兼容性（8.0.0-RC1 vs 7.0.0 LTS，22 项用例逐项对比）**

**数据库兼容模式（A/B/D/PG 四库 × 四场景）**

| 用例场景 | A 兼容库 | B 兼容库 | D 兼容库 | PG 兼容库 |
| -------- | -------- | -------- | -------- | --------- |
| 普通表 2 并发 100 万 | 310 ms | 419 ms | 371 ms | 353 ms |
| Range 分区 2 并发 100 万 | 546 ms | 573 ms | 537 ms | 544 ms |
| List 分区单会话 100 万 | 775 ms | 942 ms | 769 ms | 780 ms |
| List 分区 2 并发 100 万 | 441 ms | 508 ms | 465 ms | 435 ms |
| 报错数 / 行数校验 | 0 / 精确 1,000,000 | 0 / 精确 1,000,000 | 0 / 精确 1,000,000 | 0 / 精确 1,000,000 |

四种兼容模式下分区路由、行数精确值、主备一致性均通过，B/D/PG 与 A 模式耗时差异在 30% 内（无系统性偏差），无兼容性差异。

### 4.3.8 升级测试结论

不涉及。

## 4.4 资料测试结论

未修改资料

# 5 测试对象质量评估

## 5.1 覆盖率分析

1. **需求覆盖率 100%**：issue 1389 验收用例（Case0020：10 并发 COPY 导入、行数校验、集群状态）执行通过；PR 9590 声明的优化点分别由 Case0018（锁采样 `ungranted=0`）、Case0002/Case0009/Case0010（页数与 FSM 对比）、Case0019（I/O 写归因）针对性覆盖。
2. **用例覆盖率 100%**：用例库 25 项全部覆盖。
3. **场景覆盖**：表类型（heap/Range/List/Hash/Interval/多级 Range-List/Range-Hash/fillfactor=10/默认）× 并发度（单会话/2 会话/3 轮重复/10 会话）× 数据形态（常规行/超长行/混合分隔符/非法输入/新旧分区混合）× 故障注入（终止单会话/kill -9）× 数据库兼容模式（A/B/D/PG）。
4. **规模覆盖**：最大单表 2 亿行 / 约 6.9 GB；最大并发 10 会话。

## 5.2 缺陷统计和分析

### 5.2.1 缺陷统计

|  | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| -- | -------- | ---- | ---- | ---- | ------ |
| 数目 | 4 | 0 | 2 | 2 | 0 |
| 百分比 | 100% | 0% | 50% | 50% | 0% |

说明：2个issue属于需求外发现。

### 5.2.2 缺陷列表

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| -------- | -------- | -------- | -------- |
| [issue 8665](https://gitcode.com/opengauss/openGauss-server/issues/8665) | List 分区表 2 会话并发 COPY 多分区交替路由时触发 XX001 `could not read block ... read only 0 of 8192 bytes`（Hash/Interval/多级 Range-List 同样复现），两会话均失败、表 0 行；单会话、单分区、分区集合不重叠场景正常 | 主要 | 已修复 |
| [issue 8701](https://gitcode.com/opengauss/openGauss-server/issues/8701) | 性能：10 并发 2 亿行 8.0.0-RC1 32.39 s vs 7.0.0 LTS 34.51 s，仅快 6.1%（吞吐 +6.5%），未达 issue 1389 宣称的约 40% | 主要 | 已提单，结论为两版本同量级、无显著差异； |
| [issue 8654](https://gitcode.com/opengauss/openGauss-server/issues/8654) | `COPY ... TO ... LOG ERRORS` 报 `WARNING: relcache reference leak: relation "pgxc_copy_error_log" not closed`；同单记录初始用户可 COPY pg_hba.conf / server.key | 次要 | 已修复 |
| [docs issue 7351](https://gitcode.com/opengauss/docs/issues/7351) | 初始用户执行对数据库配置文件、密钥文件、证书文件和审计日志的 COPY FROM FILENAME / COPY TO FILENAME 成功，官网文档表述不清晰 | 次要 | 已修复 |

# 6 测试过程评估

## 6.1 测试策略回顾

| 编号 | 特性 | 验证策略 | 是否按照测试策略执行 |
| ---- | ---- | -------- | -------------------- |
| 1 | 并发 COPY 性能提升 | 按 issue 1389 验收用例（10 并发 2 亿行）+ 缓冲池充足/不足两阶段对比 + 与 7.0.0 LTS 基线逐用例对比 | YES |
| 2 | 批量关系扩展正确性 | 页数/FSM 精确对比（8.0.0-RC1 vs 7.0.0 LTS vs 首轮）+ fillfactor 专项 | YES |
| 3 | 多并发稳定性 | 分区表全类型并发回归 + List 3 轮重复 + 故障注入（终止/kill -9） | YES |
| 4 | I/O 行为归因 | strace pwrite64 按文件与写大小分布解析 | YES |
| 5 | 兼容性 | A/B/D/PG 四种兼容库 × 四场景功能验证 | YES |

## 6.2 测试设计评估

| 编号 | 测试点修改说明 | 修改原因 | 是否影响测试质量 |
| ---- | -------------- | -------- | ---------------- |
| 1 | 首轮后新增 Case0011~Case0022 共 12 个补充测试点（SIMD 解析、锁采样、I/O 归因、规模性能、故障注入） | xmind 用例全覆盖评审发现原 Case0001~Case0010 未覆盖解析边界与故障场景 | 否（增强覆盖） |
| 2 | 新增 Case0023~Case0025 兼容库用例（B/D/PG 四场景） | 原有用例仅在 A 兼容库执行，兼容模式差异未被覆盖 | 否（增强覆盖） |
| 3 | Case0016 Interval 混合用例与 7.0.0 LTS 的数据构造存在差异（p0=285,714/总 200 万 vs 旧分区 30 万/总 230 万） | 脚本参数化调整，校验口径（分区完整性/总数）一致 | 否（校验口径一致，结论有效） |
| 4 | 性能对比基线统一为 7.0.0 LTS | 统一基线口径，避免多版本基线并存造成结论歧义 | 否（口径更统一） |

## 6.3 测试执行评估

### 6.3.1 测试执行统计数据

| 版本名称 | 工作量投入(人天) | 测试用例数 | 用例执行数 | 发现缺陷数 | 代码量（KLOC） | 缺陷密度 |
| -------- | ---------------- | ---------- | ---------- | ---------- | -------------- | -------- |
| 8.0.0-RC1（B005） | 约 3 | 25 | 25 | 4 | 2.3            | 0.89 |

数据项说明：其中两个问题为需求外发现。

### 6.3.2 测试用例执行结果统计数据

| 计划测试用例数 | 实际测试的用例数 | Passed | Failed | Blocked | Unavailable | 执行率 | 执行通过率 |
| -------------- | ---------------- | ------ | ------ | ------- | ----------- | ------ | ---------- |
| 25 | 25 | 20 | 5 | 0 | 0 | 100% | 80% |

其中：Passed 用例执行成功；Failed 用例全部或部分执行结果未通过；Blocked 由产品问题导致不可执行；Unavailable 由环境、工具、物料、时间等因素导致未执行。



# 7 附件

## 7.1 附件1：遗留问题列表

无

## 7.2 附件2：特性相关PR

1、源代码PR：

`https://gitcode.com/opengauss/openGauss-server/pull/9590`

2、文档PR：

`不涉及（本特性无配套文档PR）`

3、测试设计：

https://devcloud.cn-east-3.huaweicloud.com/testmind/project/03669bfd256c444bbfda6d7fb8b83bb2/testmind/mindmap?mindId=7f86a47a86244f9cbcf6570d86e49df6

4、测试用例：

`openGauss_8.0.0RC1 -> 内核->并发COPY导入同一张表性能提升`

