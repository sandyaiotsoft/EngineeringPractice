# Kingbase FlySync多通道配置：定义多源实例与拓扑结构

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师在已部署的<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>环境中，通过修改 `flysync.ini` 配置文件，构建多源或多目标的复杂同步拓扑。KFS 原生支持一对一、一对多、多对一及级联等多种拓扑结构，通过定义多个独立的服务实例（Service Instance）即可实现多通道并行同步。操作前请确保已完成基础安装，并具备目标数据库的读写权限及网络连通性。

## 1. 操作目标与环境准备

### 1.1 本文目标：构建多源/多目标同步链路
本指南的核心目标是利用 KFS 的多实例机制，实现**异构数据源间的实时增量同步**。通过配置多个 `[service_name]` 块，您可以将多个源数据库的数据同步到不同的目标端，或从不同源汇聚到同一目标。

### 1.2 适用版本与操作系统要求
本配置逻辑适用于 KFS 主流版本。请确保运行 KFS 的服务端操作系统为 Linux（如 CentOS 7+ 或 Ubuntu 18.04+），且安装用户（通常为 `kfs` 或 `root`）拥有对安装目录及配置文件的读写权限。

### 1.3 前置检查清单：端口与网络连通性
在多通道配置前，必须确保以下端口在源端、目标端及 KFS 服务端之间互通：
- **RMI/JMX 端口**：默认 `11000`/`11001`，用于 KFS 服务间管理通信。
- **KUFL 端口**：默认 `3112`，用于 KFS 服务间数据通信。
- **管控平台端口**：默认 `8089`（管控）、`8090`（服务）、`8091`（比对），用于 Web 界面访问。
- **数据库端口**：源端与目标端数据库的实际监听端口（如 MySQL `3306`，KingbaseES `54321`）。

⚠️ **警告**：请勿将 KUFL 端口（3112）或 RMI 端口（11000）与管控平台默认端口（8089/8090/8091）混淆。若端口被占用，需在 `flysync.ini` 中自定义端口，并确保防火墙放行。

## 2. 安装部署回顾（基础环境）

在开始多通道配置前，请确认 KFS 已完成基础安装。标准安装链路包括：解压安装包、初始化 `flysync.ini`、执行 `fspm validate` 校验配置、执行 `fspm install` 安装服务，最后启动 `replicator`。

### 2.1 KFS 服务端与客户端安装确认
确认 `fspm install` 执行成功，且 `replicator start` 后服务状态为 `ONLINE`。
```bash
# 验证服务状态
fsrepctl services
# 预期输出应包含 state: ONLINE
```

### 2.2 关键目录结构说明
- **安装目录**：默认 `/opt/kfs/install`，包含 `bin`、`conf`、`lib` 等子目录。
- **配置文件**：`flysync.ini` 位于安装目录根路径或 `$HOME` 下（取决于 `profile-script` 配置）。
- **日志目录**：通常为 `log`，包含 `fsrepsvc.log`、`failure_record_file.log` 等，用于排查多通道故障。

## 3. 多通道配置步骤（核心）

KFS 的多通道能力依赖于 `flysync.ini` 中的多个服务段定义。每个段代表一个独立的同步链路。

### 3.1 配置文件定位：`flysync.ini`
使用文本编辑器打开 `flysync.ini`。该文件采用 INI 格式，每个同步通道由一个方括号包裹的服务名定义（如 `[mysql_master]`）。

### 3.2 定义多源实例：复制与修改配置块
要实现多源同步，需复制现有的服务配置块，并修改关键标识。以下示例展示如何配置一个 MySQL 源到 KingbaseES 目标的多通道场景。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置，若未启用高可用可保持默认或注释
repl_ha_cluster_mode=false

# --- 通道 1：源 A (MySQL) -> 目标 A (KingbaseES) ---
[mysql_to_kes_1]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001

