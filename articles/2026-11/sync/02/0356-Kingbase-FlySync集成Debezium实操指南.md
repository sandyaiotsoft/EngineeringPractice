# Kingbase FlySync集成Debezium实操指南

本指南旨在指导运维工程师将电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)与 Debezium 及 Flink CDC 生态进行集成。通过配置特定的连接器参数，实现将新增的金仓数据库平滑接入客户已有的 Flink CDC 或 Debezium 数据同步平台。操作前请确保已具备 Flink 集群访问权限及 KFS 安装包。

## 操作目标

### 1.1 适用场景与目标
本次操作的核心目标是利用 KFS 作为 Flink CDC 生态的兼容组件，解决异构数据源（特别是金仓数据库）在现有 CDC 平台中的接入问题。KFS 在此场景下提供对金仓数据库源端的高性能适配及与 Flink CDC 的无缝对接。适用于需要将金仓数据库数据实时同步至下游数据仓库、数据湖或消息队列的场景。

### 1.2 环境要求概述
- **Flink 集群**：已部署稳定的 Flink 集群，版本建议与 KFS 提供的连接器兼容。
- **KFS 安装包**：包含 `flink-connector-debezium` 相关依赖的 KFS 发行版。
- **网络连通性**：执行节点需能访问源端金仓数据库及 Flink JobManager。

## 环境准备

### 2.1 系统与依赖检查
在开始集成前，需确认运行环境已安装 Java 8 或更高版本，并检查 Flink 集群状态。确保 Flink 集群中已安装必要的 JDBC 驱动及 CDC 连接器依赖。

### 2.2 关键依赖包确认
根据集成要求，需确认环境中存在 `flink-connector-debezium` 依赖包。在 Docker 环境或标准部署中，该包通常位于 KFS 提供的 lib 目录下或需手动上传至 Flink 的 lib 目录。
**关键依赖包包括 `flink-connector-debezium-2.3.0.jar`（版本号仅供参考，请以实际安装包为准）。** 若使用自定义镜像，需确保该 Jar 包已正确挂载。

## 安装部署

### 3.1 KFS 基础环境部署
按照标准 KFS 安装流程，解压安装包并初始化基础环境。确保 KFS 服务进程正常启动，且与 Flink 集群的网络连通性良好。

### 3.2 Flink CDC 集成组件准备
将 KFS 提供的 CDC 连接器 Jar 包上传至 Flink 集群的 lib 目录，或配置 Classpath。若使用 YARN/K8s 模式，需将 Jar 包提交至集群共享存储或通过 `--classpath` 参数指定。

## 配置步骤

### 4.1 Debezium 参数配置规范
在 Flink SQL 中创建同步表时，需使用 `kingbase-cdc` 连接器。**所有 Debezium 相关的配置参数必须以 `debezium.` 为前缀**，否则 Flink 无法正确解析并传递给底层 CDC 引擎。

```sql
CREATE TABLE kingbase_source_table (
  id INT,
  name STRING,
  PRIMARY KEY (id) NOT ENFORCED
) WITH (
  'connector' = 'kingbase-cdc',
  'hostname' = 'DB_HOST',
  'port' = '54321',
  'username' = 'sync_user',
  'password' = '<占位符>',
  'database-name' = 'testdb',
  'schema-name' = 'public',
  'table-name' = 'test_table',
  -- 以下参数必须以 debezium. 为前缀
  'debezium.snapshot.mode' = 'initial',
  'debezium.offset.storage.file.filename' = '/path/to/offsets.dat'
);
```

### 4.2 关键参数详解与版本适配
- **`debezium.snapshot.mode`**：控制初始同步时的快照行为。常用值包括 `initial`（首次同步时执行快照）和 `never`（跳过快照，仅捕获增量）。**对于生产环境的大表同步，建议根据业务容忍度选择快照模式以平衡启动时间与数据一致性。**
- **`debezium.offset.storage.file.filename`**：指定偏移量存储的文件路径。该文件用于记录同步进度，确保任务重启后能从断点继续，避免数据重复或丢失。

### 4.3 同步链路配置示例
完整的 Flink SQL 配置示例如下。请根据实际网络环境修改 IP、端口及认证信息。

```sql
CREATE TABLE sink_table (
  id INT,
  name STRING,
  PRIMARY KEY (id) NOT ENFORCED
) WITH (
  'connector' = 'jdbc',
  'url' = 'jdbc:kingbase://DB_HOST:54321/sinkdb',
  'username' = 'sink_user',
  'password' = '<占位符>',
  'table-name' = 'sink_table'
);

INSERT INTO sink_table
SELECT id, name FROM kingbase_source_table;
```

## 验证测试

### 5.1 连接性与基础同步验证
提交 Flink SQL 任务后，通过 Flink Web UI 查看任务状态。检查 Source 端是否成功建立连接并读取元数据。
**执行后应看到任务状态变为 RUNNING，且 Source 算子的 Read Count 持续增长。**

### 5.2 快照模式与偏移量存储验证
- **快照验证**：若配置为 `initial`，检查目标表数据是否完整写入。
- **偏移量验证**：检查指定的 `debezium.offset.storage.file.filename` 路径下是否生成了偏移量文件。重启任务后，检查是否从断点恢复，而非全量重跑。

## 常见问题

### Q：在 KFS 中使用 Flink SQL 创建同步表时，Debezium 相关参数必须以什么为前缀？
A：必须以 `debezium.` 为前缀。例如 `debezium.snapshot.mode`。

### Q：如何配置 Debezium 的快照模式以优化初始同步性能？
A：通过 `debezium.snapshot.mode` 参数配置。对于大表，若允许短暂延迟，可考虑调整为 `initial` 以外的策略或优化快照并行度；若仅同步增量，可设为 `never`（需确保数据已存在）。

### Q：Debezium 的偏移量（Offset）存储文件路径如何配置？
A：通过 `debezium.offset.storage.file.filename` 参数配置，指定一个 Flink 任务可访问的本地或 HDFS 路径。

### Q：集成 Debezium 时，除了 `flink-connector-debezium` 外还需要注意哪些依赖？
A：需确保 `kingbase-cdc` 连接器所需的 JDBC 驱动及 Flink 基础 CDC 依赖已正确安装。具体依赖列表需参考 KFS 官方提供的依赖清单。

### Q：KFS 是否支持将新增的金仓数据库直接接入客户已有的 Debezium/Flink CDC 平台？
A：是。KFS 支持作为 Flink CDC 生态的补充组件，允许将新增的金仓数据库接入已有的 Debezium 或 Flink CDC 平台。

## 最佳实践

### 7.1 生产环境快照策略建议
**在生产环境中，建议根据数据量级和停机窗口选择合适的快照模式。** 对于海量数据，可考虑分批次同步或调整快照并行度，以避免对源库造成过大压力。

### 7.2 高可用与故障恢复配置
确保偏移量存储路径具备高可用性（如使用 HDFS 或 NFS）。定期备份偏移量文件，以防本地存储故障导致同步中断后无法恢复。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
