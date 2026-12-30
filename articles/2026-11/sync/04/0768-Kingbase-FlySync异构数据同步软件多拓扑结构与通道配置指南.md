# Kingbase FlySync异构数据同步软件多拓扑结构与通道配置指南

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是一款独立于数据库运行的数据集成平台，原生支持1对1、1对多、多对1、级联、双向及跨网段/跨隔离装置等多种同步拓扑结构，并支持拓扑的任意组合与无限拓展。本文档指导运维工程师和DBA如何通过 `flysync.ini` 配置文件定义源端与目标端连接、指定同步角色、配置细粒度同步范围，并验证链路的连通性与数据一致性。

## 1. 操作目标与环境准备

### 1.1 本文档目标
本指南旨在帮助读者完成 KFS 的基础部署与复杂拓扑配置。重点在于理解如何利用 KFS 的灵活架构实现多种主流数据库及数据源之间的实时同步，并解决跨网络隔离环境下的连通性问题。

### 1.2 适用版本与操作系统
本文档基于 KFS 标准命令行形态编写。KFS 版本序列与数据库产品相互独立，具体版本兼容性建议参考官方技术资料。操作系统通常支持主流 Linux 发行版（如 CentOS、RHEL、Ubuntu 等），确保安装用户具备 sudo 权限。

### 1.3 前置检查清单
在开始配置前，请确保：
- 源端与目标端网络互通，防火墙或光闸策略已放行所需端口。
- 源端数据库已开启日志（如 Binlog/WAL），并创建了具备同步权限的用户。
- 目标端数据库已创建对应的库表结构（若开启自动 DDL 同步，则需确保目标端支持相应语法）。

## 2. 安装部署基础

### 2.1 软件包获取与校验
从官方渠道获取 KFS 安装包后，首先进行完整性校验。解压安装包至指定目录，例如 `/opt/kfs/install`。

### 2.2 目录结构与权限设置
确保安装目录及日志目录对运行 KFS 的服务用户（如 `kfs` 或 `root`）具有读写权限。典型的目录结构包括 `bin`（执行脚本）、`conf`（配置文件）和 `data`（运行时数据）。

### 2.3 服务启动验证
安装完成后，需验证基础服务是否正常运行。执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，预期应看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查端口冲突或配置错误。

## 3. 多拓扑结构与多通道配置实操

### 3.1 拓扑规划：支持的结构类型
KFS 支持丰富的同步拓扑结构，包括：
- **1对1同步**：最简单的点对点同步。
- **1对多同步**：一个源端同步到多个目标端。
- **多对1同步**：多个源端汇聚到一个目标端。
- **级联同步**：源端 -> 中间节点 -> 目标端。
- **双向同步**：源端与目标端相互同步。
- **跨网段/跨隔离装置同步**：支持跨越防火墙、单向通信光闸及物理隔离网络。

**关键提示**：KFS 支持同步拓扑的任意组合，可根据业务需求无限拓展拓扑结构。

### 3.2 核心配置文件 `flysync.ini` 详解

KFS 的核心配置集中在 `flysync.ini` 文件中，该文件位于安装目录的 `conf` 子目录下。每个同步任务对应一个独立的段（Section）。

#### 3.2.1 定义同步角色 (Master/Slave)
在 `flysync.ini` 中，通过 `role` 参数定义当前节点的角色。
- `role=master`：表示源端节点。
- `role=slave`：表示目标端节点。

**预期结果**：配置后，KFS 能够识别当前节点在拓扑中的位置，并据此决定数据的流向。

