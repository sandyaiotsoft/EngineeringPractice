# 电科金仓异构数据同步软件Kingbase FlySync（KFS）部署配置与数据库端点指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的部署、基础配置及链路验证。KFS 是一款高性能异构数据同步工具，适用于将多种主流关系型数据库、开源数据库、云数据库及消息队列中的数据实时或批量同步至目标端。本文基于标准命令行形态，提供从环境准备到 HA 集群配置的可执行指南，确保操作过程清晰可控。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是帮助用户在 Linux 环境下快速搭建 KFS 同步服务，完成源端与目标端的连接配置，并验证数据同步链路的连通性与稳定性。适用于异构数据库迁移及实时同步场景。

### 1.2 支持数据库清单
KFS 具备强大的异构兼容能力，其支持矩阵覆盖了多种主流关系型数据库、开源数据库、云数据库及消息队列。根据官方企业版支持矩阵，**目标端明确支持**以下数据库类型及版本：
*   **Oracle**：10g, 11g, 12c, 19c
*   **MySQL**：5.7, 8.0
*   **KingbaseES (KES)**：V7, V8R2, V8R3, V8R6, V9

源端同样支持广泛的异构数据源，具体兼容性建议联系厂商确认或查阅最新支持矩阵文档。

### 1.3 环境准备清单
在开始部署前，请确保满足以下前置条件：
1.  **操作系统**：主流 Linux 发行版（如 CentOS, Ubuntu 等）。
2.  **JDK 环境**：确保已安装兼容版本的 JDK，并配置好 `JAVA_HOME`。
3.  **网络连通性**：KFS 节点与源/目标数据库之间网络互通，且关键端口未被防火墙拦截。
4.  **端口检查**：⚠️ **警告**：部署前务必检查默认端口是否被占用。
    *   **RMI 端口**：默认 **11000**，用于 KFS 实例间的 RMI/JMX 通信。
    *   **Kufl 端口**：默认 **3112**，用于指定 KFS 服务的 Kufl 端口。
    *   **HTTP/管控端口**：需依据具体版本文档确认，注意区分示例端口与默认值，避免冲突。

## 2. 安装部署步骤

### 2.1 下载与解压
获取 KFS 安装包后，将其解压至目标安装目录。建议以普通用户身份执行，避免使用 root 权限带来的安全风险。

```bash
# 示例：解压安装包到指定目录
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

### 2.2 基础服务启动
解压后，需在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，该文件定义了安装路径、端口及数据源连接信息。

1.  **校验配置**：使用 `fspm validate` 命令校验 `flysync.ini` 语法。
2.  **安装服务**：执行 `fspm install` 完成服务注册。
3.  **部署 License**：将 `license.dat` 复制到安装目录。
4.  **启动服务**：执行 `replicator start` 启动同步服务。

**预期结果**：服务进程正常启动，无报错日志。

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，检查输出中是否包含 `state: ONLINE`。

```bash
# 验证服务状态
fsrepctl services
# 预期输出应包含类似以下状态
# state: ONLINE
```

### 2.3 HA 集群节点配置（若适用）
对于高可用场景，需配置 `config.properties` 文件。该文件位于 HA 包的 `conf` 目录下，仅包含四个核心键：`dataPath`、`groupId`、`nodeId` 和 `nodeLists`。

**关键点**：
*   `nodeId` 格式为 `IP:PORT::PRIORITY`。
*   HA 集群至少需要 2 台机器加 1 个可 ping 通的虚拟节点。
*   ⚠️ **警告**：HA 示例中使用的端口（如 8081）仅为文档示例，**不得**直接作为全局默认端口值写入生产配置，请根据实际网络规划自定义端口。

**配置示例**：
```properties
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**验证方法**：
启动 HA 服务后，检查日志 `fsrepsvc.log`，确认节点成功加入集群且状态为 `ONLINE`。

## 3. 关键配置与参数说明

### 3.1 网络端口默认值说明
KFS 的核心通信端口具有明确的默认值，部署时需特别注意：
*   **RMI 端口**：默认 **11000**。用于 KFS 实例的管理与通信。
*   **Kufl 端口**：默认 **3112**。用于指定 KFS 服务的 Kufl 端口。
*   **HTTP/管控端口**：证据中未提供通用默认值，HA 示例中使用 8081 仅为示例。实际部署中，建议查阅具体版本文档或自定义端口，避免与现有 Web 服务冲突。

### 3.2 数据源连接配置
在 `flysync.ini` 中，需为每个数据源配置连接信息。以下是一个典型的 MySQL 源端与 KingbaseES 目标端的配置片段：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 相关配置...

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
# 过滤与属性配置...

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

**注意**：
*   `replication-host` 指向实际数据库 IP。
*   `datasource-type` 需与目标数据库类型匹配。
*   `property=replicator.filter.replicate.do` 用于控制同步范围，而非解析逻辑库。

## 4. 验证测试

### 4.1 连通性验证
在启动同步任务前，需确保 KFS 与管理平台、数据库之间的网络连通性。
*   **验证方法**：使用 `telnet <IP> <Port>` 测试端口连通性，或使用 KFS 内置的连接测试工具（如有）。
*   **预期结果**：端口连通无超时，数据库驱动加载正常。

### 4.2 同步链路验证
创建同步任务后，执行全量或增量同步测试。
*   **预期结果**：数据在源端与目标端保持一致，无报错。
*   **验证方法**：
    1.  查看同步状态：`fsrepctl wait -state ONLINE -limit 60`。
    2.  检查日志：`replicator-user.log` 中应无 `ERROR` 级别日志。
    3.  数据比对：比对源端与目标端的记录数或特定字段值，确保一致性。

## 5. 常见问题 (FAQ)

### Q：部署时提示端口 11000 或 3112 被占用怎么办？
A：修改 `flysync.ini` 或 `config.properties` 中的 `rmi-port` 或 `kufl-port` 为可用端口，并同步更新防火墙策略及数据库白名单。

### Q：HA 集群中 `nodeId` 配置错误导致节点无法加入？
A：检查格式是否为 `IP:PORT::PRIORITY`，确保 IP 可达，端口开放，优先级数值合理。注意 `nodeLists` 必须包含集群内所有节点，且源端与目标端列表不得混淆。

### Q：支持的数据库版本列表中，我的数据库版本不在范围内？
A：参考官方支持矩阵，确认是否需升级数据库或 KFS 版本，或联系技术支持评估兼容性。具体兼容性建议向厂商确认。

### Q：同步任务启动失败，日志显示连接超时？
A：检查源/目标端数据库防火墙、KFS 网络配置及 JDBC 驱动版本是否正确。确保 `replication-host` 和 `replication-port` 配置无误。

### Q：如何确认 KFS 服务已完全启动？
A：查看服务日志末尾是否有 "Server started successfully" 或类似成功标识，并使用 `fsrepctl services` 检查 `state: ONLINE`。

## 6. 最佳实践

### 6.1 端口规划建议
建议自定义非默认端口以避免冲突，并记录在案。特别是 HTTP 管控端口，务必区分文档示例值与生产默认值。

### 6.2 高可用配置检查
定期验证 HA 节点间的心跳通信是否正常。确保 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 配置准确，且节点数量满足半数以上在线要求。

### 6.3 性能调优基础
根据数据量调整同步线程数及缓冲区大小。具体性能指标（如全量搬迁速度）需结合硬件配置进行基准测试，不同环境下的表现可能有所差异。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
