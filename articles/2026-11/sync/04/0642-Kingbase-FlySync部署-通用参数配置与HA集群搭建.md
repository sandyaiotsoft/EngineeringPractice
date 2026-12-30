# Kingbase FlySync部署：通用参数配置与HA集群搭建

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的**高可用（HA）集群部署**与**通用参数配置**。通过精确配置HA集群模式、节点优先级、自动恢复策略及同步过滤规则，确保数据同步链路在故障场景下的持续高可用性与数据一致性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是建立一套稳定、高可用的KFS同步链路。重点在于通过`repl_ha_*`系列参数实现集群节点发现与主节点选举，并通过精细化配置`datasource-*`与`replicator.filter.*`参数，确保源端异构数据能准确、高效地同步至目标端。

### 1.2 适用环境
*   **操作系统**：Linux发行版（如CentOS 7/8, Ubuntu 20.04等）。
*   **KFS版本**：请依据实际采购版本为准，本文配置逻辑适用于主流版本。
*   **网络环境**：确保源数据库、目标数据库与KFS集群节点之间网络互通，特定端口（如RMI 11000, KUFL 3112等）已开放。

### 1.3 前置检查清单
在开始部署前，请确认以下事项：
1.  **系统依赖**：安装JDK（通常要求JDK 8或以上版本）。
2.  **端口连通性**：验证RMI端口（默认11000）、KUFL端口（默认3112）及管控平台端口（默认8089）的连通性。
3.  **数据库准备**：源端数据库已创建同步专用用户（如`sync_user`），并授予相应权限；目标端数据库已创建对应库表结构（若使用结构同步功能）。

## 2. 安装部署与基础配置

### 2.1 安装目录与环境变量
解压KFS安装包后，需在安装用户`$HOME`目录下创建`flysync.ini`配置文件。配置基础安装路径与环境变量脚本路径，确保服务启动时能正确加载环境变量。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
```
**预期结果**：安装目录结构完整，`profile-script`指向的用户脚本中已包含KFS相关环境变量。

### 2.2 基础服务端口配置
配置KFS实例的核心通信端口。RMI端口用于服务间远程调用，KUFL端口用于日志捕获。

```ini
[defaults]
rmi-port=11000
```
**验证方法**：执行`fspm validate`后，若端口配置冲突或不可用，命令将报错提示。

### 2.3 数据存储路径配置
配置HA模式下的数据存储路径，确保元数据与状态信息持久化。

```ini
# 在HA包的conf/config.properties中配置
dataPath=../data
```
**预期结果**：`../data`目录存在且具备读写权限，用于存储集群状态与同步位点信息。

## 3. HA集群核心参数配置

### 3.1 开启HA集群模式
在`flysync.ini`的`[defaults]`段中，必须显式开启HA集群模式，这是实现高可用的前提。

```ini
[defaults]
repl_ha_cluster_mode=true
```
**预期结果**：KFS服务启动时将初始化HA集群管理器，准备进行节点发现。

### 3.2 集群节点与组ID配置
配置当前节点所属的集群组ID、当前节点ID及集群所有成员列表。**注意**：`nodeId`格式为`IP:PORT::PRIORITY`，数字越大优先级越高。

```ini
[defaults]
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
```
**预期结果**：集群内各节点能识别彼此，形成完整的集群成员列表。

### 3.3 主集群关联配置
配置源端集群信息，确保目标端能正确关联源端HA集群。

```ini
[defaults]
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
**预期结果**：目标端HA集群能发现源端HA集群的主节点。

### 3.4 HA自动恢复参数调优
配置故障恢复策略。`repl_auto_recovery_max_attempts`为最大尝试次数，`repl_auto_recovery_delay_interval`为延迟间隔，`repl_auto_recovery_reset_interval`为重置间隔。

```ini
[defaults]
# 示例配置：最大尝试100次，延迟10秒，重置间隔300秒
repl_auto_recovery_max_attempts=100
repl_auto_recovery_delay_interval=10s
repl_auto_recovery_reset_interval=300s
```
**预期结果**：当主节点故障时，集群将按此策略进行自动切换与恢复。

## 4. 同步角色与数据源配置

