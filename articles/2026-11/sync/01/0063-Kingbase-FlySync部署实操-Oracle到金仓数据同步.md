# Kingbase FlySync部署实操：Oracle到金仓数据同步

本文档旨在指导运维工程师在 Oracle ASM（Automatic Storage Management）环境下，完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的部署与配置，实现从 Oracle 到金仓数据库（KingbaseES）的数据同步。

**核心要点**：KFS 支持 Oracle 11g/12c/19c 及 RAC/ASM 架构。在 ASM 环境下，关键在于确保同步用户具备正确的日志读取权限，并正确配置 Extract 进程以访问 ASM 实例中的日志数据。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的目标是搭建一个高可用的 KFS 同步链路，将 Oracle 数据库中的指定表数据实时同步至金仓数据库。在 ASM 环境下，需特别关注日志源的定位与权限配置。

### 1.2 环境要求与前置检查
在开始部署前，请确认以下环境要素：
- **源端**：Oracle 11g/12c/19c，支持 RAC、DataGuard 或 ASM 架构。
- **目标端**：金仓数据库（KingbaseES），版本建议 V9 或以上。
- **网络**：源端与目标端之间网络互通，防火墙需开放 KFS 相关端口。
- **操作系统**：Linux 发行版（如 CentOS 7/8, Ubuntu 18.04/20.04），需满足 KFS 运行环境的内存与磁盘要求。

## 2. KFS 安装部署

### 2.1 安装前准备
1. **下载介质**：从官方渠道获取 KFS 安装包及 License 文件（license.dat）。
2. **创建用户**：在目标服务器创建专用安装用户（如 `kfsadmin`），并设置密码。
3. **目录规划**：确定安装目录，例如 `/opt/kfs/install`。

### 2.2 执行安装与初始化
使用 `kfsadmin` 用户登录服务器，执行以下步骤：

1. **解压安装包**：
   ```bash
   tar -xvf KingbaseFlySync-*.tar.gz -C /opt/kfs/
   ```
   **预期结果**：`/opt/kfs/` 目录下生成解压后的安装文件。

2. **编写配置文件**：
   在安装用户 `$HOME` 目录下创建 `flysync.ini`。此文件是 KFS 的核心配置，需包含源端（Oracle）和目标端（KingbaseES）的连接信息及 HA 集群配置。

   ⚠️ **警告**：配置文件中的密码等敏感信息需妥善保管，建议后续通过环境变量或加密方式管理。

   参考配置模板如下（请根据实际 IP 和端口修改）：
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   repl_ha_cluster_mode=true
   # 目标端集群配置
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   # 源端集群配置
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100

   [oracle_master]
   role=master
   master=DB_HOST
   members=DB_HOST
   kufl-port=3112
   replication-host=DB_HOST
   replication-port=1521
   replication-user=sync_user
   replication-password=<占位符>
   datasource-type=oracle
   # 注意：Oracle ASM 环境下，需确保 replication-host 指向 ASM 监听或实例
   enable-heterogeneous-master=true
   property=replicator.filter.replicate.do=sync_schema.*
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
   **预期结果**：`flysync.ini` 文件保存成功，无语法错误。

3. **校验配置**：
   ```bash
   cd /opt/kfs/install
   ./fspm validate
   ```
   **预期结果**：输出 `Validation successful` 或类似成功提示。

4. **执行安装**：
   ```bash
   ./fspm install
   ```
   **预期结果**：安装脚本执行完毕，生成服务脚本及环境变量配置。

5. **复制 License**：
   ```bash
   cp /path/to/license.dat /opt/kfs/install/
   ```
   **预期结果**：License 文件存在于安装目录。

6. **启动服务**：
   ```bash
   ./replicator start
   ```
   **预期结果**：服务启动命令返回成功，后台进程启动。

## 3. Oracle ASM 环境下的关键配置

### 3.1 Oracle 侧权限与连接配置
在 Oracle ASM 环境中，KFS 的 Extract 进程需要读取 Redo 日志或归档日志。
- **权限要求**：同步用户（如 `sync_user`）需具备连接 Oracle 实例的权限，以及读取 V$ 视图或特定日志目录的权限。具体权限需参考 Oracle 安全规范，通常涉及 `SYSDBA` 或自定义角色。
- **连接配置**：确保 `flysync.ini` 中的 `replication-host` 和 `replication-port` 指向 Oracle 监听器或 ASM 实例的监听地址。若使用 TNS，需确保 `tnsnames.ora` 配置正确。

