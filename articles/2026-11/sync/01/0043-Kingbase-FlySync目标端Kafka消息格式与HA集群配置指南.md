# Kingbase FlySync目标端Kafka消息格式与HA集群配置指南

本文旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）目标端的配置工作。操作目标包括：完成目标端数据库连接参数配置，实现KFS与目标数据库的稳定连接；配置Kafka消息格式，启用模板机制并设置编码；以及在[HA（高可用）集群](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-05)模式下配置节点地址与端口。适用环境为已部署[KFS安装包](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)且目标端数据库与Kafka集群网络互通的生产或测试环境。

## 1. 操作目标与前置条件

在开始配置前，请确认以下前置条件已满足：
1. **网络连通性**：KFS目标端服务器需能访问目标数据库实例及Kafka集群节点。
2. **数据库权限**：目标端数据库需创建用于同步的用户，并赋予相应权限。
3. **Kafka集群就绪**：Kafka集群运行正常，Topic已创建或配置为自动创建。
4. **KFS安装**：KFS服务已在目标端服务器解压并完成基础安装。

**预期结果**：环境检查无误，具备配置KFS目标端的基础条件。

## 2. 安装部署基础

若尚未完成KFS基础安装，请参照标准链路执行。以下为通用安装步骤摘要，具体以官方安装手册为准。

1. **解压安装包**：将KFS安装包解压至指定目录。
2. **初始化配置**：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. **校验配置**：执行 `fspm validate` 命令校验配置文件语法。
4. **安装服务**：执行 `fspm install` 安装KFS服务。
5. **复制License**：将 `license.dat` 复制到安装目录。
6. **启动服务**：执行 `replicator start` 启动同步服务。

**预期结果**：KFS服务进程启动，可通过 `fsrepctl services` 查看服务状态。

## 3. 配置步骤详解

### 3.1 数据库连接参数配置

目标端需配置 `replication-xxx` 系列参数以连接目标数据库。这些参数定义了KFS如何与目标数据库交互。

在 `flysync.ini` 的目标端服务段（如 `[kes_slave]`）中，添加或修改以下参数：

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
kingbase-dbname=your_database_name
```

- **`replication-host`**：目标端数据库的IP地址。
- **`replication-port`**：目标端数据库的监听端口号。
- **`replication-user` / `replication-password`**：同步用户及密码。
- **`datasource-type`**：目标端数据库类型，如 `kingbase`。
- **`kingbase-dbname`**：在目标数据库中要同步的数据库名称。

**预期结果**：KFS能够识别目标数据库的网络位置及认证信息。

### 3.2 Kafka 消息格式与模板配置

若目标端需将同步数据以Kafka消息格式输出，需启用模板机制并指定模板路径。

在 `flysync.ini` 中配置以下参数：

```ini
[kes_slave]
# ... 其他配置 ...
replicator.applier.dbms.useTemplate=true
replicator.applier.dbms.dmlTemplatePath=/opt/kfs/install/conf/kafka.vm
replicator.applier.dbms.msgEncoding=UTF-8
replicator.filter.bic.includeAllCols=true
```

- **`replicator.applier.dbms.useTemplate`**：设置为 `true` 以启用模板功能。
- **`replicator.applier.dbms.dmlTemplatePath`**：指定Kafka模板文件路径，如 `kafka.vm`。
- **`replicator.applier.dbms.msgEncoding`**：设置消息编码，推荐 `UTF-8` 以确保多语言兼容。
- **`replicator.filter.bic.includeAllCols`**：设置为 `true` 以包含所有列数据。

**预期结果**：KFS在同步数据时，将使用指定的模板文件生成Kafka消息格式。

### 3.3 HA 集群端口与节点地址配置

在HA集群模式下，需配置节点地址及端口。注意区分HA通信端口与KFS服务默认端口。

在 `flysync.ini` 的 `[defaults]` 段中配置HA集群信息：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

- **节点地址格式**：`IP:Port::Priority`，例如 `DB_HOST:8081::100`。
- **`repl_ha_local_cluster_server_lists`**：目标端集群成员列表。
- **`repl_ha_master_cluster_server_lists`**：源端集群成员列表。
- **端口说明**：示例中HA通信端口为 `8081`。KFS服务默认的 `kufl-port` 为 `3112`，两者场景不同，需严格区分。

**预期结果**：KFS节点能够加入HA集群，并通过指定端口进行集群通信。

### 3.4 配置验证

完成配置后，需验证配置文件语法是否正确。

```bash
fspm validate
```

**预期结果**：命令执行无报错，提示配置校验通过。

## 4. 验证测试

### 4.1 数据库连接连通性验证

启动KFS服务后，检查服务状态。

```bash
fsrepctl services
```

**预期结果**：目标端服务状态显示为 `state: ONLINE`。

### 4.2 Kafka 消息产出验证

在目标端Kafka集群中，检查指定Topic是否有数据写入。可通过Kafka消费者工具查看消息格式是否符合模板定义。

**预期结果**：Kafka Topic中出现同步数据，消息格式与 `kafka.vm` 模板一致。

## 5. 常见问题

### Q：目标端配置中，`replication-host` 和 `replication-port` 应该填什么值？
A：`replication-host` 应填写目标端数据库的IP地址；`replication-port` 应填写目标端数据库的监听端口号。具体端口需根据实际部署环境确认。

### Q：如何启用Kafka消息模板功能？默认模板文件叫什么名字？
A：需设置 `replicator.applier.dbms.useTemplate=true` 启用模板。模板文件路径通过 `replicator.applier.dbms.dmlTemplatePath` 指定，示例中提及的文件名为 `kafka.vm`。具体文件内容需参考KFS安装目录下的默认模板或官方提供的模板文件。

### Q：HA集群模式下，KFS节点的地址格式是什么？端口8081是默认端口吗？
A：HA集群节点地址格式为 `IP:Port::Priority`（例如 `DB_HOST:8081::100`）。端口8081在示例中用于HA集群内部通信，并非KFS服务的默认kufl端口（默认kufl端口为3112）。请勿将8081视为所有场景的默认值，需根据实际HA部署规划配置。

### Q：配置Kafka消息编码时，推荐设置为什么？
A：建议设置 `replicator.applier.dbms.msgEncoding=UTF-8` 以确保多语言字符兼容性。

### Q：如果同步表包含所有列，需要额外配置吗？
A：需要显式配置 `replicator.filter.bic.includeAllCols=true` 以确保所有列数据被捕获和同步。

## 6. 最佳实践

💡 **建议**：在配置HA集群时，确保节点列表中的成员集合完全一致，避免源端和目标端机器混列。同时，**务必区分HA通信端口（如8081）与KFS服务默认端口（如3112）**，错误配置可能导致集群通信失败或服务启动异常。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
