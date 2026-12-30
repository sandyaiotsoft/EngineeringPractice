# Kingbase FlySync高可用故障自动切换实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/205492ad-a7f7-4b44-99a7-84ed0ce1a352.webp)

本文旨在指导运维工程师与DBA完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在高可用数据库环境下的部署与故障自动切换验证。KFS 具备强大的故障自动恢复与断点续传能力，当底层数据库发生主备集群切换或重启时，KFS 能够识别目标端变化，并自动从断点处继续同步，无需人工干预重置链路。本指南基于官方技术资料，提供从环境准备、配置验证到故障模拟的实操步骤。

## 1. 操作目标与适用环境

本章节明确操作目标，确保读者理解 KFS 在异构数据同步场景下的高可用价值。

**操作目标**：
- 掌握 KFS 在高可用数据库环境下的标准部署流程。
- 验证 KFS 在底层数据库主备切换、进程中断等故障场景下的**自动恢复与断点续传能力**。
- 熟悉故障排查命令与日志分析方法，确保生产环境同步链路的稳定性。

**适用环境**：
- 已部署 KFS 的企业版环境。
- 底层数据库为支持主备切换的集群环境（如多种主流关系型数据库主备集群）。
- 网络环境稳定，源端与目标端之间连通性正常。

## 2. 环境准备

在开始安装前，需确保基础环境满足 KFS 运行要求，避免因系统依赖缺失导致同步服务启动失败。

**步骤 1：检查操作系统与内核参数**
确认操作系统版本（如 CentOS/RHEL 系列）及内核参数符合 KFS 运行要求。重点关注文件句柄限制（`ulimit -n`）和内存分配。

**步骤 2：准备依赖组件**
确保 JDK 环境已安装且版本兼容，底层数据库客户端驱动（JDBC/OCI等）已就绪。
⚠️ **警告**：确保目标端无敏感测试数据，或已做好备份。后续验证可能涉及数据重置或同步链路中断，需确保数据安全性。

**步骤 3：验证数据库连通性**
使用命令行工具测试源端与目标端数据库的网络连通性及账号权限。
```bash
# 示例：测试源端数据库连通性
telnet <source_db_ip> <source_db_port>
```
**预期结果**：端口连通，且专用同步账号能成功登录数据库。

## 3. 安装部署

KFS 的安装采用标准命令行形态，需严格遵循解压、配置、校验、安装、启动的顺序。

**步骤 1：解压安装包**
在安装用户 $HOME 目录下解压 KFS 安装包。
```bash
tar -zxvf kingbase_flysync.tar.gz
```
**预期结果**：生成 `kfserver` 或类似目录结构，包含 `bin`、`conf`、`lib` 等子目录。

**步骤 2：创建同步用户并配置权限**
在源端和目标端数据库创建专用的同步账号（如 `sync_user`），并赋予 CDC 读取权限。
**预期结果**：账号创建成功，具备读取源端日志/归档的权限。
**验证方法**：使用新账号登录数据库，执行 `SELECT 1` 成功。

## 4. 配置步骤（高可用适配）

配置是 KFS 实现高可用的核心。需正确配置 `flysync.ini` 以启用故障自动恢复机制。

**步骤 1：编写 flysync.ini 配置文件**
在安装用户 $HOME 下创建 `flysync.ini`。必须包含 `[defaults]` 及源/目标端服务段。
⚠️ **警告**：修改配置文件前务必备份原文件。配置错误可能导致服务无法启动或同步异常。

关键配置示例：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置，确保 local 与 master 列表正确区分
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 断点续传与恢复参数配置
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
**预期结果**：配置文件语法正确，HA 集群节点列表完整。

**步骤 2：配置 HA 集群属性**
在 HA 包的 `conf` 目录下创建 `config.properties`，仅包含四个关键键。
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
**验证方法**：确保 `nodeId` 与 `nodeLists` 中的集群成员集合一致，且与 `flysync.ini` 中的 HA 配置对应。

**步骤 3：校验与安装**
执行校验命令，确保配置无误后安装服务。
```bash
# 校验配置
fspm validate

# 安装服务
fspm install
```
**预期结果**：`fspm validate` 输出校验通过信息；`fspm install` 成功生成 profile 脚本。

**步骤 4：启动服务**
复制 license.dat 到安装目录，并启动同步服务。
```bash
# 复制许可证
cp license.dat /opt/kfs/install/

# 启动服务
replicator start
```
**预期结果**：服务启动成功。
**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

## 5. 验证测试（故障自动切换实操）

本章节通过模拟真实故障场景，验证 KFS 的自动恢复能力。

**测试场景 1：模拟数据库主备切换**
1. 使用底层数据库管理工具（如 `srvctl`）执行主备切换命令，使原 Standby 变为 Primary。
2. **预期结果**：数据库角色互换，原 Primary 变为 Standby。
3. **验证方法**：
   - 观察 KFS 日志（`fsrepsvc.log`），确认是否出现短暂的连接断开警告（正常现象）。
   - 确认 KFS 进程未退出，且在数秒/数十秒内自动重新连接并恢复同步。
   - 检查目标端新数据是否持续写入，证明**断点续传生效**。

**测试场景 2：模拟同步软件进程中断**
1. 执行 `kill -9 <kfserver_pid>` 强制终止同步进程。
2. 重新启动服务：`replicator start`。
3. **预期结果**：服务重启成功。
4. **验证方法**：
   - 检查日志，确认 KFS 从上次检查点（Checkpoint）恢复，而非全量重置。
   - 对比源端与目标端最新 SCN/LSN，确认一致性。
   - 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全上线。

## 6. 常见问题

### Q：主备切换后，KFS 一直报错“Connection Refused”，如何处理？
A：检查 VIP 是否漂移，确认 KFS 配置的数据库地址是否指向了新的 Primary 节点或使用了支持漂移的连接方式（如服务名）。

### Q：断点续传失败，数据出现重复怎么办？
A：KFS 通常具备幂等性。若出现重复，需检查目标端表结构是否一致，或手动清理重复数据后重启同步。

### Q：如何确认当前同步链路处于“自动恢复”状态？
A：查看日志中是否包含“Resuming from checkpoint”或类似恢复标识，且 `state` 为 `ONLINE`。

### Q：底层数据库重启后，KFS 需要手动干预吗？
A：通常不需要，KFS 具备数据库重启后的断点续传能力，等待其自动重连即可。

### Q：配置文件中哪些参数影响故障恢复速度？
A：参考 `flysync.ini` 中的 `repl_auto_recovery_max_attempts`（最大尝试次数）、`repl_auto_recovery_delay_interval`（重试间隔）和 `repl_auto_recovery_reset_interval`（重置间隔）。默认值分别为 30、60s、300s。

## 7. 最佳实践

💡 **建议**：将 KFS 的监控日志（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`）接入统一监控平台，重点关注“连接断开”和“重连成功”事件。

💡 **建议**：在生产环境主备切换演练前，务必在测试环境验证断点续传功能，确保数据一致性。

💡 **建议**：定期清理 KFS 的临时日志文件，避免磁盘占满导致同步中断。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