### 4.1 指定同步角色
在对应的服务段中指定角色。源端服务段设为`master`，目标端服务段设为`slave`。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
```

```ini
[kes_slave]
role=slave
master=DB_HOST
members=DB_HOST
```
**预期结果**：KFS能正确识别源端与目标端的拓扑关系。

### 4.2 源端数据库连接配置
配置源端数据库的连接信息。以MySQL为例，需指定类型、版本、主机、端口及认证信息。

```ini
[mysql_master]
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-version=8
datasource-mysql-conf=/etc/my.cnf
```
**预期结果**：KFS能成功连接源端数据库并捕获日志。

### 4.3 Kingbase数据库专用配置
若目标端为KingbaseES，需指定数据库名。

```ini
[kes_slave]
kingbase-dbname=flysync
```
**预期结果**：同步数据写入指定的KingbaseES数据库。

## 5. 同步过滤与性能优化参数

### 5.1 同步范围与过滤配置
通过`property`参数精确控制同步范围。例如，仅同步`flysync`库下的所有表。

```ini
[mysql_master]
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
**预期结果**：仅`flysync`库下的表变更会被捕获并同步。

### 5.2 数据格式与序列化优化
针对异构同步场景，开启乱码避免与序列化检查优化。

```ini
[mysql_master]
enable-heterogeneous-master=true
property=replicator.extractor.kufl-remote.checkSerialization=false
```
**预期结果**：避免MySQL字符串解析乱码，提升序列化效率。

### 5.3 性能调优参数
调整批量大小与行事件优化，提升同步吞吐量。

```ini
[mysql_master]
property=replicator.applier.dbms.maxRowBatchSize=5000
property=replicator.applier.dbms.optimizeRowEvents=true
svc-parallelization-type=none
```
**预期结果**：同步链路在高并发下保持低延迟与高吞吐。

## 6. 验证测试与故障排查

### 6.1 启动服务与HA状态验证
安装完成后，启动服务并检查状态。

```bash
# 启动服务
replicator start

# 检查服务状态
fsrepctl services
```
**预期结果**：输出中应包含`state: ONLINE`，表示服务正常运行。

### 6.2 同步链路连通性验证
使用`fsrepctl wait`命令等待同步链路达到ONLINE状态。

```bash
fsrepctl wait -state ONLINE -limit 300
```
**预期结果**：命令在300秒内返回，表示链路已就绪。

### 6.3 数据一致性验证
在源端执行DML操作，观察目标端数据是否实时同步。

```sql
-- 源端执行
INSERT INTO flysync.test_table VALUES (1, 'test');

-- 目标端查询
SELECT * FROM flysync.test_table;
```
**预期结果**：目标端能立即查询到新增记录。

## 7. 常见问题 (FAQ)

### Q：KFS HA集群中，`repl_auto_recovery_max_attempts` 设置为 100 和 0 有什么区别？
A：设置为 `100` 表示自动恢复最大尝试次数为100次，适用于需要频繁自动重试的场景；设置为 `0` 在部分配置示例中可能表示禁用自动恢复或特定场景下的默认值。请根据业务对恢复时延的容忍度和故障频率选择，建议生产环境参考具体版本文档确认默认行为。

### Q：配置HA集群时，`nodeId` 的优先级（PRIORITY）如何设置？
A：`nodeId` 格式为 `IP:PORT::PRIORITY`，数字越大优先级越高。在选举主节点时，优先级高的节点更有可能被选为主节点。请确保集群中各节点优先级设置合理，避免冲突。

### Q：源端和目标端的 `ha.KVPrefix` 必须一致吗？
A：是的，`property=ha.KVPrefix` 用于存储前缀，源端和目标端需保持一致，以确保数据在HA集群中的正确识别和同步。

### Q：如何配置同步特定数据库下的所有表？
A：使用 `property=replicator.filter.replicate.do=flysync.*` 指定同步 `flysync` 数据库下的所有表。同时可配合 `svc-extractor-filters` 设置 `replicate` 过滤器以生效。

### Q：KFS HA模式下的脑裂处理策略是什么？
A：KFS HA集群通过节点优先级选举机制保障高可用性。在故障切换过程中，集群依据预设的优先级和心跳机制进行主节点选举，确保数据同步链路的连续性。具体超时时间与投票机制等高级参数，建议参考官方最新HA部署手册或联系技术支持获取特定版本的详细配置指南。

## 8. 最佳实践

💡 **建议**：在生产环境中，**务必确保HA集群中各节点的`nodeId`优先级设置具有明确的层级**，避免优先级相同导致的选举震荡。同时，**定期检查`replicator-user.log`中的`state: ONLINE`状态**，确保同步链路未因网络抖动或源端变更而中断。对于关键业务，建议开启**序列化检查**并适当调大`maxRowBatchSize`以平衡性能与一致性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
