# 数据中台实时数据接入：Kingbase FlySync部署与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ca1c835a-6dcf-4997-aa17-108ad7d5310d.webp)

本文旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)在数据中台场景下的部署与配置，实现从源端数据库到目标端（如大数据组件或数仓）的实时数据接入。KFS基于[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，支持多种异构数据源，适用于湖仓实时数据汇聚、数据实时分发等场景。通过本指南，读者将掌握KFS的安装链路、关键配置参数、同步链路验证方法及常见故障排查技巧。

## 1. 操作目标与环境准备

### 1.1 操作目标

本操作的核心目标是建立一条稳定、低延迟的数据同步链路。KFS支持一对一、一对多、多对一及级联等多种同步拓扑结构，能够满足数据中台对实时性的严苛要求。KFS具备亚秒级同步能力，可确保源端数据变更快速反映至目标端。适用场景包括数据中台实时数据接入、湖仓实时数据汇聚以及异构数据库间的数据迁移。

### 1.2 环境准备与前置检查

在部署前，需确保运行环境满足KFS的兼容性要求。KFS支持中标麒麟、银河麒麟及其他Linux版本，并兼容X86、龙芯、飞腾、鲲鹏等CPU架构。

**关键步骤：** 确保源端数据库已开启必要的日志功能。对于Oracle，需开启归档日志；对于MySQL，需开启Binlog；对于KingbaseES，需确保WAL日志开启。目标端需具备接收数据的能力，如Kafka集群、HDFS或KingbaseES表。

验证方法：执行 `uname -a` 确认操作系统版本，登录源端数据库检查归档或Binlog状态。

## 2. KFS 安装部署指南

### 2.1 下载与解压

从官方渠道获取KFS安装包（tar.gz格式），在目标服务器解压。

预期结果：目录结构包含 `bin`, `conf`, `lib`, `logs` 等标准子目录。

验证方法：执行 `ls -l` 确认目录结构完整，检查 `bin` 目录下是否存在核心命令。

### 2.2 初始化与基础配置

**⚠️ 警告：** 请勿修改默认的系统用户权限，避免使用root用户运行KFS服务，以确保系统安全。

步骤：
1. 在安装用户 $HOME 下创建 `flysync.ini` 配置文件。
2. 配置基础参数，包括安装目录、RMI端口等。

代码块 1：`flysync.ini` 基础配置模板（适配标准命令行形态）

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

验证方法：执行 `fspm validate` 校验配置文件语法，确保无报错。

## 3. 关键配置步骤：实现实时接入

### 3.1 源端捕获配置 (Extract)

定义源端数据源（如Oracle、MySQL、KingbaseES等），配置日志解析参数。

步骤：
1. 在 `flysync.ini` 中定义源端服务段，如 `[mysql_master]`。
2. 配置 `datasource-type` 及连接信息。
3. 指定同步范围：使用 `property=replicator.filter.replicate.do` 指定特定库表。

代码块 2：源端配置示例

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**关键步骤：** `property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表，避免全量同步带来的性能压力。

验证方法：启动Extract进程后，查看日志确认“Log Reader”状态为Active，且无解析错误。

### 3.2 目标端投递配置 (Replicat)

定义目标端连接信息，配置映射规则。

步骤：
1. 在 `flysync.ini` 中定义目标端服务段，如 `[kes_slave]`。
2. 配置目标端数据库连接参数。
3. 针对数据中台场景，可配置批量提交参数以优化吞吐量。

代码块 3：目标端配置示例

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

验证方法：启动Replicat进程后，在目标端查询数据，确认新增记录与源端一致。

## 4. 验证测试：确认同步链路正常

### 4.1 功能验证

步骤：
1. 在源端插入/更新/删除测试数据。
2. 观察目标端数据变化。

预期结果：目标端在亚秒级内反映源端变更。

验证方法：对比源端与目标端的时间戳和记录数，误差应在允许范围内。执行后应看到目标端数据实时同步，且状态显示为 `state: ONLINE`。

### 4.2 高可用与断点续传验证

步骤：
1. 模拟KFS进程中断或网络抖动。
2. 重启KFS进程，观察是否自动恢复同步。

预期结果：KFS自动从断点处继续同步，无数据丢失或重复。

验证方法：检查同步轨迹文件，确认LSN/Offset连续性。使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态，确保 `state: ONLINE`。

## 5. 常见问题与解决方案

### 5.1 同步延迟高

**问题：** 目标端数据更新滞后超过预期。

**解决：** 检查网络带宽；调整Replicat的批量提交大小；检查目标端写入性能。

### 5.2 异构类型转换失败

**问题：** 源端到目标端同步时，特殊数据类型报错。

**解决：** 检查映射配置，确保源端类型与目标端类型兼容；使用KFS提供的类型转换函数。

### 5.3 配置过滤不生效

**问题：** `replicate.do` 配置后，仍同步了所有表。

**解决：** 检查语法格式，确认通配符使用正确；重启Extract进程使配置生效。

## 6. 最佳实践与建议

### 6.1 数据一致性保障

**💡 建议：** 在生产环境启用KFS的数据一致性比对功能，定期运行比对任务，确保长期运行后的数据准确性。KFS支持数据一致性比对和修复，可有效保障数据质量。

### 6.2 性能调优

**💡 建议：** 针对大数据量场景，调整Extract和Replicat的并行度；对于Kafka目标端，合理设置分区数。KFS支持多种同步拓扑结构，可根据实际业务负载灵活调整。

### 常见问题 (FAQ)

### Q：KFS 是否支持将数据实时同步到 Kafka 或 Hive 等大数据组件？
A：是的。KFS支持实时数据集成场景，包括湖仓实时数据汇聚和数据实时分发，可适配多种异构目标端（需确认具体版本对目标组件的支持情况）。

### Q：KFS 和 KES 是同一个产品吗？
A：不是。KFS是异构数据同步软件，KES是数据库产品。KFS可以作为KES的同步工具，也可以同步其他数据库到KES，二者是不同产品。

### Q：如果同步过程中 KFS 进程崩溃，数据会丢失吗？
A：不会。KFS支持断点续传和事务完整性保证，节点故障重启后会自动恢复同步，基于事务单位保证交易完整性。

### Q：如何指定只同步特定的表，而不是所有表？
A：可以通过配置 `property=replicator.filter.replicate.do` 参数来指定同步范围，例如 `flysync.*` 表示同步 flysync 库下的所有表，或指定具体表名。

### Q：KFS 支持哪些源端数据库？
A：支持多种主流关系型数据库、开源数据库、云数据库及消息队列，包括Oracle、MySQL、MariaDB、SQL Server、KingbaseES等。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
