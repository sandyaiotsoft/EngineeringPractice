# Kingbase FlySync集成Debezium实操：基于Flink CDC的配置指南

本文档旨在指导运维工程师在已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的环境中，通过集成 Flink CDC 实现 MySQL 到 KingbaseES（KES）的异构数据同步。KFS 支持通过 Flink CDC 集成 Debezium 进行异构数据同步，通过配置 Flink 任务，利用 `connector='kingbase-cdc'` 并传入 Debezium 专属参数来完成数据捕获与同步。

**适用环境**：
- 源数据库：MySQL 5.7/8.0
- 目标数据库：KingbaseES V9
- 同步工具：电科金仓异构数据同步软件Kingbase FlySync（简称KFS） + Apache Flink
- 核心依赖：`flink-connector-debezium`

## 1. 操作目标与适用环境

### 1.1 操作目标
本次操作的核心目标是构建一条稳定的 CDC（Change Data Capture）同步链路。通过 KFS 提供的 Flink CDC 能力，实时捕获 MySQL 数据库的增量变更，并同步至 KingbaseES。该方案适用于对数据实时性要求较高的业务场景，如数据仓库实时构建、多活数据同步等。

### 1.2 适用环境
- **网络环境**：Flink 集群、MySQL 源端、KingbaseES 目标端之间网络互通，确保 Binlog 读取和 JDBC 写入的连通性。
- **资源环境**：建议 Flink TaskManager 内存充足，以应对 Binlog 解析和批量写入的压力。
- **数据库权限**：MySQL 需开启 Binlog 并配置具有 `REPLICATION SLAVE` 和 `REPLICATION CLIENT` 权限的用户；KingbaseES 需具备对应表的 `INSERT/UPDATE/DELETE` 权限。

## 2. 环境准备与依赖检查

### 2.1 系统与环境要求
确保 Flink 集群版本与 KFS 支持的 Flink 版本兼容。通常推荐使用 Flink 1.14+ 版本以获得较好的 CDC 支持。**请确认 Flink 集群已正常启动，JobManager 和 TaskManager 状态均为 Running。**

### 2.2 关键依赖包准备
KFS 集成 Debezium 需要特定的连接器 JAR 包。根据现有证据，需准备 `flink-connector-debezium-2.3.0.jar` 及其依赖包。

**操作步骤**：
1. 下载 `flink-connector-debezium-2.3.0.jar` 及相关 Debezium 依赖 JAR 包。
2. 将 JAR 包放置于 Flink 的 `lib` 目录下。
3. 重启 Flink 集群以加载新插件。

**验证方法**：
执行 `flink list` 或查看 Flink Web UI 的 "Libraries" 标签页，确认 Debezium 连接器已加载。

### 2.3 前置检查清单
- [ ] MySQL Binlog 格式为 `ROW` 模式（`binlog_format=ROW`）。
- [ ] MySQL `binlog_row_image=FULL`（确保捕获所有字段变更）。
- [ ] KingbaseES 目标表结构已与 MySQL 源表结构对齐。

## 3. 安装部署：Flink CDC 集成步骤

### 3.1 部署 Flink 集群
若尚未部署 Flink，请按照官方文档部署 Standalone 或 YARN 模式集群。**⚠️警告：在生产环境部署前，请备份 Flink 配置文件，避免误删导致集群无法启动。**

### 3.2 部署 KFS 服务
确保 KFS 控制台（Console）和 Manager 服务已启动。
- Console 默认 HTTP 端口：8089
- Manager 默认 HTTP 端口：8090

**验证方法**：
浏览器访问 `http://<KFS_IP>:8089`，若能登录控制台，则 KFS 服务正常。

### 3.3 集成 JAR 包配置
在 Flink 集群中，确保 Debezium 连接器 JAR 包已分发至所有 TaskManager 节点。

**💡 建议**：使用 Flink 的 `lib` 目录共享 JAR 包，避免在每个节点手动复制，便于后续版本升级维护。

## 4. 配置步骤：Debezium 参数详解

### 4.1 创建 Flink 数据源表（MySQL）
在 Flink SQL Client 中创建 MySQL 源表。

```sql
-- 适配版本：Flink 1.14+ / KFS CE 版
CREATE TABLE mysql_source (
    id INT,
    name STRING,
    update_time TIMESTAMP(0),
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'mysql-cdc',
    'hostname' = 'DB_HOST',
    'port' = '3306',
    'username' = 'cdc_user',
    'password' = 'REDACTED',
    'database-name' = 'mydb',
    'table-name' = 'mytable',
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = 'offset.dat'
);
```

### 4.2 创建 KFS 目标表
创建 KingbaseES 目标表，使用 KFS 提供的 `kingbase-cdc` 连接器。

