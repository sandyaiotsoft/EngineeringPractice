# Kingbase FlySync对接SQL Server Always On集群配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5bf9cf2a-b588-43d4-b420-9d5c43bb8795.webp)

本文旨在为运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>对接 SQL Server Always On 集群的高可用（HA）部署与配置指南。通过本指南，您将掌握 KFS HA 集群的参数配置、与 SQL Server 变更数据捕获（CDC）的对接逻辑，以及故障切换后的数据一致性保障方案。

**适用环境**：
- **源端**：SQL Server Always On 集群（多节点）
- **目标端**：多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等）
- **KFS 版本**：支持 HA 部署及 SQL Server CDC 功能的版本

## 1. 操作目标

### 1.1 核心目标
实现 KFS 高可用集群与 SQL Server Always On 集群的无缝对接。重点解决 KFS HA 集群的内部通信参数配置、源端 CDC 捕获配置，以及当 SQL Server 发生主备切换时，KFS 如何确保持续同步且不丢数据。

### 1.2 关键能力确认
**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 支持将 SQL Server Always On 集群作为源端。KFS 利用 SQL Server Agent 中的捕获作业进行变更数据捕获。当集群发生故障切换后，KFS 可以通过在新主节点上进行相关配置，从而保证 KFS 能从新正常解析，并且不丢数。

## 2. 环境准备

### 2.1 网络与端口规划
在开始配置前，必须明确 KFS 各组件的端口分配，避免冲突。

- **HA 集群内部通信端口**：**8081**（示例值，用于节点间心跳与选举，格式如 `IP:8081::优先级`）。
- **管控平台默认端口**：**8089**（HTTP 访问）。
- **服务中心默认端口**：**8090**。
- **比对服务默认端口**：**8091**。

⚠️ **警告**：请勿将 `8081` 误认为是管控平台默认端口。不得作为默认端口配置。请确保防火墙放行上述端口，特别是 HA 内部通信端口。

### 2.2 前置检查清单
- [ ] SQL Server Always On 集群已就绪，且当前主节点可正常读写。
- [ ] SQL Server 已开启事务日志备份及 CDC 相关权限配置。
- [ ] 确认 KFS 安装介质已就绪，各节点时间同步正常（NTP）。
- [ ] 确认 KFS 各节点间、KFS 与 SQL Server 各节点间网络互通。

## 3. 安装部署

### 3.1 KFS HA 集群安装
按照标准命令行形态，在多个节点安装 KFS 软件。

1. **解压安装包**：
   ```bash
   tar -zxvf kfs-installer.tar.gz
   ```
2. **初始化配置**：在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. **执行安装**：
   ```bash
   fspm validate
   fspm install
   ```
4. **部署 License**：
   ```bash
   cp license.dat <install-directory>/
   ```
5. **启动服务**：
   ```bash
   replicator start
   ```

**预期结果**：各节点 KFS 服务状态正常，但尚未形成集群。

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

## 4. 配置步骤

### 4.1 配置 KFS HA 集群模式
KFS 的 HA 集群配置涉及特定参数及端口。需在 `flysync.ini` 中启用 HA 模式并配置节点列表。

**关键参数说明**：
- `repl_ha_cluster_mode`：设为 `true`，开启 HA 集群模式。
- `repl_ha_local_cluster_server_lists`：配置目标端集群所有机器的 nodeId。
- `repl_ha_master_cluster_server_lists`：配置源端集群所有机器的 nodeId。

**操作命令/配置示例**：
在 `flysync.ini` 的 `[defaults]` 段中添加或修改以下参数：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