### 3.2 KFS Extract 进程配置要点
- **同步范围控制**：通过 `property=replicator.filter.replicate.do` 参数指定同步的 Schema 或表，避免全库同步带来的性能压力。例如 `sync_schema.*` 表示同步 `sync_schema` 下的所有对象。
- **恢复参数**：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些值可根据网络稳定性调整，但需确保在异常中断后能自动恢复。

### 3.3 HA 集群端口规划
KFS 高可用集群涉及多个端口，需在防火墙中放行：
- **RMI 端口**：默认 **11000**，用于服务间通信。
- **KUFL 端口**：默认 **3112**，用于日志传输。
- **HA 管理端口**：集群节点默认监听端口为 **8081**（格式：`IP:PORT::PRIORITY`）。
- **管控平台端口**：默认 **8089**。
- **服务中心端口**：默认 **8090**。
- **比对服务端口**：默认 **8091**。

⚠️ **警告**：请勿将 8088 误认为默认端口，官方依据中无此默认值。确保所有节点间这些端口互通。

## 4. 验证测试

### 4.1 服务状态检查
启动服务后，检查 KFS 服务状态：
```bash
./fsrepctl services
```
**预期结果**：看到输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需查看日志排查。

### 4.2 同步链路连通性验证
1. **源端操作**：在 Oracle 数据库中插入测试数据。
   ```sql
   INSERT INTO sync_schema.test_table VALUES (1, 'test_data');
   COMMIT;
   ```
2. **目标端验证**：在 KingbaseES 中查询同一表。
   ```sql
   SELECT * FROM sync_schema.test_table;
   ```
   **预期结果**：目标端应能查询到刚插入的数据，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

## 5. 常见问题 (FAQ)

### Q：KFS 在 Oracle RAC/ASM 环境下，Extract 进程如何定位 Redo 日志？
A：Extract 进程通过配置的 `replication-host` 和 `replication-port` 连接 Oracle 监听器。在 ASM 环境下，需确保连接字符串或 TNS 配置能正确解析到 ASM 实例或 RAC 节点的监听地址。具体连接格式需参考 Oracle 官方文档及 KFS 兼容性说明。

### Q：KFS-HA 集群中，节点间通信端口 8081 和 11000 的作用及防火墙配置建议。
A：8081 用于 HA 集群节点间的状态同步与选主通信；11000 用于 RMI 服务调用。建议在防火墙中开放这些端口，并确保集群内所有节点（包括虚拟节点）间网络互通。

### Q：如何配置同步范围，避免同步全库数据？
A：在 `flysync.ini` 的源端配置段中，使用 `property=replicator.filter.replicate.do` 参数指定同步对象。例如 `property=replicator.filter.replicate.do=my_schema.*` 仅同步 `my_schema` 下的对象。

### Q：KFS 用户连接 Oracle ASM 实例时，常见的权限报错及解决方法。
A：常见报错为 `ORA-01031` 或权限不足。解决方法是确保同步用户具备连接实例的权限，以及读取日志所需的系统权限。具体权限授予语句需参考 Oracle 安全规范，通常需 DBA 协助配置。

### Q：KUFL 端口 3112 不通导致同步延迟的排查思路。
A：首先检查防火墙是否放行 3112 端口。其次，使用 `telnet <target_ip> 3112` 测试连通性。若不通，检查 KFS 服务日志 `fsrepsvc.log` 中是否有端口绑定错误或网络拒绝连接的信息。

## 6. 最佳实践

💡 **建议**：
1. **部署位置**：建议将 KFS 的 Extract 进程部署在靠近 Oracle 节点的服务器上，以减少网络延迟，特别是在 ASM 环境下日志读取可能涉及跨节点通信时。
2. **监控端口**：定期监控 KUFL（3112）和 RMI（11000）端口的连接数与流量，防止因连接数过多导致资源耗尽。
3. **非高峰配置**：在进行大规模初始同步配置或调整同步范围时，建议在非业务高峰期进行，以减少对生产数据库的影响。
4. **HA 节点健康**：确保 HA 集群中至少半数节点在线，否则不会发生主节点切换。定期检查节点状态，避免单点故障导致同步中断。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
