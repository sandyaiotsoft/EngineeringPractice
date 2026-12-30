# Kingbase FlySync连接Kafka目标端：消息模板与集群参数配置

本文档旨在指导已采购 **电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）** 的DBA和运维工程师，完成将 **KFS** 配置为向 Kafka 集群推送数据的同步任务。操作目标包括实现数据实时同步、保障事务一致性，以及在 Kafka 消息中保留源数据变更前的状态（Before Cols）。适用环境为 Linux 操作系统，**KFS 版本需为 v2r2c4 及以上** 以支持完整的前项值功能，且源端与目标端网络需与 Kafka 集群互通。

## 环境准备与端口预检

在开始配置前，必须确保基础环境满足要求。**KFS** 作为数据同步工具，不承载业务数据存储，需独立于数据库运行。首先检查 Kafka 集群的服务状态，确保其版本与 **KFS** 兼容。关键前置条件是 Kafka 服务端必须开放外部监听地址，否则 **KFS** 无法从远程连接。

⚠️ **警告**：严禁混淆示例配置端口与官方默认端口。检索资料中常出现 `8081` 端口，这仅为 HA 部署示例值，**不得** 作为默认端口配置。

请执行以下端口预检步骤：
1. 检查 **KFS** 管控平台默认端口 **8089** 是否被占用。
2. 检查 **KFS** 服务中心默认端口 **8090** 是否被占用。
3. 检查 **KFS** 比对服务默认端口 **8091** 是否被占用。
4. 检查 **KFS** 的 Kufl 端口默认值 **3112** 是否被占用。

若上述端口被占用，需修改 `flysync.ini` 中的对应配置或调整服务占用，避免启动冲突。确保 Kafka 服务端 `server.properties` 中的 `listeners` 已配置为 `PLAINTEXT://<对外IP地址>:9092`，而非仅 `localhost`。

## 安装部署简述

假设 **KFS** 基础服务已安装并启动。若需重新部署，请遵循标准命令行形态：解压安装包 → 在安装用户 `$HOME` 写 `flysync.ini` → `fspm validate`（整行不带参数）→ `fspm install` → 复制 `license.dat` 到 install-directory → `replicator start`。

**预期结果**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 后，应看到 `state: ONLINE`。

在配置 Kafka 目标端前，请确保 **KFS** 服务器与 Kafka 集群网络互通。若使用 HA 架构，需确保至少 2 台机器加 1 个可 ping 通的虚拟节点，且虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

## 配置步骤

### 1. Kafka 集群服务端配置

在 Kafka 服务端修改 `server.properties`，确保外部监听地址正确配置：
```properties
listeners=PLAINTEXT://<对外IP地址>:9092
```
重启 Kafka 服务使配置生效。**预期结果**：Kafka 服务可通过外部 IP 的 9092 端口被访问。

### 2. KFS 目标端基础连接配置

编辑 **KFS** 目标端的 `replicator-applier-dbms.conf` 文件，配置 Kafka 连接参数。**关键信息**：`requireacks` 默认值为 `all`，建议保持默认以确保数据零丢失；`retrycount` 默认值为 `0`，表示无限重试。

```properties
# Kafka 连接参数配置示例
replicator.applier.dbms.zookeeperString=${replicator.global.db.host}:2181
replicator.applier.dbms.requireacks=all
replicator.applier.dbms.retrycount=0
replicator.applier.dbms.embedCommitTime=true
replicator.applier.dbms.embedSchemaTable=true
```
- `zookeeperString`：默认值为 `${replicator.global.db.host}:2181`，请根据实际 Zookeeper 地址修改。
- `requireacks`：默认 `all`，确保所有副本确认后才提交。
- `retrycount`：默认 `0`，可根据网络稳定性调整。

**验证方法**：重启 **KFS** 同步服务后，检查 `fsrepsvc.log` 日志，确认无连接拒绝错误。

### 3. 启用变更前值（Before Cols）配置

**重要提示**：Before Cols 功能仅在 **KFS v2r2c4** 及以上版本支持。若版本低于此版本，将无法捕获更新前的数据值。

#### 源端配置
在源端 `replicator-extractor-dbms.conf` 中启用 Before Cols：
```properties
replicator.extractor.dbms.getBeforeCols=true
beforeColsFile=/path/to/before_cols_file
# 针对无主键表，必须开启 autoIdentity=full
autoIdentity=full
```
- `getBeforeCols=true`：开启捕获更新前值的功能。
- `beforeColsFile`：指定存放变更前值映射的文件路径。
- `autoIdentity=full`：**关键步骤**。若源表无主键，必须设置此项以生成唯一标识，否则同步将报错。

#### 目标端配置
在目标端 `replicator-applier-dbms.conf` 中启用消息模板：
```properties
replicator.applier.dbms.useTemplate=true
msg-template=/path/to/kafka.vm
```
- `useTemplate=true`：启用自定义消息模板。
- `msg-template`：指向 Kafka 消息模板文件（如 `kafka.vm`）。

**预期结果**：配置生效后，**KFS** 将按模板格式封装数据并推送至 Kafka。

### 4. 消息模板配置

模板文件 `kafka.vm` 需纳入版本控制，避免硬编码。虽然证据未提供具体语法细节，但通常模板中需定义关键字段映射，如主键、变更类型、新值等。**建议**：模板文件应清晰标识变更前值（Before Cols）的占位符，以便在 Kafka 消息中直观展示旧值与新值。

## 验证测试

### 1. 连通性验证
执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务上线。
**预期结果**：命令输出显示服务状态为 `ONLINE`，且 `appliedLastSeqno` 持续增长。

### 2. 功能验证（Before Cols）
1. 在源数据库执行一条 `UPDATE` 语句，修改某行数据。
2. 在 Kafka 主题中消费该表对应的消息。
3. 检查消息体内容。
**预期结果**：消息中应包含更新前的字段值（Before Cols）和更新后的值。若版本为 v2r2c4+ 且配置正确，Before Cols 字段应清晰可见。

## 常见问题

### Q：KFS 无法连接 Kafka，提示 Connection Refused。
A：检查 Kafka `listeners` 是否配置了外部 IP，而非 `localhost`。确保防火墙放行 9092 端口，且 **KFS** 服务器与 Kafka 服务器网络互通。

### Q：启用 Before Cols 后，无主键表同步报错。
A：检查源端配置是否开启 `autoIdentity=full`。无主键表必须依赖此参数生成唯一标识以追踪变更前值。

### Q：Kafka 消息中缺少变更前值。
A：确认 **KFS** 版本是否 >= v2r2c4；确认源端 `getBeforeCols=true` 和目标端 `useTemplate=true` 是否同时开启。若版本较低，需升级 **KFS**。

### Q：端口配置混淆，服务启动失败。
A：确认使用的是默认端口（管控 8089、服务中心 8090、比对 8091、Kufl 3112），而非示例中的 8081。修改 `flysync.ini` 中的端口配置以匹配实际环境。

### Q：Kafka 消息发送失败，重试次数耗尽。
A：检查 `retrycount` 配置及 Kafka 集群负载情况。若网络不稳定，可适当增加 `retrycount` 或调整 `replicator.applier.dbms.retrycount` 参数。

## 最佳实践

💡 **建议**：生产环境建议将 `requireacks` 设置为 `all` 以确数据零丢失。对于高并发场景，建议监控 Kafka 积压情况，适当调整 **KFS** 的并发处理线程数。模板文件 `kafka.vm` 应纳入版本控制，避免硬编码在配置文件中。具体兼容性建议联系厂商确认。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
