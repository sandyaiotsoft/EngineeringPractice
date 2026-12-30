# Kingbase FlySync通用参数配置：安装与部署实操指南

本文旨在为DBA和运维工程师提供**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**的标准化部署与参数配置指南。通过明确核心配置文件中的关键参数含义、默认值及配置方法，确保CDC链路建立成功并实现高可用（HA）部署。操作目标环境为Linux系统，需确保源端与目标端网络互通，且已安装对应的数据库客户端驱动。

## 1. 操作目标与环境准备

### 1.1 本文目标与适用场景
本指南适用于首次部署KFS或进行HA集群扩容的场景。核心目标是解决以下决策问题：
1. 如何正确配置源端和目标端的角色及连接信息以避免连接失败？
2. HA集群模式下，节点ID、组ID等关键参数如何定义才能确保集群发现正常？
3. 遇到字符串乱码或同步范围限制时，应调整哪些特定参数？

**关键信息**：KFS的配置核心在于`flysync.ini`主配置文件。必须严格区分源端（`role=master`）和目标端（`role=slave`）的配置差异。HA部署需严格配置`repl_ha_*`系列参数以确保节点互信。

### 1.2 系统依赖与前置检查清单
在开始配置前，请确认以下前置条件：
- **操作系统**：主流Linux发行版（如CentOS 7/8, Ubuntu 20.04）。
- **Java环境**：已安装JDK 8或更高版本。
- **网络策略**：确保管控平台端口（8089/8090/8091）与数据同步端口（11000/3112）在防火墙中开放。
- **数据库权限**：源端数据库用户需具备读取Binlog/Redo Log及查询表的权限；目标端需具备写入权限。

## 2. 安装部署：基础环境初始化

### 2.1 环境变量配置 (`profile-script`)
KFS依赖`profile-script`指定的环境变量文件来加载运行时配置。在安装用户（如`kfs`）的`$HOME`目录下创建`flysync.ini`配置文件。

**预期结果**：配置文件路径正确，且后续命令能读取到该配置。

```bash
# 示例：创建配置文件
touch ~/flysync.ini
chmod 600 ~/flysync.ini
```

在`flysync.ini`的`[defaults]`段中，必须指定`profile-script`路径，以便KFS服务启动时加载环境变量。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

> **验证方法**：执行 `fspm validate`（整行不带参数）。若输出无错误提示，说明配置文件语法正确。

### 2.2 目录结构与数据路径规划 (`dataPath`)
KFS需要独立的目录存储运行数据和日志。在HA配置中，`dataPath`用于指定集群元数据和状态存储位置。

**预期结果**：指定目录存在且拥有正确的读写权限。

```bash
# 创建数据目录
mkdir -p /opt/kfs/data
chown -R kfs:kfs /opt/kfs/data
```

在HA包的`conf`目录下，需创建`config.properties`文件，其中`dataPath`应指向上述目录。

```properties
# config.properties (HA包conf目录)
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ **警告**：`dataPath`路径必须与`config.properties`中配置的相对路径一致，否则HA选主时将无法持久化状态，导致脑裂或数据不一致。

## 3. 配置步骤：核心参数详解

### 3.1 基础连接与角色定义
在`flysync.ini`中，通过`[service_name]`段定义具体同步服务。`role`参数至关重要，源端使用`master`，目标端使用`slave`。

**预期结果**：KFS能正确识别源端为数据生产者，目标端为数据消费者。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
datasource-type=mysql
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
```

- `master`：KFS源端服务所在服务器的IP地址。
- `members`：当前服务器IP地址，用于集群内部通信标识。
- `datasource-type`：源端数据库类型（如`mysql`、`kingbase`等）。

### 3.2 网络端口与通信参数
KFS使用多个端口进行通信，需严格区分管理端口与数据端口。

**关键信息**：管控平台默认HTTP端口为8089，服务中心默认端口8090，比对服务默认端口8091。数据同步方面，`rmi-port`默认为11000，`kufl-port`默认为3112。

```ini
[defaults]
rmi-port=11000

[mysql_master]
kufl-port=3112
```

- `rmi-port`：KFS实例的RMI端口号，用于服务间通信。
- `kufl-port`：KFS服务的KUFL端口号，用于捕获数据库日志。

> **验证方法**：执行 `netstat -tlnp | grep -E '11000|3112'`，确认端口处于LISTEN状态。

