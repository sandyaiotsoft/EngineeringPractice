# 从零搭建Kingbase FlySync多通道同步：完整实操指南

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的多通道同步环境搭建。KFS 支持多种同步拓扑结构，包括 1对1、1对多、多对1、级联、双向、跨网段及跨隔离装置同步。通过合理配置 `flysync.ini` 中的关键端口及同步过滤参数，可实现基于增量日志解析的实时、增量数据同步，保证事务级完整性和一致性。

## 1. 环境准备

在开始部署前，需确保基础环境满足 KFS 运行要求。KFS 是数据同步工具，与 KingbaseES 数据库是不同产品，需独立部署。

- **操作系统**：Linux 发行版（如 CentOS 7+ 或 Ubuntu 18.04+）。
- **网络连通性**：确保 KFS 服务器与源端、目标端数据库之间的网络互通。若涉及跨网段或物理隔离网络，需提前配置单向通信光闸或防火墙策略。
- **数据库准备**：源端和目标端数据库已安装并正常运行。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列，具体兼容性建议向厂商确认。
- **资源检查**：多通道同步涉及并行解析，需确保服务器 CPU 和内存资源充足，避免资源争抢导致同步延迟。

## 2. 安装部署

KFS 的安装采用命令行形态，需在安装用户 $HOME 目录下进行初始化配置。

### 步骤 1：解压与初始化

将 KFS 安装包解压至指定目录，并创建配置文件 `flysync.ini`。

```bash
# 解压安装包
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

**预期结果**：目录结构完整，包含 `bin`, `conf`, `lib` 等文件夹。

### 步骤 2：配置校验与安装

执行校验命令检查配置文件的语法正确性，随后执行安装命令生成运行时环境。

```bash
# 校验 flysync.ini 配置
fspm validate

# 安装服务
fspm install
```

**预期结果**：校验无报错，安装命令执行后生成 profile-script 及基础服务脚本。

### 步骤 3：License 部署与启动

将 `license.dat` 复制到安装目录，并启动同步服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置步骤（多通道核心）

多通道同步的核心在于通过 `flysync.ini` 配置不同的同步任务实例或逻辑通道，利用端口隔离和过滤规则实现并行处理。

### 步骤 1：基础端口配置

编辑 `flysync.ini`，配置 RMI 端口和 KUFL 端口。若部署多实例，需确保每个实例的端口不冲突。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```

**关键信息**：`rmi-port` 为 KFS 实例的 RMI 端口号，默认为 11000；`kufl-port` 为 KFS 服务的 KUFL 端口号，默认为 3112。

### 步骤 2：多通道与同步范围配置

为实现多通道并行，需配置具体的源端和目标端信息。通过 `property=replicator.filter.replicate.do` 指定同步范围，例如 `flysync.*` 表示同步特定库下的所有表。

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：配置了源端 MySQL 的连接信息及同步过滤规则。

### 步骤 3：目标端配置

配置目标端 Kingbase 数据库的连接信息。

```ini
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

**验证方法**：检查 `flysync.ini` 中 `replication-port` 是否指向正确的数据库端口，确保源端与目标端的 `kufl-port` 不冲突。

## 4. 验证测试

配置完成后，需通过以下步骤验证多通道同步是否生效。

### 验证 1：服务状态检查

确认 KFS 进程及端口监听状态正常。

```bash
# 检查进程
ps -ef | grep replicator

# 检查端口监听
netstat -anp | grep 11000
netstat -anp | grep 3112
```

**预期结果**：进程存在，端口 11000 和 3112 处于 LISTEN 状态。

### 验证 2：同步链路连通性

在源端插入测试数据，观察 KFS 日志及目标端数据变化。

1. **源端操作**：在 MySQL 中执行 `INSERT` 或 `UPDATE` 操作。
2. **日志检查**：查看 KFS 安装目录下的 `logs` 文件夹，重点关注 `fsrepsvc.log` 和 `replicator-user.log`，确认是否捕获到 DML 操作。
3. **目标端检查**：在 Kingbase 中查询对应表，确认数据是否实时同步。

**关键信息**：KFS 基于数据库物理日志解析技术，以事务为单位，完全保证交易完整性和一致性。

### 验证 3：多通道隔离性验证

若配置了多个同步任务，验证不同通道的数据是否仅同步到预期的目标表/库。通过检查 `appliedLastSeqno` 增长情况，确认各通道独立运行且无数据交叉污染。

## 5. 常见问题

### Q：启动失败，端口被占用怎么办？
A：检查 `flysync.ini` 中的 `rmi-port` 和 `kufl-port`，确保未被其他服务占用，或修改为其他空闲端口。

### Q：同步数据不完整或丢失？
A：检查 `replicator.filter.replicate.do` 配置是否正确，确认是否遗漏了特定表；检查源端日志解析是否开启。

### Q：跨网段同步无法连接？
A：检查防火墙策略，确保 KFS 服务器与源/目标数据库之间的 `replication-port` 及 KFS 内部通信端口（11000, 3112）已放行。

### Q：如何查看同步的详细日志？
A：查看 KFS 安装目录下的 `logs` 文件夹，特别是 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。

### Q：支持哪些数据库版本？
A：企业版支持多种主流关系型数据库、开源数据库、云数据库及消息队列，具体兼容性建议向厂商确认。

## 6. 最佳实践

💡 **资源隔离**：在高性能场景下，建议将不同业务流的同步任务分配到不同的 KFS 实例或通道，避免资源争抢。

💡 **断点续传**：利用 KFS 支持的断点续传功能，在网络波动后自动恢复同步，减少全量重传开销。

💡 **一致性比对**：定期启用数据一致性比对修复功能，确保异构平台间的数据准确性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
