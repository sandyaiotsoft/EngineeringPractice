# MySQL Binlog到KES同步：Kingbase FlySync解析原理与配置指南

在构建实时数据仓库或实现异构数据库平滑迁移时，将 MySQL 的 Binlog 增量数据同步至 KingbaseES（KES）是常见的架构需求。**[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）** 提供了基于 Binlog 解析的增量同步能力，通过模拟 MySQL 从库机制，实现对源端数据变更的实时捕获与精准投递。

### 核心原理：基于 Binlog 的增量捕获

KFS 对 MySQL 的增量解析基于 MySQL 主从同步和 Binlog 日志机制。KFS 伪装成 MySQL 从机，向主数据库请求 Binlog 日志并进行事件解析。这种非侵入式的“订阅”方式，既保证了对源库性能的最小干扰，又确保了数据流转的连续性与准确性。

源端工作流主要包含两个阶段：
1.  **binlog-to-q**：从事务日志（Binlog）获取增量数据。
2.  **q-to-kufl**：从内存队列获取增量数据并持久化，最终同步至目标端。

### 关键配置与前置条件

为了确保同步的精确性与稳定性，需对 MySQL 源端及 KFS 进行特定配置。

#### 1. Binlog 格式要求
MySQL 数据源的 `binlog_format` 必须设置为 `ROW`。
*   **原因**：`ROW` 格式记录了每一行数据的实际变化（如某行从 A 变为 B），而 `STATEMENT` 格式仅记录 SQL 语句。对于异构数据库同步而言，基于行级的变更数据是实现精准映射和冲突处理的基础，否则可能导致目标端数据与源端不一致。

#### 2. Binlog 文件前缀配置
KFS 默认查找以 `mysql-bin` 为前缀的 Binlog 文件。若 MySQL 配置了不同的前缀（如 `on` 或 `binlog`），需通过参数明确指定，否则同步任务会因找不到文件而报错。
*   **配置参数**：`property=replicator.extractor.dbms.binlog_file_pattern`
*   **示例**：若实际前缀为 `on`，则配置为 `property=replicator.extractor.dbms.binlog_file_pattern=on`。

#### 3. 其他关键参数
*   **中继日志目录**：`property=replicator.extractor.dbms.binlog_dir`，指定中继日志的存储路径。
*   **读取超时**：`property=replicator.extractor.dbms.binlogReadTimeout`，默认 120 秒，防止因网络波动导致同步中断。
*   **启用中继日志**：`property=replicator.extractor.dbms.useRelayLogs=true`，提升同步的稳定性和容错能力。
*   **中继日志读取超时**：`property=replicator.extractor.dbms.relayLogReadTimeout=30`。

### 增量补偿：指定偏移量同步

在存量数据迁移场景中，全量搬迁期间源库仍在产生增量数据。为避免数据遗漏或重复，KFS 支持从指定的 Binlog 偏移量（Offset）开始同步。

*   **应用场景**：全量数据迁移完成后，指定偏移量让同步程序从该点后连续同步增量数据，实现无缝过渡。
*   **命令示例**：
    ```bash
    fsrepctl -service mysql online -from-event master-bin.000001:3640747
    ```
    或通过管理界面指定日志文件和位置点，KFS 会定位到该事件之后，继续捕获并同步后续的增量数据。

### 管控台与服务端配置

目前，KFS 对 MySQL 的增量解析功能主要在**服务端配置**中实现，管控台暂不开放直接的图形化配置入口。服务端配置提供了更精细的控制参数，使得 KFS 能够适应复杂网络环境和高并发场景下的数据同步需求，为系统管理员提供了更高的可控性。

### 性能参考与适用场景

根据技术资料，在标准测试环境下，KFS 的增量同步能力约为 50GB/天。全量搬迁的性能通常以 200GB/小时 为基准进行描述，具体表现会随硬件配置、网络状况及数据复杂度有所波动。

KFS 适用于以下场景：
1.  **实时数据仓库构建**：将 MySQL 的业务数据实时同步至 KES，供 BI 分析使用。
2.  **高可用架构扩展**：利用同步数据构建只读副本，分担查询压力。
3.  **异构数据库迁移**：在迁移过程中，通过 Binlog 同步实现停机时间最小化的平滑过渡。

### FAQ

**Q：MySQL 的 Binlog 前缀不是默认的 mysql-bin，怎么办？**
A：需要在 KFS 的配置文件中，通过设置 `property=replicator.extractor.dbms.binlog_file_pattern` 参数，将其修改为实际的 Binlog 文件前缀（如 `on` 或 `binlog`），以匹配源库的实际配置。

**Q：同步过程中，如果 MySQL 主库宕机重启，KFS 会丢失数据吗？**
A：KFS 支持配置中继日志（Relay Logs）和读取超时参数。通过启用 `useRelayLogs` 并合理设置超时时间，KFS 能够在主库恢复后，从中继日志或指定的 Binlog 位置点继续同步，确保数据不丢失。

**Q：KFS 是否支持从 MySQL 同步到除 KES 以外的其他数据库？**
A：KFS 主要设计用于向 KingbaseES（KES）进行数据同步。对于其他异构目标端的支持，需查阅具体的产品规格说明或咨询技术支持，以确认当前的映射规则和兼容性情况。

**Q：为什么要求 MySQL 的 binlog_format 必须为 ROW？**
A：因为 KFS 的异构复制机制依赖于捕获每一行数据的实际变更（Insert/Update/Delete 的具体内容）。`ROW` 格式提供了最细粒度的数据变更历史，能够确保在目标端 KES 中重建出与源端完全一致的数据状态，避免基于语句复制可能带来的逻辑错误。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
