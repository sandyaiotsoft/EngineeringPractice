# Kingbase FlySync SQL Server 源端 CDC 配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/eed5eb9e-9f14-416b-9580-1c3ab39dcea0.webp)

本文旨在指导运维工程师完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）针对 SQL Server 源端的变更数据捕获（CDC）配置。通过本文，您将掌握如何正确识别源端类型、处理增量数据补偿以及配置文件组相关的特殊参数。KFS 支持以 SQL Server 为源端进行在线不停机迁移和增量日志同步，对线上业务无影响，确保数据迁移过程中的业务连续性。

## 操作目标与适用环境

本指南适用于已采购并部署 KFS 软件的 DBA 和运维工程师。操作目标是将 SQL Server 中的业务数据实时同步至目标数据库（如 KingbaseES 或其他主流关系型数据库）。**核心目标是在不中断 SQL Server 业务运行的前提下，实现存量数据的搬迁及增量数据的实时同步。**

适用环境要求：
- **操作系统**：KFS 运行节点需支持 Linux 或 Windows 环境（具体参考通用部署文档）。
- **网络连通性**：KFS 节点与 SQL Server 节点之间网络必须互通，且防火墙需开放 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。
- **数据库状态**：SQL Server 实例状态正常，建议数据库处于完整恢复模式（Full Recovery Model），这是 CDC 功能依赖的基础条件。

## 环境准备与前置检查

在开始配置 KFS 源端之前，必须完成以下环境准备。这一步骤至关重要，因为源端配置错误将导致同步链路无法建立。

1.  **确认 SQL Server 实例状态**：确保 SQL Server 服务正在运行，且目标数据库可正常访问。
2.  **检查恢复模式**：CDC 功能通常依赖完整恢复模式。请确认目标数据库的恢复模式已设置为 `FULL`。
3.  **网络端口检查**：
    -   **RMI 端口**：默认 11000，用于 KFS 内部服务通信。
    -   **KUFL 端口**：默认 3112，用于增量数据跟踪文件的传输。
    -   **管控端口**：默认 8089（管控平台）、8090（服务中心）、8091（比对服务）。
    -   ⚠️ **警告**：请勿将 8088 误认为默认管控端口，8080/8081 为 HA 示例端口，非默认值。确保这些端口在源端和目标端之间双向连通。

## 安装部署与源端注册

KFS 的部署通常涉及解压安装包、配置 `flysync.ini` 以及使用命令行工具注册源端。以下是基于标准命令行形态的配置步骤。

### 步骤 1：配置源端连接参数

使用 KFS 提供的命令行工具注册 SQL Server 源端。关键参数是 `-source.dbtype`，必须明确指定为 `mssql` 以启用 SQL Server 特定的解析器。

```bash
# 示例命令框架，具体参数需根据实际环境调整
kfsctl source add <source_name> \
  -source.dbtype mssql \
  -source.host <SQL_SERVER_IP> \
  -source.port <SQL_SERVER_PORT> \
  -source.user <SYNC_USER> \
  -source.password <SYNC_PASSWORD> \
  -rmi-port 11000 \
  -kufl-port 3112
```

-   **预期结果**：系统返回注册成功信息，显示配置的 RMI 端口（11000）和 KUFL 端口（3112）已绑定。
-   **验证方法**：执行 `kfsctl source list`，确认源端状态显示为 `registered` 或 `active`。

### 步骤 2：配置数据库特定参数

在 `flysync.ini` 或命令行中，需配置数据源类型及同步范围。