### 3.3 高可用（HA）集群配置
HA配置涉及源端集群与目标端集群的分离。`repl_ha_local_cluster_*`用于目标端集群，`repl_ha_master_cluster_*`用于源端集群。

**预期结果**：HA集群能正确发现所有节点，并在节点在线数量达到半数以上时正常选主。

```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

- `repl_ha_local_cluster_server_lists`：目标端KFS集群所有机器的nodeId列表。
- `repl_ha_master_cluster_server_lists`：源端KFS集群所有机器的nodeId列表。
- `repl_ha_local_cluster_node_id`：当前机器的nodeId，格式为`IP:PORT::PRIORITY`。

⚠️ **警告**：`repl_ha_local_cluster_server_lists`与`config.properties`中的`nodeLists`必须列出同一集群的全部节点，成员集合完全一致，不得一处1台、另一处2台。

### 3.4 异构同步特殊处理（MySQL示例）
当源端为MySQL时，需启用异构模式以避免字符串解析乱码，并配置同步范围过滤。

**关键信息**：`enable-heterogeneous-master=true`用于避免MySQL解析字符串出现乱码；`property=replicator.filter.replicate.do`用于指定同步范围。

```ini
[mysql_master]
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

- `enable-heterogeneous-master`：开启异构主库支持，解决字符集差异问题。
- `property=replicator.filter.replicate.do`：指定同步的范围，默认解析所有表对象DML，可指定表对象解析或过滤。
- `property=replicator.extractor.dbms.serverId`：源端MySQL与MySQL数据库节点serverId不能重复，必须唯一。

## 4. 验证测试：链路连通性检查

### 4.1 服务启动状态验证
完成配置后，安装KFS并启动服务。

**预期结果**：服务状态显示为`ONLINE`。

```bash
# 安装KFS
fspm install

# 启动服务
replicator start

# 检查服务状态
fsrepctl services
# 或
fsrepctl -service <服务名> status
```

执行后应看到输出中包含 `state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`、`failure_record_file.log`及`replicator-user.log`日志文件。

### 4.2 同步链路连通性测试
使用`fsrepctl wait`命令等待服务达到稳定状态。

**预期结果**：命令超时前返回成功，表明服务已就绪。

```bash
fsrepctl wait -state ONLINE -limit 60
```

> **验证方法**：观察`appliedLastSeqno`是否增长，以及`appliedLatency`是否稳定在合理范围。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS源端和目标端的`role`参数分别应该配置为什么值？
A：源端配置为`role=master`，目标端配置为`role=slave`。

### Q：在MySQL异构同步场景中，如何配置以避免字符串解析乱码？
A：在源端服务配置段中设置`enable-heterogeneous-master=true`，并确保`datasource-mysql-conf`指向正确的my.cnf文件。

### Q：HA集群模式下，`repl_ha_local_cluster_node_id`和`repl_ha_master_cluster_group_id`的作用及配置注意事项是什么？
A：`repl_ha_local_cluster_node_id`标识当前节点在目标端集群中的身份；`repl_ha_master_cluster_group_id`标识源端集群组ID。注意事项：目标端local列表放目标集群成员，master列表放源集群成员，两者不得混列；虚拟节点端口应写为-1（如`DB_HOST:-1::0`）仅参与仲裁。

### Q：KFS默认的数据同步端口（RMI/KUFL）与管理平台端口（HTTP/Service）分别是多少？如何避免配置冲突？
A：数据同步端口RMI默认为11000，KUFL默认为3112；管理平台端口HTTP默认为8089，服务中心8090，比对服务8091。避免冲突的方法是在`flysync.ini`和防火墙策略中明确区分这两组端口，不要将数据端口配置为8089等管理端口。

### Q：如果希望只同步特定数据库或表，应使用哪个`property`参数进行过滤配置？
A：使用`property=replicator.filter.replicate.do`参数。例如`property=replicator.filter.replicate.do=flysync.*`表示同步flysync库下的所有表。

### 5.2 运维最佳实践建议

💡 **建议**：在配置HA集群时，务必保证`repl_ha_local_cluster_server_lists`与`config.properties`中的`nodeLists`内容完全一致。任何一处节点数量的不一致都可能导致HA选主失败或脑裂。

💡 **建议**：恢复参数默认值为`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的100/10s/300s仅为示例值，生产环境建议根据网络稳定性调整，避免频繁重试导致日志堆积。

💡 **建议**：定期清理`fsrepsvc.log`等日志文件，避免磁盘占满导致服务异常。可使用日志轮转工具（如logrotate）进行管理。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
