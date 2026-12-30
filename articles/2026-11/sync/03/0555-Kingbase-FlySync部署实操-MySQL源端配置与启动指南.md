# Kingbase FlySync部署实操：MySQL源端配置与启动指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在 MySQL 源端的配置与启动操作。通过本指南，您将掌握如何修改配置文件以连接 MySQL 实例、获取正确的 binlog 偏移量以启动同步，以及启动后的验证方法。KFS 对 MySQL 的增量解析基于 MySQL 主从同步和 binlog 日志机制，KFS 同步程序通过伪装成 MySQL 数据库的从机去获取主数据库的 binlog 日志，通过事件解析获取数据并同步至目标端。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南的核心目标是实现 **KFS** 对 MySQL 数据库的实时数据同步配置。操作范围涵盖源端 MySQL 的必要环境检查、`flysync.ini` 关键参数配置、服务状态重置、以及基于 binlog 偏移量的启动流程。

### 1.2 适用场景与版本限制
本指南适用于 **KFS** 单机及多对一集中部署场景，源端为 MySQL 数据库。
**注意**：KFS 版本序列与数据库产品相互独立。本文基于通用配置逻辑编写，具体兼容性建议参考官方技术资料。

## 2. 前置环境准备

### 2.1 MySQL 源端必要条件检查
在配置 KFS 之前，请确保 MySQL 源端满足以下条件：
1. **开启 Binlog**：MySQL 必须开启 binlog 日志，且格式建议为 `ROW` 模式，以支持增量数据捕获。
2. **网络连通性**：KFS 服务器需能通过网络访问 MySQL 源端的数据库端口。
3. **权限配置**：用于同步的数据库用户需具备 `REPLICATION SLAVE` 权限，以便读取 binlog。

### 2.2 KFS 服务器环境要求
确保 KFS 服务器已解压安装包，并拥有足够的权限执行安装命令。
**关键端口预留**：
- **RMI 端口**：默认 `11000`，用于服务间通信。
- **KUFL 端口**：默认 `3112`，用于日志解析服务。
- **管控平台端口**：默认 `8089`。
- **服务中心端口**：默认 `8090`。
- **比对服务端口**：默认 `8091`。

## 3. KFS 源端配置实操

### 3.1 关键配置文件修改 (`flysync.ini`)
KFS 的核心配置位于 `$HOME/flysync.ini`。在 `[defaults]` 段落下配置基础环境，在源端服务段（如 `[mysql_master]`）配置 MySQL 连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 相关配置，根据实际拓扑填写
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
# 源端 MySQL 连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
# 指定 MySQL 配置文件路径，用于字符集解析
datasource-mysql-conf=/etc/my.cnf
# 解决异构数据库字符串乱码问题
enable-heterogeneous-master=true
# DML 过滤配置，默认同步 flysync 库下所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 唯一标识源端 MySQL 节点，必须与 MySQL 全局 server_id 不重复
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值，实际生产请根据稳定性调整
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

### 3.2 关键参数详解与注意事项
- **`replication-host` / `replication-port`**：分别指定 MySQL 源端的 IP 和端口。**注意**：`replication-port` 通常默认为 `3306`，但若您的 MySQL 使用了非标准端口，请务必修改此处。
- **`datasource-type`**：固定填写 `mysql`。
- **`datasource-mysql-conf`**：指向 MySQL 的 `my.cnf` 或 `my.conf` 文件路径，KFS 依赖此文件解析字符集，避免数据乱码。
- **`property=replicator.extractor.dbms.serverId`**：**关键约束**。此值必须唯一，且不能与 MySQL 源端或其他 KFS 实例的 `server_id` 冲突，否则会导致连接失败或数据错乱。
- **`enable-heterogeneous-master`**：设置为 `true` 以启用异构数据库支持，有效避免 MySQL 解析字符串时出现乱码。
- **`property=replicator.filter.replicate.do`**：用于控制同步范围。默认解析所有表对象的 DML 语句。若需过滤，可指定特定表，如 `flysync.*` 表示同步 `flysync` 库下的所有表。

### 3.3 版本适配与特殊配置
关于 `datasource-version` 的具体填写规范，不同 MySQL 大版本（如 5.7, 8.0）可能有差异，**具体兼容性建议参考官方技术资料**，通常需根据 MySQL 实际大版本填写。
此外，以下参数用于优化 Binlog 解析性能：
- `property=replicator.extractor.dbms.binlog_dir`：值应为安装路径下的 `relay` 目录。
- `property=replicator.extractor.dbms.binlogReadTimeout`：默认值为 `120`（秒），可根据网络延迟情况调整。
- `property=replicator.extractor.dbms.binlog_file_pattern`：默认值为 `mysql-bin`。

