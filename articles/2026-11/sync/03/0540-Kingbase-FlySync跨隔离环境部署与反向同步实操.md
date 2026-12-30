# Kingbase FlySync跨隔离环境部署与反向同步实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师在存在<strong>网络隔离装置（如单向通信光闸、防火墙、物理隔离网络）</strong>的复杂环境下，完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的部署与同步链路打通。适用场景包括数据从内网（隔离区A）单向同步至外网（隔离区B），或在严格管控下实现双向同步。

**核心结论**：KFS 原生支持跨隔离拓扑。关键在于网络层需开放 KFS 管理端口及数据同步端口，且单向光闸需确保允许从源端向目标端的特定协议流量通过。在隔离环境中，建议采用“源端 KFS 采集 -> 目标端 KFS 应用”的单向链路，或两端独立部署实现双向同步。

## 1. 环境准备

在隔离环境中部署 KFS，网络连通性是首要前提。

1.  **网络策略检查**：确认源端与目标端之间的防火墙或光闸已放行 KFS 通信所需的 TCP 端口。
    *   **管控平台**：默认端口 8089
    *   **服务中心**：默认端口 8090
    *   **比对服务**：默认端口 8091
    *   **HA 示例端口**：8081（注：此为示例端口，实际需根据 `flysync.ini` 配置确认）
    *   **RMI/JMX 端口**：11000/11001
    *   **KUFL 端口**：3112
    *   ⚠️ **警告**：严禁将 8088 写为默认端口；若使用自定义端口，请确保两端网络策略同步更新。

2.  **系统依赖**：确保两端操作系统兼容，并安装必要的 Java 运行环境（若 KFS 版本依赖）。
3.  **数据库账号**：源端数据库账号需具备 CDC（变更数据捕获）读取权限；目标端账号需具备 DML 写入权限。

## 2. 安装部署

KFS 的安装链路遵循标准命令行形态。请在安装用户 `$HOME` 目录下操作。

1.  **解压安装包**：
    ```bash
    tar -zxvf kfs-installer.tar.gz
    ```

2.  **编写配置文件**：在安装用户 `$HOME` 下创建 `flysync.ini`。
    *   对于**反向隔离/单向同步**场景，源端主要配置 Extract，目标端配置 Replicator。
    *   若涉及 HA，需在 `flysync.ini` 中配置 HA 集群参数。

3.  **执行校验与安装**：
    ```bash
    # 校验配置完整性
    fspm validate

    # 执行安装
    fspm install
    ```

4.  **部署 License**：
    将 `license.dat` 复制到安装目录 `install-directory` 下。

5.  **启动服务**：
    ```bash
    replicator start
    ```

6.  **验证服务状态**：
    执行以下命令，确认服务状态为 `ONLINE`。
    ```bash
    fsrepctl services
    # 或
    fsrepctl -service <服务名> status
    ```
    **预期结果**：输出中应包含 `state: ONLINE`。

## 3. 配置步骤

在隔离环境中，精准配置同步范围是避免网络拥塞和安全风险的关键。

### 3.1 源端配置（Extract/Collector）

在源端 `flysync.ini` 中配置数据源及同步范围。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 源端 HA 集群配置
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

# 关键：指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

**关键步骤**：`property=replicator.filter.replicate.do` 用于指定同步范围。例如 `flysync.*` 表示同步 `flysync` 库下的所有表 DML。**在隔离环境中，强烈建议仅同步必要数据**，以减少光闸流量压力。

### 3.2 目标端配置（Replicator）

在目标端 `flysync.ini` 中配置接收源端数据。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端 HA 集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100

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

**HA 节点格式注意**：节点地址格式为 `IP:PORT::PRIORITY`。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

### 3.3 HA 集群配置（config.properties）

若启用 HA，需在 HA 包 `conf` 目录下配置 `config.properties`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ **警告**：`nodeId`、`nodeLists`、`groupId`、`dataPath` 仅出现在 `config.properties` 中。`flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*`（目标端）和 `repl_ha_master_cluster_*`（源端），两边不得互换，也不得将源端和目标端机器混入同一个 local 列表。

## 4. 验证测试

配置完成后，按以下步骤验证同步链路是否穿透隔离装置。

1.  **连通性验证**：
    在源端 KFS 所在服务器，尝试 telnet 或 nc 测试目标端 KFS 管理端口（如 8089/8090）的连通性。
    ```bash
    nc -zv <目标端IP> 8089
    ```
    **预期结果**：连接成功，无超时或拒绝错误。

2.  **同步链路验证**：
    *   在源端数据库插入测试数据。
    *   观察目标端数据库是否实时出现该数据。
    *   检查 KFS 日志文件（`fsrepsvc.log`、`replicator-user.log`）。
    **预期结果**：日志中应显示 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持低位。

3.  **隔离装置日志检查**：
    检查光闸或防火墙日志，确认无阻断记录。

## 5. 常见问题

### Q：在单向光闸环境下，KFS 的数据流向是否受限？如何配置？
A：KFS 支持单向通信光闸。配置时需确保源端 Extract 能够访问目标端 Replicator 的管理端口（如 8081）。若光闸仅允许单向流量，需配置源端为主动发起方，目标端被动接收，并确保光闸放行该方向的 TCP 连接。

### Q：如何配置 KFS 仅同步特定表，避免在隔离网络中传输大量无用数据？
A：使用 `property=replicator.filter.replicate.do` 参数。例如，配置值为 `flysync.*` 可同步 flysync 库下所有表的 DML；若需更细粒度，可指定具体表名或字段，利用正则表达式进行过滤。

### Q：部署 KFS HA 集群时，节点地址配置格式是什么？优先级有何作用？
A：节点地址格式为 `IP:PORT::PRIORITY`。优先级用于在多个节点可用时决定主备切换或负载分担的权重，确保在隔离网络中节点识别和故障转移的正确性。

### Q：双向同步在隔离环境中如何实现？是否需要两端都安装 KFS？
A：是的，双向同步需要在两个数据库系统中分别搭建 KFS，使它们互相作为对方的目标服务器。在隔离环境中，需确保双向网络策略均开放，或配置两个独立的单向同步链路。

### Q：配置完成后，如何快速验证同步链路是否穿透了防火墙/光闸？
A：在源端插入测试数据，检查目标端数据库是否出现该数据。同时，检查 KFS 管理界面（端口 8081 等）的日志，确认无网络超时或连接拒绝错误；检查网络设备日志确认流量未被阻断。

## 6. 最佳实践

💡 **建议**：在隔离环境下，遵循**同步范围最小化原则**。通过 `property=replicator.filter.replicate.do` 精确指定同步模式、表或字段，避免全量同步导致光闸带宽占满或引发安全审计风险。同时，启用 KFS 监控告警，实时关注 `appliedLatency` 和 `state` 变化，以便在隔离网络波动时快速响应。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
