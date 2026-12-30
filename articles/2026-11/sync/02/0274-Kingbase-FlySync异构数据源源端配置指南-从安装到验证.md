# Kingbase FlySync异构数据源源端配置指南：从安装到验证

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款面向异构数据源的实时数据同步软件/数据集成平台，独立于数据库运行。本文档旨在指导运维工程师完成 KFS 源端服务的安装、配置及验证。操作环境假设为 Linux 系统，KFS 版本以实际安装为准。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将 **多种主流关系型数据库、开源数据库、云数据库及消息队列** 中的数据实时同步至目标端的场景。KFS 支持基于 PostgreSQL、MariaDB、SQLServer 等多种主流数据库作为源端的数据同步配置。

### 1.2 前置条件
- 已获取 KFS 软件安装包。
- 源端数据库已开启必要的日志模式（如 PG 的 WAL，MySQL 的 Binlog，SQLServer 的 Log 等，具体依据源库官方文档配置）。
- 确保源端数据库与 KFS 服务器之间网络互通。

## 2. 环境准备

### 2.1 系统要求与依赖
确保操作系统满足 KFS 运行所需的最低资源要求。安装用户需具备对安装目录的读写权限。

### 2.2 前置检查清单
- 检查端口占用：确保默认端口未被其他进程占用。
- 检查防火墙：开放 KFS 服务端口及源端数据库端口。

## 3. 安装部署

### 3.1 安装目录与环境变量配置
解压安装包后，在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```

- `install-directory`：同步服务安装目录。
- `profile-script`：环境变量文件路径。
- `rmi-port`：KFS 实例的 RMI 端口号，默认为 11000。
- `kufl-port`：指定 KFS 服务的 KUFL 端口号，默认 3112，用户可自行定义。

**预期结果**：配置文件写入成功，安装目录 `/opt/kfs/install` 已创建。

### 3.2 服务角色初始化
执行校验命令，确保配置无误。

```bash
fspm validate
```

**预期结果**：校验通过，无报错信息。

随后执行安装命令：

```bash
fspm install
```

**预期结果**：服务安装完成，环境变量已写入 `profile-script` 指定的文件中。

⚠️ **警告**：复制 `license.dat` 到 `install-directory` 目录下，确保授权文件路径正确，否则服务无法启动。

## 4. 配置步骤

### 4.1 核心连接参数配置 (`replication-*`)
在 `flysync.ini` 中配置源端服务段。以 `[mysql_master]` 为例，服务名可自行定义，建议全部小写。

```ini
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
```

- `role`：指定 KFS 同步服务的角色，**源端使用 `master`，目标端使用 `slave`**。
- `master`：KFS 源端服务所在服务器的 IP 地址。
- `members`：当前服务器的 IP 地址。
- `replication-host`：源端数据库的 IP 地址。
- `replication-port`：源端数据库的端口号。
- `replication-user`：源端数据库用户。
- `replication-password`：源端数据库用户密码。
- `datasource-type`：源端数据库类型。
- `datasource-mysql-conf`：数据库配置文件路径。

**预期结果**：源端服务配置完成，能够识别源端数据库类型。

### 4.2 数据源类型识别 (`datasource-*`)
`datasource-type` 用于 KFS 识别异构数据库类型。不同数据库类型需配置对应的参数，如 MySQL 需配置 `datasource-mysql-conf`。

### 4.3 同步范围与过滤配置
KFS 解析 DML 时，默认会解析所有表对象的 DML 语句。通过以下参数指定同步范围：

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

- `property=replicator.filter.replicate.do`：指定同步的范围。上述实例配置 `flysync.*` 表示同步 `flysync` 库下面的所有表的 DML。

**预期结果**：KFS 仅同步指定库或表的数据变更。

### 4.4 高可用 (HA) 源端特殊配置 (可选)
若需部署 HA 模式，需在 `flysync.ini` 的 `[defaults]` 段中增加 HA 相关配置。

```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

- `repl_ha_cluster_mode`：是否启用 HA 模式，设为 `true`。
- `repl_ha_local_cluster_*`：目标端集群配置。
- `repl_ha_master_cluster_*`：源端集群配置。

⚠️ **警告**：HA 至少 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点 nodeId 的端口写 -1（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。未达到半数节点在线时 HA 不会选主。

**预期结果**：HA 集群配置完成，节点信息正确。

## 5. 验证测试

### 5.1 服务状态验证
启动 KFS 服务：

```bash
replicator start
```

检查服务状态：

```bash
fsrepctl services
# 或
fsrepctl -service <服务名> status
```

**预期结果**：执行后应看到 `state: ONLINE`。KFS 同步状态只用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 观察，不得使用 `running/active/UP` 等非标准状态。

### 5.2 链路连通性验证
在源端数据库执行 DML 操作，观察目标端数据库是否有相应变化。同时检查日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 是否有连接成功及同步记录。

**预期结果**：源端数据变更实时反映至目标端，日志无报错。

## 6. 常见问题

### 6.1 端口冲突处理
**Q: KFS 源端服务的 `kufl-port` 和 `rmi-port` 默认是多少？可以修改吗？**
A: `kufl-port` 默认是 3112，`rmi-port` 默认是 11000。用户可以自行定义，但需确保与配置文件中其他相关设置保持一致，且端口未被占用。

### 6.2 数据库 ID 冲突处理
**Q: 配置中 `property=replicator.extractor.dbms.serverId` 冲突怎么办？**
A: 源端 MySQL 与 MySQL 数据库节点 `serverId` 不能重复，必须唯一。如遇到与数据库冲突，可通过修改该参数来解决。

### 6.3 字符集乱码问题
**Q: 异构同步中遇到 MySQL 字符串乱码如何解决？**
A: 在配置中设置 `enable-heterogeneous-master=true` 来避免 MySQL 解析字符串出现乱码。

### 6.4 同步范围未生效
**Q: 如何指定 KFS 只同步特定的数据库或表？**
A: 通过配置 `property=replicator.filter.replicate.do`，例如 `flysync.*` 表示同步 `flysync` 库下的所有表。

### 6.5 HA 模式下连接失败
**Q: HA 模式下源端无法加入集群？**
A: 检查 `nodeId`、`nodeLists`、`groupId` 及网络连通性。确保 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 成员集合完全一致，不得混列源端和目标端机器。

## 7. 最佳实践

💡 **建议**：
1. **端口规划**：避免使用默认端口或确保防火墙开放，防止端口冲突导致服务启动失败。
2. **权限最小化原则**：`replication-user` 应具备 CDC 读取权限，而非 DBA 权限，以保障数据库安全。
3. **配置一致性**：HA 模式下，源端和目标端的 `property=ha.KVPrefix` 需保持一致，确保存储时前缀判断正确。
4. **服务命名**：服务名 `[mysql_master]` 建议全部小写，便于统一维护和管理。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