## 4. 启动与同步流程

### 4.1 启动前准备：重置与状态检查
若之前已运行 KFS 服务，或首次安装后需清理中间状态，请执行重置命令。
⚠️ **警告**：重置操作会清除中间表和 KUFL 文件，确保当前无重要同步任务在进行。

```bash
# 重置 MySQL 源端服务状态
fsrepctl -service mysql reset -all -y
```

### 4.2 获取 Binlog 偏移量
启动同步前，必须获取 MySQL 当前的 binlog 文件名和偏移量（Position）。请登录 MySQL 源端执行：

```sql
SHOW MASTER STATUS;
```
**预期结果**：
```text
+------------------+----------+--------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+--------------+------------------+-------------------+
| mysql-bin.000016 | 154      |              |                  |                   |
+------------------+----------+--------------+------------------+-------------------+
```
记录 `File`（如 `mysql-bin.000016`）和 `Position`（如 `154`）。

### 4.3 执行 Offline 启动
先以 `offline` 模式启动服务，进行初始化校验，不立即开始同步业务数据。

```bash
replicator start offline
```
**预期结果**：服务启动，日志中无报错，状态为初始化完成。

### 4.4 执行 Online 启动与增量同步
使用 `online` 命令并指定 `-from-event` 参数，从获取的 binlog 偏移量开始同步。

```bash
# 格式：replicator start online -from-event <文件名>:<偏移量>
replicator start online -from-event mysql-bin.000016:154
```

⚠️ **警告**：若进行存量数据迁移，使用主从模式中的从库作为中间库时，**需要临时暂停 MySQL 主从集群的同步**，直到从库数据迁移完成。否则，若业务采用读写分离，会导致从从库查询数据业务获取的数据不及时，或产生数据重复。

## 5. 验证与测试

### 5.1 服务状态验证
执行以下命令检查服务状态。

```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service mysql status
```
**预期结果**：
- 状态显示为 `state: ONLINE`。
- 若状态为 `ERROR`，请检查 `fsrepsvc.log` 或 `replicator-user.log` 日志。
- **注意**：同步状态仅使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 判断，不得使用 `running/active/UP` 等非标准描述。

### 5.2 数据同步链路验证
1. 在 MySQL 源端插入测试数据。
2. 观察目标端数据库，确认数据是否实时同步。
3. 检查 KFS 日志，确认无 `serverId conflict` 或连接超时错误。

## 6. 常见问题 (FAQ)

### Q：启动时报错 "serverId conflict" 怎么办？
A：检查 MySQL 全局 `server_id` 与 KFS 配置中的 `replicator.extractor.dbms.serverId` 是否重复。确保 KFS 配置的 `serverId` 在集群中唯一，且不冲突。

### Q：同步数据出现乱码如何解决？
A：在 `flysync.ini` 的源端配置段中，设置 `enable-heterogeneous-master=true`。同时确认 `datasource-mysql-conf` 指向正确的 MySQL 配置文件。

### Q：如何指定只同步特定库或表？
A：使用 `property=replicator.filter.replicate.do` 参数。例如，`flysync.*` 表示同步 `flysync` 库下的所有表。默认解析所有表对象的 DML 语句。

### Q：启动时 `-from-event` 参数如何获取？
A：在 MySQL 主库执行 `SHOW MASTER STATUS;` 获取当前 binlog 文件名和 Position 值。格式为 `<文件名>:<Position>`。

### Q：存量数据迁移时，如何避免数据重复？
A：确保 `online` 启动时的偏移量晚于存量数据迁移结束时的 MySQL binlog 位置。若使用从库迁移，建议暂停主从同步直到迁移完成。

## 7. 最佳实践

### 7.1 性能与稳定性建议
- **对业务无影响**：KFS 基于数据库增量日志同步，本身对线上业务查询无影响。
- **超时设置**：建议根据网络情况调整 `binlogReadTimeout`（默认 120s）。若网络波动大，可适当增加。
- **恢复参数**：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他值（如 100/10s/300s）为示例值，生产环境请根据稳定性调整。

### 7.2 运维注意事项
- **端口白名单**：确保防火墙放行 `11000/11001`（RMI/JMX）、`3112`（KUFL）、`8089`（管控平台）、`8090`（服务中心）、`8091`（比对服务）。
- **日志监控**：重点关注 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。
- **HA 拓扑**：若启用 HA，需确保至少 2 台机器加 1 个可 ping 通的虚拟节点。未达半数节点在线不切换。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `property=replicator.filter.replicate.do` 控制。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