```sql
-- 适配版本：Flink 1.14+ / KFS CE 版
CREATE TABLE kingbase_target (
    id INT,
    name STRING,
    update_time TIMESTAMP(0)
) WITH (
    'connector' = 'kingbase-cdc',
    'jdbc-url' = 'jdbc:kingbase8://DB_HOST:54321/mydb',
    'username' = 'sysdba',
    'password' = 'REDACTED',
    'table-name' = 'mytable'
);
```

### 4.3 关键 Debezium 参数配置说明
在 `WITH` 子句中，必须配置 Debezium 专属参数以控制快照和偏移量存储行为。
- `debezium.snapshot.mode`：控制快照模式。`initial` 表示首次同步时进行全量快照，后续仅同步增量。
- `debezium.offset.storage.file.filename`：指定偏移量文件存储路径，用于故障恢复。

**⚠️警告**：`debezium.snapshot.mode` 若设置为 `never`，则不会进行全量同步，仅捕获 Binlog 变更。若源表已有数据，将导致数据不一致。

### 4.4 版本适配性提示
`flink-connector-debezium-2.3.0` 与 KFS 具体版本的兼容性需向厂商确认。不同版本的 Debezium 对 MySQL Binlog 格式的解析能力可能存在差异，建议在生产环境使用前进行小范围测试。

## 5. 验证测试

### 5.1 验证 KFS 服务状态
登录 KFS 控制台，检查同步任务是否已创建并处于“已部署”状态。

### 5.2 验证 Flink CDC 任务运行状态
提交 Flink SQL 任务：

```sql
INSERT INTO kingbase_target SELECT * FROM mysql_source;
```

**验证方法**：
执行 `flink list` 或查看 Web UI，确保 Job 状态为 `RUNNING`。若状态为 `FAILING`，请查看 TaskManager 日志排查连接器加载或网络问题。

### 5.3 数据一致性校验
在 MySQL 源端插入测试数据：

```sql
INSERT INTO mydb.mytable (id, name, update_time) VALUES (1, 'test_user', NOW());
```

等待数秒后，在 KingbaseES 目标端查询：

```sql
SELECT * FROM mytable WHERE id = 1;
```

**预期结果**：
应看到 `id=1, name='test_user'` 的记录。若未出现，请检查 Binlog 延迟和 Flink 任务日志。

## 6. 常见问题

### 6.1 Debezium 快照模式配置错误
**Q：同步任务启动后立即失败，报错 Snapshot 相关异常？**
A：检查 `debezium.snapshot.mode` 配置。若源库数据量大，建议先设置为 `initial` 完成全量同步，再调整为 `incremental` 或 `never`。同时确认 MySQL 用户具有 `SELECT` 权限。

### 6.2 JAR 包版本冲突
**Q：Flink 启动报错 `ClassNotFoundException` 或 `NoSuchMethodError`？**
A：通常是因为 Debezium JAR 包与 Flink 内置 JAR 包版本冲突。请确保 `flink-connector-debezium-2.3.0.jar` 及其所有依赖包均放置在 Flink 的 `lib` 目录下，并重启集群。

### 6.3 MySQL Binlog 格式问题
**Q：增量同步数据丢失或乱码？**
A：确认 MySQL 配置 `binlog_format=ROW` 和 `binlog_row_image=FULL`。若为 `STATEMENT` 模式，Debezium 无法正确解析变更数据。

### 6.4 Kingbase 连接权限不足
**Q：KFS 写入 Kingbase 报错 `Permission denied`？**
A：检查 KingbaseES 用户权限，确保用户拥有目标表的 `INSERT`、`UPDATE`、`DELETE` 权限。同时检查 `pg_hba.conf` 是否允许 Flink 所在 IP 访问。

### 6.5 同步延迟过高排查
**Q：数据同步延迟超过 1 分钟？**
A：检查 Flink TaskManager 资源是否充足，Binlog 解析是否成为瓶颈。同时检查 KingbaseES 目标端写入性能，适当调整批量写入大小。具体性能指标需根据实际硬件和版本测试确认。

## 7. 最佳实践

### 7.1 生产环境快照策略建议
**💡 建议**：在生产环境中，首次同步建议使用 `debezium.snapshot.mode=initial` 并配合 `debezium.snapshot.locking.mode=none`（若 MySQL 版本支持）以减少锁表时间。同步完成后，可切换为增量模式以提升性能。

### 7.2 监控与告警配置
**💡 建议**：启用 Flink 的 Metric 监控，重点关注 `SourceReader-MySQL-CDC-Reader` 的 `lag` 指标。在 KFS 控制台配置告警规则，当同步延迟超过阈值时，通过邮件或短信通知运维人员，确保数据时效性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
