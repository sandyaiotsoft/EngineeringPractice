# Kingbase FlySync 高可用集群部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/67d0e089-6e91-469e-bc11-36ddf1fe60a3.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的高可用（HA）集群部署。通过正确配置 `config.properties` 和 `flysync.ini` 参数，建立具备自动故障转移能力的同步链路。操作前请确保源端与目标端网络互通，并已获取有效的授权文件。

## 1. 操作目标与环境准备

### 1.1 操作目标
建立至少包含 **2台物理机/虚拟机** 的 KFS HA 集群。其中一台作为源端集群节点，另一台作为目标端集群节点。配置需满足 **半数以上节点在线** 方可进行主节点选举，确保在单点故障时服务不中断。

### 1.2 环境要求与前置检查
*   **操作系统**：Linux（CentOS 7+/Ubuntu 18.04+）。
*   **JDK版本**：建议 JDK 8 或 JDK 11，确保 `java` 命令在环境变量中可用。
*   **端口规划**：
    *   **管控平台**：默认 8089（自定义端口需同步修改）。
    *   **服务中心**：默认 8090。
    *   **比对服务**：默认 8091。
    *   **RMI/JMX**：默认 11000/11001。
    *   **KUFL通信**：默认 3112/3113。
    *   ⚠️ **注意**：示例中出现的 8081 仅为 HA 节点通信的示例端口，**严禁**将其视为官方默认端口。实际部署中，请在 `IP:PORT::PRIORITY` 格式中指定实际可用的自定义端口，并确保防火墙已放行。

## 2. KFS HA 安装部署概览

### 2.1 部署架构说明
KFS HA 采用主备（Master-Slave）集群模式。源端集群负责捕获数据变更，目标端集群负责应用变更。
*   **源端集群**：由 `repl_ha_master_cluster_*` 参数定义。
*   **目标端集群**：由 `repl_ha_local_cluster_*` 参数定义。
*   **虚拟节点**：若需参与仲裁但不承载同步任务，端口号应设置为 `-1`（如 `DB_HOST:-1::0`）。

### 2.2 安装步骤与验证
1.  **解压安装包**：将 KFS 安装包解压至指定目录。
2.  **生成配置**：在安装用户 `$HOME` 下生成 `flysync.ini`。
3.  **校验配置**：执行 `fspm validate`（整行不带参数）。
    *   ✅ **预期结果**：输出 `Validation passed` 或类似成功提示，无报错信息。
4.  **安装服务**：执行 `fspm install`。
    *   ✅ **预期结果**：服务注册成功，配置文件写入 `install-directory/conf`。
5.  **部署授权**：将授权文件复制到 `install-directory` 根目录。
6.  **启动服务**：执行 `replicator start`。
    *   ✅ **预期结果**：服务启动无报错。
7.  **状态检查**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
    *   ✅ **预期结果**：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 3. HA 核心配置详解

### 3.1 config.properties 关键参数配置
此文件位于 HA 包 `conf` 目录下，仅包含四个核心键值对，决定集群身份。

```properties
# 数据存放路径
dataPath=../data
# 集群唯一标识
groupId=kfsha_target
# 当前节点ID：IP:端口::优先级
nodeId=DB_HOST:8081::100
# 集群节点列表：所有成员节点ID，用逗号分隔
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   **nodeId**：格式为 `IP:PORT::PRIORITY`。**8081 仅为示例端口**，请替换为实际规划端口。优先级数值越高，越优先成为主节点。
*   **nodeLists**：必须列出集群内 **所有** 节点（包括参与选主的虚拟节点）。**源端和目标的 nodeLists 必须严格一致**，不得混列。
*   **虚拟节点**：若使用不参与选主的仲裁节点，端口写 `-1`，如 `DB_HOST:-1::0`。

### 3.2 fspm 配置与节点通信设置
`flysync.ini` 位于 `$HOME` 下，定义数据源、目标及 HA 集群成员。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 开启HA模式
repl_ha_cluster_mode=true
# 目标端集群配置（当前节点所属集群）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置（上游数据源集群）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
# 源数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 启用异构主库支持
enable-heterogeneous-master=true
# 过滤规则：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，需根据网络调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
# 目标数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

*   **HA 列表一致性**：`repl_ha_local_cluster_server_lists` 必须与 `config.properties` 中的 `nodeLists` 成员完全一致。`repl_ha_master_cluster_server_lists` 定义上游源集群成员。
*   **自动恢复参数**：
    *   `repl_auto_recovery_max_attempts`：最大重试次数。默认 30 次。
    *   `repl_auto_recovery_delay_interval`：重试间隔。默认 60 秒。
    *   `repl_auto_recovery_reset_interval`：重置间隔。默认 300 秒。
    *   ⚠️ **警告**：知识库中提到的 100 次/10 秒为示例值，**严禁**直接作为生产默认值。请根据实际网络抖动情况调整，避免频繁切换导致脑裂。

## 4. 验证测试与故障排查

### 4.1 HA 链路验证方法
1.  **启动检查**：执行 `fsrepctl wait -state ONLINE -limit 30`。
    *   ✅ **预期结果**：30 秒内返回 `ONLINE` 状态。
2.  **状态监控**：执行 `fsrepctl status`。
    *   ✅ **预期结果**：查看 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在毫秒级。
3.  **故障切换模拟**：
    *   停止当前主节点服务。
    *   观察日志 `fsrepsvc.log`，确认新主节点被选举并进入 `ONLINE` 状态。
    *   验证数据同步是否继续，`appliedLastSeqno` 是否继续增长。

### 4.2 常见问题与解决方案

### Q: KFS HA 部署中，`config.properties` 里的端口号必须使用 8081 吗？
A: 不，8081 仅为示例。根据规则，8080/8081 不得视为默认值。请根据实际网络规划和防火墙策略，在 `IP:PORT::PRIORITY` 中指定可用的自定义端口。

### Q: 如何确认 KFS 已成功进入 HA 模式？
A: 检查 `config.properties` 中 `repl_ha_cluster_mode` 是否设为 `true`，并观察日志中是否有节点选举或心跳同步相关的信息。

### Q: `repl_auto_recovery_max_attempts` 设置过大会有什么影响？
A: 该参数控制自动恢复的最大尝试次数。设置过大可能导致在故障未彻底解决时频繁重试，增加系统负载；设置过小可能导致故障恢复失败。建议根据网络稳定性调整，示例值为 100。

### Q: 节点优先级（PRIORITY）在 `nodeLists` 中如何生效？
A: 格式为 `IP:PORT::PRIORITY`。数值越高，优先级越高，在故障切换时更有可能被选为主节点。需确保各节点优先级配置不冲突或符合预期。

### Q: 部署 KFS HA 需要哪些特定的数据库版本支持？
A: 具体兼容性矩阵缺失。建议查阅 Kingbase FlySync 官方发布的《兼容性列表》，确认源端和目标端数据库版本是否在支持范围内，避免版本不兼容导致的同步失败。

## 5. 最佳实践与注意事项

💡 **建议**：
1.  **配置备份**：每次修改 `flysync.ini` 或 `config.properties` 前，务必备份原文件。
2.  **监控延迟**：定期检查 `appliedLatency`。若延迟持续升高，检查网络带宽或目标端数据库写入性能。
3.  **避免切换期变更**：在主备切换期间，避免进行大规模数据导入或复杂查询，以减少同步压力。
4.  **日志审计**：定期归档 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，便于故障追溯。
5.  **端口安全**：确保 11000/11001、3112/3113 及自定义 HA 端口仅对可信 IP 开放，防止未授权访问。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
