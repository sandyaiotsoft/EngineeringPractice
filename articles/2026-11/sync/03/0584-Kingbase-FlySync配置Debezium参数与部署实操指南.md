# Kingbase FlySync配置Debezium参数与部署实操指南

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）对接Kingbase数据库的实时同步配置。通过利用Flink CDC连接器及Debezium机制，实现从Kingbase源端到目标端的**亚秒级同步时延**。文档涵盖环境准备、Flink表创建、核心参数配置及链路验证，确保异构数据源间的DML/DDL同步稳定运行。

## 1. 操作目标

### 1.1 本文档目标
本指南的核心目标是帮助DBA和运维人员快速搭建基于KFS的Kingbase实时同步链路。通过配置`debezium.snapshot.mode`等关键参数，控制全量与增量同步行为，并利用`debezium.offset.storage.file.filename`管理偏移量，确保数据一致性。

### 1.2 适用场景与环境
适用于需要将Kingbase数据库数据实时汇聚至其他主流关系型数据库、开源数据库或云数据库的场景。KFS支持1对1、1对N、N对1、双向及级联等多种同步拓扑，**打通业务系统数据孤岛**，实现异构数据源的无缝集成。

## 2. 环境准备

### 2.1 系统与环境要求
在部署KFS前，需确保目标环境已安装Java运行环境及Flink集群。KFS作为数据同步工具，独立于数据库运行，不承载业务数据存储。需准备Kingbase数据库的JDBC驱动包，以及Flink CDC相关的连接器依赖。

### 2.2 前置检查清单
- [ ] 确认Kingbase数据库版本在KFS支持范围内（具体兼容性建议向厂商确认）。
- [ ] 确保Flink集群与KFS管控平台网络互通。
- [ ] 准备同步账号，该账号需具备读取源库日志及写入目标库的权限。
- [ ] 检查防火墙策略，放行RMI、KUFL及数据库通信端口。

## 3. 安装部署

### 3.1 KFS 基础组件部署
按照标准命令行形态进行安装：
1. 解压安装包。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置合法性。
4. 执行 `fspm install` 安装组件。
5. 复制 `license.dat` 至安装目录。
6. 启动服务：`replicator start`。

### 3.2 Flink CDC 环境依赖配置
KFS通过Flink CDC连接器对接Kingbase。需在Flink环境中引入 `kingbase-cdc` 连接器及对应的JDBC驱动。确保 `flink-connector-debezium` 等依赖包版本与Flink集群兼容。

## 4. 配置步骤

### 4.1 创建 Flink 同步表
在Flink SQL客户端中，使用 `kingbase-cdc` 连接器创建源表。示例如下：

```sql
CREATE TABLE source_kingbase (
    id INT,
    name STRING,
    update_time TIMESTAMP,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'test_db',
    'schema-name' = 'public',
    'table-name' = 'test_table'
);
```

### 4.2 Debezium 核心参数详解
在 `WITH` 子句中配置Debezium参数，以控制同步行为：

- **`debezium.snapshot.mode`**：支持 `initial`、`never`、`when_needed`、`schema_only` 四种模式。
    - `initial`：首次同步时执行全量快照，随后开启增量同步。适用于首次搭建链路或数据量较小的场景。
    - `never`：跳过全量快照，仅进行增量同步。**⚠️警告**：若源表数据未初始化，可能导致目标端数据缺失。
    - `when_needed`：仅在检测到表结构变化或无偏移量时执行快照。
    - `schema_only`：仅捕获表结构变更，不捕获数据变更。
- **`debezium.offset.storage.file.filename`**：指定偏移量存储文件名，确保重启后能从中断点继续同步，保证**数据一致性**。

### 4.3 同步范围与过滤配置
通过 `property=replicator.filter.replicate.do` 参数指定同步范围。例如，设置为 `flysync.*` 表示同步该库下所有表的DML。默认解析所有表对象DML，若需过滤特定表，可设置为具体表名。

## 5. 验证测试

### 5.1 连通性与服务状态验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
- **预期结果**：服务状态显示 `state: ONLINE`。
- 若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 及 `replicator-user.log` 日志。

### 5.2 数据同步链路验证
在源端Kingbase数据库执行插入或更新操作：
```sql
INSERT INTO test_table (id, name) VALUES (1, 'test');
```
在目标端查询对应表，确认数据已同步。

### 5.3 监控指标确认
登录KFS图形化管理控制台，查看监控大屏：
- **关键指标**：实时同步速度、同步成功率、**延迟时间TOP10**。
- **预期结果**：同步成功率应为100%，延迟时间在**亚秒级**波动。若延迟过高，检查网络带宽及数据库负载。

## 6. 常见问题

### Q：KFS 配置 Debezium 时，`snapshot.mode` 有哪些可选值？分别适用什么场景？
A：支持 `initial`、`never`、`when_needed`、`schema_only` 四种模式。`initial` 用于首次同步全量数据；`never` 仅增量；`when_needed` 按需快照；`schema_only` 仅结构。需结合业务对数据一致性和延迟的要求选择。

### Q：如何配置同步范围，只同步特定的表？
A：使用 `property=replicator.filter.replicate.do` 参数。例如，设置为 `flysync.*` 可同步该库下所有表；设置为具体表名可过滤特定对象。默认解析所有表对象 DML。

### Q：KFS 是否支持 Kingbase 数据库的实时同步？延迟是多少？
A：是的，KFS 支持通过 Flink CDC 对接 Kingbase，实现**亚秒级同步时延**。

### Q：如果数据源连接失败，KFS 会自动处理吗？
A：是的，KFS 支持连接数据源失败时自动重连，默认重试次数为 **5次**。

### Q：如何确认同步链路正常且数据一致？
A：可通过 KFS 图形化监控查看实时同步速度、延迟时间及同步成功率。此外，企业版支持数据校验功能，可执行一致性校验及自动修复任务。

## 7. 最佳实践

### 7.1 同步拓扑选择建议
根据业务需求选择拓扑结构。**1对1** 适用于简单迁移；**1对N** 适用于数据分发至多个数据仓库；**双向** 适用于多活架构；**级联** 适用于跨地域同步。确保拓扑结构清晰，避免环路。

### 7.2 高可用与故障切换配置
启用HA部署，配置 `repl_ha_cluster_mode=true`。设置 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists`，确保节点列表一致。**数字越大优先级越高**，KFS会自动选择主机。确保HA集群至少包含2台机器加1个虚拟节点，未达到半数节点在线时不会切换。

### 7.3 性能优化注意事项
- 避免在同步期间对源库进行大规模DDL操作。
- 合理配置 `debezium.snapshot.mode`，减少不必要的快照扫描。
- 监控 `appliedLastSeqno` 增长情况，确保同步进度正常。
- 定期清理 `failure_record_file.log` 中的历史失败记录，避免日志膨胀。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