```ini
[defaults]
# 确保 RMI 和 KUFL 端口配置正确
rmi-port=11000
kufl-port=3112

[source_sqlserver]
# 指定数据源类型为 SQL Server
datasource-type=mssql
replication-host=<SQL_SERVER_IP>
replication-port=<SQL_SERVER_PORT>
replication-user=<SYNC_USER>
replication-password=<SYNC_PASSWORD>

# 指定同步范围，仅同步 flysync 模式下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

-   **注意**：在多源环境中，若 SQL Server 作为多个同步任务的一部分，需确保源端标识唯一。虽然 MySQL 需要配置 `serverId`，SQL Server 的等效唯一性标识需参考源端特定文档，避免冲突。
-   **验证方法**：检查 `flysync.ini` 中 `datasource-type` 是否为 `mssql`，且 `replicator.filter.replicate.do` 正确指定了需要同步的模式或表。

## 配置步骤：关键 CDC 与文件组设置

SQL Server 的 CDC 配置涉及特殊的文件组（Filegroup）处理，这是区别于其他数据库源端的关键点。

### 步骤 3.1：指定同步范围与过滤器

通过 `property=replicator.filter.replicate.do` 参数控制同步范围。这决定了 KFS 仅采集指定对象的变更数据，减少不必要的负载。

-   **操作**：在配置文件中添加或修改 `property=replicator.filter.replicate.do`，指定具体的模式名或表名。
-   **预期结果**：KFS 仅对指定范围内的表开启 CDC 捕获。

### 步骤 3.2：SQL Server 源端特殊配置（文件组）

SQL Server 的 CDC 功能与文件组（Filegroup）紧密相关。**在源端注册 CDC 时，必须特别注意文件组的配置说明。** 错误的文件组配置可能导致 CDC 捕获失败或数据不一致。

-   **操作**：参考专项文档，检查源端注册 CDC 时的文件组参数。确保 SQL Server 的实际文件组映射与 KFS 配置一致。
-   **⚠️ 警告**：若文件组配置错误，KFS 可能无法正确解析增量日志。请务必查阅专项文档进行配置，不要盲目套用通用模板。

## 验证测试：增量补偿与链路验证

这是最关键的一步。在启动源端 KFSONLINE 之前，必须执行增量数据补偿操作，以确保同步起点的一致性。

### 步骤 4.1：执行增量数据补偿（关键步骤）

启动源端前，需清理 CDC 模式下特定格式表的过期数据。这是为了防止 KFS 从过旧的 LSN 开始解析，导致大量无效数据或解析错误。

-   **操作对象**：CDC 模式下的 `模式名_表名_CT` 表。
-   **操作内容**：删除 `eventId` 小于当前值的过期数据。
-   **SQL Server 格式规范**：
    1.  将前缀 `mssql:` 替换为 `0x`。
    2.  删除源 `eventId` 中的冒号 `:`。

```sql
-- 示例：清理 CDC 表过期数据（请根据实际表名调整）
-- 注意：此处仅为逻辑描述，具体 SQL 需根据实际环境编写
DELETE FROM [dbo].[YourTable_CT]
WHERE eventId < (SELECT MAX(eventId) FROM [dbo].[YourTable_CT]);

-- 确保 eventId 格式符合规范（0x 前缀，无冒号）
-- 若存在格式错误数据，需进行修正
```

-   **⚠️ 警告**：此操作涉及数据清理，**请在测试环境验证后在生产环境执行，并备份相关元数据表**。误删关键元数据可能导致同步链路断裂。
-   **验证方法**：查询 `模式名_表名_CT` 表，确认无小于当前 `eventId` 的记录，且 `eventId` 格式正确（以 `0x` 开头，无冒号）。

### 步骤 4.2：启动同步与链路验证

完成补偿后，启动源端同步服务。

-   **操作**：执行 `fspm install` 后，启动源端 KFSONLINE。
-   **预期结果**：源端状态变为 `running`，开始产生 KUFL 文件。
-   **验证方法**：
    1.  **检查日志**：查看 `fsrepsvc.log` 和 `replicator-user.log`，确认无 CDC 捕获错误。
    2.  **检查 KUFL 文件**：KFS 通过内部统一格式的加密跟踪文件 (KUFL) 进行端到端传输。确认 KUFL 文件在源端生成并传输至目标端。
    3.  **目标端验证**：在目标端（如 KingbaseES）查询同步表，确认存量数据已搬迁，增量数据实时写入。

## 常见问题

### Q：启动源端时报错，提示 CDC 捕获失败？
**A：** 检查是否执行了增量数据补偿步骤。特别是 `eventId` 格式是否符合 SQL Server 要求（`0x` 前缀，无冒号）。若格式错误，KFS 无法正确解析 LSN。

### Q：同步过程中出现数据不一致？
**A：** 检查源端 `replicate.do` 配置是否遗漏了部分表，或目标端存在手动修改。确保同步范围配置一致。

### Q：KUFL 文件传输中断？
**A：** 检查 RMI 端口（11000）和 KUFL 端口（3112）的网络防火墙设置，确保双向连通。KUFL 文件依赖这些端口进行传输。

### Q：如何确认 KFS 正在从 SQL Server 捕获增量？
**A：** 查看 KFS 运行日志中的 `extractor` 相关条目，或检查目标端数据更新时间戳。若 `appliedLastSeqno` 持续增长，说明同步正常。

### Q：SQL Server 文件组配置错误导致同步异常？
**A：** 参考专项文档，检查源端注册 CDC 时的文件组参数配置，确保与 SQL Server 实际文件组映射一致。

## 最佳实践

-   **定期清理**：建立定期清理 CDC 历史表的脚本，防止元数据表膨胀。建议根据业务需求设置保留策略。
-   **监控 KUFL**：监控 KUFL 文件的生成速度和大小，评估同步延迟。若 KUFL 文件增长过快，需检查源端变更频率。
-   **参数唯一性**：在多源环境中，务必配置唯一的源端标识参数，避免冲突。虽然 SQL Server 的等效参数需参考特定文档，但唯一性是通用原则。
-   **备份元数据**：在执行增量数据补偿前，务必备份 CDC 元数据表，以防误操作导致数据丢失。

通过遵循以上步骤，您可以成功配置 KFS 对 SQL Server 源端的 CDC 同步，实现稳定、实时的数据迁移。**KFS 通过解析采集增量变化数据，并经由内部加密跟踪文件 (KUFL) 进行端到端传输，确保数据的一致性和完整性。**

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
