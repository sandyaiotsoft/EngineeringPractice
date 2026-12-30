# Kingbase FlySync 容灾架构搭建：HA 部署与配置实操指南

本文档旨在指导运维工程师完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的高可用（HA）容灾架构搭建。通过配置双向同步与 HA 集群，实现**双中心双活**或**主备容灾**场景，确保业务数据在异构数据库间的实时一致性与高可用性。

## 1. 操作目标与适用环境

本指南的操作目标是部署 [KFS HA 集群](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，实现源端与目标端的双向数据同步及故障自动切换。适用环境包括需要实时数据同步、异构数据库迁移及高可用容灾的企业级场景。

KFS 支持多种容灾场景，包括单向主备、双中心双活、多中心多活以及同构或异构实时容灾。通过可视化管控平台，可轻松部署 1 对 1、1 对多、多对 1 或双轨并行链路。

## 2. 环境准备

在开始部署前，需确保源端数据库已开启归档日志（Oracle）或 Binlog（MySQL 等），并确认网络互通。

**前置检查清单：**
- 确保源端数据库（多种主流关系型数据库、开源数据库、云数据库等）已开启归档日志或 Binlog。
- 确保网络互通，防火墙放行必要端口。
- 确认已安装 KFS 软件包。

**端口白名单要求：**
部署 HA 集群需开放以下端口，具体配置如下：
- **RMI/JMX 端口**：默认 `11000` / `11001`
- **KUFL 端口**：默认 `3112`
- **管控平台**：默认 `8089`
- **服务中心**：默认 `8090`
- **比对服务**：默认 `8091`

⚠️ **注意**：HA 配置示例中使用的端口（如 `8081`）仅为示例值，需根据实际网络规划确认。管控平台、服务中心及比对服务的默认端口分别为 `8089`、`8090` 和 `8091`。

## 3. 安装部署

以下步骤基于标准命令行形态，适用于 Linux 环境。

### 步骤 1：解压与初始化
解压安装包至指定目录，并在安装用户 `$HOME` 下准备配置文件。

```bash
# 假设安装包为 tar.gz 格式
tar -zxvf kfs_install_package.tar.gz
```
**预期结果**：生成 KFS 安装目录，文件结构完整。

### 步骤 2：配置 HA 节点参数
编辑 `config.properties` 文件，位于 HA 包的 `conf` 目录下。该文件包含 `dataPath`、`groupId`、`nodeId` 和 `nodeLists` 等关键配置。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
**关键配置说明**：
- `nodeId` 格式为 `IP:PORT::PRIORITY`。
- `nodeLists` 必须列出同一集群的全部节点，成员集合需与 `flysync.ini` 中的 HA 配置完全一致。
- **虚拟节点**：HA 至少需 2 台机器加 1 个虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

**预期结果**：配置文件保存无误，端口未被占用，节点列表逻辑正确。

### 步骤 3：配置 flysync.ini
在 `$HOME` 下创建或编辑 `flysync.ini`，包含 `[defaults]` 及源/目标端服务段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```
**预期结果**：所有 HA 键值对配置正确，源端与目标端集群列表未混淆。

### 步骤 4：安装与启动
执行校验、安装、复制 License 并启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 复制 license.dat 到 install-directory
cp license.dat /opt/kfs/install/

# 4. 启动 replicator
replicator start
```
**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

## 4. 配置步骤

### 步骤 1：配置同步范围（过滤）
为避免全量同步带来的性能损耗，需通过 `property=replicator.filter.replicate.do` 指定同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。范围由上述 `property` 控制。

### 步骤 2：配置容灾场景
通过可视化管控平台或命令行配置 1 对 1、1 对多、多对 1 或双轨并行链路。

**验证方法**：在管控平台查看链路状态为“运行中”，且同步状态显示为 `state: ONLINE`。

## 5. 验证测试

### 连通性验证
使用工具测试源端与 KFS、KFS 与目标端的连通性，确保端口 `11000`/`3112` 等通畅。

### 同步验证
1. 在源端插入测试数据。
2. 检查目标端是否实时出现相同数据。
3. **双向同步验证**：在目标端修改数据，检查源端是否同步更新。

### HA 验证
模拟主节点故障，观察备节点是否自动接管。
⚠️ **注意**：写切换步骤前必须先核对节点数量与在线状态。未达到半数节点在线时 HA 不会选主。

**日志检查**：
查看 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`，确认无报错。
**状态检查**：
使用 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务就绪，并通过 `appliedLastSeqno` 增长与 `appliedLatency` 验证同步进度。

## 6. 常见问题

### Q：同步链路无法建立？
A：检查 `config.properties` 中的 `nodeId` 格式是否正确，RMI 和 Kufl 端口是否通畅。确认 `flysync.ini` 中源端与目标端集群列表未混淆。

### Q：端口冲突如何解决？
A：修改 `config.properties` 或 `flysync.ini` 中的端口号，并确保防火墙放行新端口。注意区分 RMI (11000)、Kufl (3112) 及管控平台端口。

### Q：如何只同步特定表？
A：配置 `replicator.filter.replicate.do` 参数，如 `flysync.*`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：异构数据库版本兼容性如何？
A：KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认，通常支持 Oracle 10g-19c, MySQL 5.5-8.0, KingbaseES V7-V9R1 等。

### Q：数据不一致如何修复？
A：使用 KFS 提供的数据一致性比对和修复功能，支持断点续传。恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

## 7. 最佳实践

💡 **建议**：合理配置过滤规则，避免同步无关数据，提升同步效率。
💡 **建议**：利用可视化管控平台监控同步延迟和链路状态，及时发现 `state: ERROR` 等异常。
💡 **建议**：定期进行主备切换演练，验证 HA 机制的有效性，确保在故障发生时能自动切换。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