# --- 通道 2：源 B (MySQL) -> 目标 B (KingbaseES) ---
[mysql_to_kes_2]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1002
```

**关键差异点**：
1. **服务名**：每个 `[...]` 内的名称必须唯一。
2. **KUFL 端口**：每个实例的 `kufl-port` 必须不同（如 3112, 3113），避免端口冲突。
3. **Server ID**：`property=replicator.extractor.dbms.serverId` 必须全局唯一，不同通道需配置不同的 ID。

### 3.3 关键参数详解：角色、IP与端口
- **`role=master`**：定义该实例为源端。若配置目标端，设为 `role=slave`。
- **`master`**：源端 KFS 服务的 IP 地址。
- **`replication-host`**：目标数据库的实际 IP 地址。
- **`datasource-type`**：指定源端数据库类型（如 `mysql`, `kingbase`），KFS 据此加载对应的解析器。

### 3.4 拓扑结构配置示例：一对多与级联
- **一对多**：定义一个 `role=master` 的源实例，再定义多个 `role=slave` 的目标实例，所有目标实例的 `master` 字段指向同一个源 IP。
- **级联**：目标实例的 `role=slave`，同时其 `master` 指向另一个 KFS 实例（该实例也配置为 `role=slave` 或 `role=master` 取决于链路方向），形成链式同步。

## 4. 配置验证与测试

### 4.1 检查多通道进程状态
配置修改后，需重启 KFS 服务以加载新配置。

```bash
# 重启 replicator 服务
replicator restart
```

执行后应看到各服务实例启动日志。使用以下命令检查状态：
```bash
fsrepctl services
```
**预期结果**：所有定义的实例状态应为 `state: ONLINE`。若出现 `ERROR`，请检查日志。

### 4.2 验证数据同步链路连通性
通过 `fsrepctl wait` 命令等待实例达到同步状态：
```bash
fsrepctl wait -state ONLINE -limit 60
```
若超时未返回，说明通道未成功建立。

### 4.3 监控多通道同步延迟
登录 KFS 管控平台（默认端口 8089），在“同步管理”页面查看各通道的 `appliedLatency`（延迟时间）。**关键信息**：延迟值应随数据写入动态增长，若长时间停滞，需检查源端 Binlog 或目标端写入性能。

## 5. 常见问题与最佳实践

### 5.1 高频问题：通道冲突与端口占用
**Q: 启动时报端口占用错误怎么办？**
A: 检查 `flysync.ini` 中各实例的 `kufl-port` 和 `rmi-port` 是否冲突。确保这些端口未被其他 KFS 实例或系统服务占用。

### 5.2 最佳实践：异构源特殊注意事项
💡 **建议**：在异构同步（如 MySQL 到 KingbaseES）中，务必确认 `datasource-type` 与 `datasource-mysql-conf` 路径正确。对于复杂数据类型，建议在测试环境先验证单通道，再扩展至多通道，以避免因类型映射问题导致批量故障。

### FAQ

### Q：KFS 支持的最大同步通道数量是多少？是否有并发限制？
A：官方文档未明确标注单节点支持的最大通道数上限。建议根据服务器 CPU 和 IO 性能进行测试，通常受限于源数据库的 CDC 读取能力和目标数据库的写入负载。

### Q：在多通道配置中，`kufl-port` 和 `rmi-port` 分别代表什么？默认值是多少？
A：`kufl-port` 是 KFS 服务间通信端口，默认 3112；`rmi-port` 是 RMI 远程接口端口，默认 11000。注意不要与管控平台端口（8089/8090/8091）混淆。

### Q：如何实现“一对多”同步拓扑？
A：在 `flysync.ini` 中定义一个源端实例（`role=master`）和多个目标端实例（`role=slave`），每个目标端实例指向同一个源端 IP，形成一对多结构。

### Q：异构数据源（如 MySQL 到 KingbaseES）在多通道中需要额外配置吗？
A：KFS 原生支持异构同步。在多通道配置中，只需确保每个实例的 `datasource-type` 或相应数据源连接参数正确指向对应的异构数据库类型即可，无需特殊拓扑调整。

### Q：配置多通道后，如何确认所有通道都成功启动？
A：检查 `flysync.ini` 中定义的所有服务实例进程状态（如 `fsrepctl services`），并检查各实例日志文件（通常在 `log` 目录下）是否有“Started”或“Syncing”相关成功日志。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