#### 3.2.2 配置源端与目标端连接信息
以关系型数据库到开源数据库的异构同步为例，配置片段如下：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
datasource-kingbase-conf=/etc/kingbase/kingbase.conf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```

**注意**：
- `replication-host/port/user/password` 指向目标数据库的实际连接信息。
- `datasource-type` 需与实际数据库类型匹配（如 `mysql`、`kingbase`、`oracle` 等）。
- `repl_auto_recovery_*` 参数用于控制自动恢复行为，默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

#### 3.2.3 指定同步范围与过滤规则
默认情况下，KFS 可能解析所有表对象。通过 `property=replicator.filter.replicate.do` 参数可指定同步范围。
- 示例：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。
- 若需同步特定表，可设置为 `flysync.table1, flysync.table2`。

**验证方法**：在源端执行 DML 操作，检查目标端是否仅更新了指定表的数据。

### 3.3 复杂场景配置示例

#### 3.3.1 跨网段/跨隔离装置同步配置要点
KFS 原生支持跨越网络隔离装置、单向通信光闸、物理隔离网络和防火墙的同步。
- **网络层面**：确保光闸或防火墙已放行 KFS 所需的端口（如 RMI/JMX 端口 11000/11001，KUFL 端口 3112/3113 等）。
- **配置层面**：在 `flysync.ini` 中正确填写跨网段后的目标端 IP 和端口。KFS 会自动处理跨网段的数据传输逻辑，无需额外配置 NAT 映射。

#### 3.3.2 级联同步中的中间节点控制
在级联拓扑中，中间节点既作为目标端接收数据，又作为源端转发数据。
- **配置要点**：在中间节点上配置两个段，一个 `role=slave` 连接上游，一个 `role=master` 连接下游。
- **数据控制**：通过 `property=replicator.filter.replicate.do` 控制中间节点是否将接收到的数据再次同步给下游，或仅作为透传通道。

## 4. 验证测试与故障排查

### 4.1 基础连通性验证
执行 `fspm validate` 命令校验 `flysync.ini` 配置的正确性。该命令不带参数，仅校验配置文件语法及基本连通性。
**预期结果**：若配置无误，命令应返回成功提示；若有误，将指出具体行号及错误原因。

### 4.2 同步链路状态检查
启动服务后，使用 `fsrepctl services` 查看服务状态。
- **正常状态**：`state: ONLINE`
- **异常状态**：`state: OFFLINE` 或 `state: ERROR`
- **详细检查**：查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 日志文件，关注 `appliedLastSeqno` 是否增长及 `appliedLatency` 是否在合理范围内。

### 4.3 数据一致性验证
在源端执行插入、更新、删除操作，并在目标端查询对应数据。
**验证方法**：对比源端与目标端的记录数及关键字段值，确保数据完全一致。KFS 支持基于事务的同步，保证端到端的事务级完整性和一致性，因此不会出现部分提交的情况。

## 5. 常见问题 (FAQ)

### Q：KFS 是否支持跨防火墙、单向光闸或物理隔离网络进行数据同步？
A：是的。KFS 原生支持跨网段同步，以及跨越网络隔离装置、单向通信光闸、物理隔离网络和防火墙的同步场景。在配置时，需确保网络层面的连通性（如端口放行、光闸策略配置），并在 `flysync.ini` 中正确配置目标端 IP 和端口。

### Q：在异构数据库之间，KFS 是否支持 DDL（结构变更）的同步？
A：是的。KFS 支持丰富的异构数据源，不仅支持 DML（数据）同步，也支持同构和异构环境下的 DDL（结构）同步。这确保了源端表结构变更后，目标端能自动同步结构变更，保持 schema 一致。

### Q：在级联同步拓扑中，如何控制中间节点是否参与数据同步？
A：KFS 支持在级联场景下灵活控制中间节点的数据同步行为。通过配置相应的角色和过滤参数，可以决定中间节点是仅作为透传通道，还是作为独立的同步源/目标。这有助于优化网络流量和存储使用。

### Q：如何配置 KFS 仅同步特定数据库或特定表的 DML 数据？
A：可以通过修改 `flysync.ini` 配置文件中的 `property=replicator.filter.replicate.do` 参数来实现。例如，设置值为 `flysync.*` 可同步 `flysync` 库下的所有表；设置具体表名可精确过滤。默认情况下，KFS 解析 DML 时可能解析所有表对象，此参数用于精确定义同步范围。

### Q：文档中提到的“多通道”或高并发配置具体参数是什么？性能指标如何？
A：当前官方公开资料主要侧重于拓扑结构（1对1、1对多等）和基础连接配置。关于具体的“多通道”并行处理机制、默认端口号（如管控平台端口）以及不同硬件配置下的具体性能数据，建议在部署前联系技术支持获取针对您具体版本的详细性能基准测试报告或高级配置指南，以确保配置符合实际生产环境的并发需求。

## 6. 最佳实践

### 6.1 拓扑设计建议
- **避免单点故障**：在生产环境中，建议采用高可用（HA）拓扑，配置至少两个节点组成集群，确保在节点故障时服务自动切换。
- **合理划分同步范围**：通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库表，避免同步无关数据，减少网络带宽和存储开销。

### 6.2 安全与权限配置建议
- **最小权限原则**：为 KFS 创建的同步用户（`replication-user`）仅授予必要的 SELECT 和 REPLICATION 权限，避免使用 root 或 superuser 权限。
- **密码管理**：在 `flysync.ini` 中配置密码时，建议使用环境变量或加密存储，避免明文密码直接暴露在配置文件中。
- **网络隔离**：对于跨网段同步，务必在防火墙或光闸上实施严格的白名单策略，仅允许 KFS 所需端口通信。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