**注意**：
1. 此处使用的 **8081** 端口为 HA 集群内部节点间通信端口，**非**管控平台默认端口（8089）。
2. `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
3. 目标端 local 列表放目标集群成员，master 列表放源集群成员，两者不得混列。

**预期结果**：KFS 识别集群节点，并建立内部心跳连接。

**验证方法**：
查看日志文件 `fsrepsvc.log`，确认无 HA 通信错误，各节点状态显示为集群成员。

### 4.2 配置 SQL Server Always On 源端同步
在 KFS 管控平台创建同步任务，源端类型选择 SQL Server。

1. 指向 SQL Server Always On 的**当前主节点**地址。
2. 启用 CDC 捕获，指定 KFS 通过 SQL Server Agent 作业捕获变更。
3. 配置 `flysync.ini` 中对应源端段的参数：

```ini
[sqlserver_source] # 此处段名仅为示例，实际应根据源端类型命名
role=master
master=DB_HOST # SQL Server 当前主节点 IP
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST # SQL Server 实际 IP
replication-port=1433 # SQL Server 实际端口
replication-user=sync_user
replication-password=<占位符>
datasource-type=sqlserver # 实际应为 sqlserver
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**预期结果**：KFS 成功连接 SQL Server 主节点，并开始捕获初始数据。

**验证方法**：
在 KFS 监控界面查看源端连接状态为“正常”，且 CDC 作业运行中。检查日志 `replicator-user.log` 确认无连接错误。

## 5. 验证测试

### 5.1 基础同步验证
- **操作**：在 SQL Server 主节点插入测试数据。
- **预期结果**：目标端数据库在秒级内同步到相同数据。
- **验证方法**：比对源端与目标端数据记录数及内容。

### 5.2 HA 集群故障切换验证（核心场景）
当 SQL Server Always On 发生主备切换时，需执行以下操作：

1. **模拟切换**：在 SQL Server 管理工具中执行故障切换，原备用节点变为主节点。
2. **更新 KFS 配置**：在 KFS 管控平台中，**更新同步任务的源端地址**，指向新的主节点。
3. **重启/重载任务**：利用 KFS 的断点续传能力，重启同步任务。

**预期结果**：
- KFS 成功连接新主节点。
- 同步从故障切换前的断点继续，**无数据丢失**。
- KFS HA 集群内部自动选举或恢复，保障 KFS 自身高可用。

**验证方法**：
1. 检查 KFS 日志，确认无“连接失败”或“日志解析中断”错误。
2. 在 SQL Server 新主节点插入新数据，确认目标端同步正常。
3. 检查 KFS HA 集群状态，确认所有节点健康。

## 6. 常见问题

### Q：KFS HA 节点间通信端口是多少？
A：根据配置示例，HA 集群内部通信使用端口 **8081**（格式如 `IP:8081::优先级`）。请注意，这与管控平台默认端口 8089、服务中心默认端口 8090 不同，请确保防火墙放行 8081 端口用于 HA 内部通信。

### Q：SQL Server Always On 切换后，KFS 会自动切换源端吗？
A：**不会自动切换源端地址**。故障切换后，必须在 KFS 管控平台中手动将同步任务的源端地址更新为新的 SQL Server 主节点。但得益于 KFS 的断点续传机制，更新地址后同步可无缝继续，不丢数据。

### Q：KFS HA 集群支持哪些数据库作为源端？
A：KFS 支持多种异构数据库，包括 Oracle、SQL Server、MySQL 等。对于 SQL Server Always On，需确保源端配置指向当前主节点，并利用 SQL Server Agent 进行 CDC。

### Q：如何验证 KFS HA 集群是否正常工作？
A：检查 `repl_ha_cluster_mode` 是否为 true，并查看日志中是否有节点间心跳通信记录。在管控平台查看集群拓扑图，确认所有节点状态为“在线”。

### Q：如果 KFS 单个节点宕机，同步会中断吗？
A：不会。KFS 支持同步软件故障自动恢复。当单个节点宕机，HA 集群会将任务漂移至其他健康节点继续执行，保证同步链路不中断。

## 7. 最佳实践

💡 **建议**：
1. **配置备份**：每次修改 HA 集群参数（如 `repl_ha_local_cluster_server_lists`）后，务必备份配置文件。
2. **端口管理**：明确区分 HA 内部端口（8081）与管理端口（8089/8090），避免防火墙策略冲突。
3. **切换演练**：在生产环境正式切换 SQL Server Always On 主备前，建议在测试环境先演练 KFS 源端地址更新及断点续传过程，熟悉操作流程。
4. **监控告警**：配置 KFS 对 HA 节点状态及 SQL Server CDC 作业状态的监控告警，以便及时发现连接异常。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
