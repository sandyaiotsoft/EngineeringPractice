# 电科金仓异构数据同步软件Kingbase FlySync（KFS）部署与配置指南

本文旨在为DBA和运维工程师提供<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的部署与配置实操指南。KFS是一款面向异构数据平台的同步软件，核心能力涵盖变更数据捕获（CDC）、实时/增量同步、断点续传及双向同步，广泛适用于异地容灾、数据集中共享及云迁移等场景。

**操作目标**：完成KFS基础部署，建立源端到目标端的单向或双向同步链路，确保数据在多种主流数据库及数据源间的实时传输。

**适用环境**：Linux操作系统，已安装Java运行环境，源端与目标端数据库已开启归档或日志模式。

## 1. 环境准备

在开始部署前，必须确保运行环境满足KFS的基本要求。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，但需确保源端数据库处于可捕获变更的状态。

### 1.1 系统与环境要求
- **操作系统**：推荐CentOS 7/8、RedHat 7/8或SUSE Linux Enterprise Server 12/15。
- **Java依赖**：需安装JDK 8或更高版本，确保`java`命令在系统PATH中可用。
- **磁盘空间**：建议预留至少10GB空间用于安装目录、日志文件及临时数据。若涉及大量全量数据迁移，需根据数据量额外规划存储空间。

### 1.2 前置检查清单
1. **端口可用性检查**：KFS实例的`rmi-port`默认为11000，`kufl-port`默认为3112。请确保这些端口未被其他服务占用。
   ```bash
   netstat -anp | grep 11000
   netstat -anp | grep 3112
   ```
2. **数据库账号权限**：
   - **源端**：需具备读取数据库日志或日志解析权限的用户（如特定数据库的日志解析用户，或具备`REPLICATION SLAVE`权限的用户）。
   - **目标端**：需具备`INSERT`、`UPDATE`、`DELETE`及`DDL`执行权限的用户。

💡 **建议**：在生产环境中，建议为KFS分配独立的资源配额，并配置防火墙规则，仅允许KFS节点间及KFS与数据库间的通信，以保障数据安全。

## 2. 安装部署

KFS的安装过程相对标准化，主要涉及解压、配置初始化及服务启动。请确保以非root用户（如`kfs`）执行以下操作。

### 2.1 下载与解压
从官方渠道获取KFS安装包（通常为`.tar.gz`格式），并解压至目标目录。
```bash
# 示例：解压安装包至 /opt/kfs
tar -zxvf kfs-installer.tar.gz -C /opt/kfs
cd /opt/kfs
```
**预期结果**：目录结构包含`bin`、`conf`、`lib`等标准子目录。

### 2.2 初始化环境
在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。这是KFS的核心配置文件，定义了安装路径、端口、角色及同步参数。

**关键配置示例**：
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
- `rmi-port` 默认为11000，`kufl-port` 默认为3112。
- `repl_auto_recovery_*` 参数为恢复参数默认值：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。
- `property=replicator.filter.replicate.do=flysync.*` 用于指定同步范围，此处示例为同步`flysync`模式下的所有对象。

### 2.3 服务启动与状态检查
使用 `fspm` 工具进行验证和安装，然后启动服务。
```bash
# 1. 校验配置
fspm validate

# 2. 安装/初始化环境
fspm install

# 3. 复制license.dat到安装目录
cp /path/to/license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

**预期结果**：`replicator start` 命令执行后，应看到服务启动成功的提示信息。

### 2.4 验证安装成功
检查服务进程状态及端口监听情况。
```bash
# 检查服务状态
fsrepctl services
# 或针对特定服务
fsrepctl -service replicator status
```
**预期结果**：
- 进程列表中应包含KFS相关进程。
- 执行 `fsrepctl services` 应看到 `state: ONLINE`。
- `netstat -anp | grep 11000` 和 `netstat -anp | grep 3112` 应显示端口处于 `LISTEN` 状态。

💡 **建议**：在启动服务前，务必确认 `license.dat` 已正确放置，否则服务可能无法启动或功能受限。

## 3. 配置步骤详解

KFS的强大之处在于其灵活的配置能力，支持按需定制同步、双向同步及高可用部署。

### 3.1 同步范围与过滤配置
默认情况下，KFS可能同步所有对象。通过 `property=replicator.filter.replicate.do` 可以精确控制同步范围。
- **指定模式/表**：例如 `property=replicator.filter.replicate.do=schema1.table1,schema2.*`。
- **正则过滤**：支持使用正则表达式进行更精细的对象过滤，减少不必要的数据传输。

### 3.2 高可用与容错配置
KFS支持断点续传和自动恢复，适用于异地容灾及主备集群切换场景。
- **断点续传**：在 `flysync.ini` 中配置 `repl_auto_recovery_max_attempts` 等参数，确保在数据库重启或网络中断后，KFS能自动从断点继续同步，确保事务完整性。
- **双向同步**：通过配置多个 `master` 和 `slave` 角色，可实现双活容灾场景下的双向数据同步。

⚠️ **警告**：配置高可用集群时，需确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 中的节点列表准确无误，且节点间网络互通。

### 3.3 配置重载与生效
修改 `flysync.ini` 后，需重新加载配置。
```bash
# 重载配置
fsrepctl reload
```
**预期结果**：服务日志中应出现配置重载成功的记录。

## 4. 验证测试

部署完成后，必须进行全面的验证测试，确保同步链路通畅及数据一致性。

### 4.1 基础链路连通性测试
1. **端口连通性**：确保KFS节点与源/目标数据库之间的网络连通，特别是 `rmi-port` (11000) 和 `kufl-port` (3112) 及相关数据库端口。
2. **服务状态**：再次执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。

### 4.2 数据同步功能验证
1. **DML同步**：在源端数据库插入一条测试记录。
   ```sql
   INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');
   ```
2. **目标端检查**：在目标端数据库查询该记录。
   ```sql
   SELECT * FROM test_table WHERE id = 1;
   ```
**预期结果**：目标端应能实时（或毫秒级延迟）看到该条记录。

3. **DDL同步**：在源端执行 `CREATE TABLE` 或 `ALTER TABLE` 操作，检查目标端是否同步执行。

### 4.3 异常恢复验证
模拟数据库重启或网络中断，观察KFS是否能自动恢复并继续同步。
- **操作**：重启源端数据库或断开KFS与源端的网络连接几分钟后恢复。
- **验证**：检查KFS日志 `fsrepsvc.log` 和 `failure_record_file.log`，确认是否有断点续传记录，并检查目标端数据是否完整。

💡 **建议**：在生产环境正式启用前，建议进行至少一次完整的故障切换演练，验证断点续传和数据一致性校验功能。

## 5. 常见问题

### Q: KFS安装过程中，如何确认端口是否被占用？
A: KFS默认使用 `rmi-port` (11000) 和 `kufl-port` (3112)。请在安装前使用 `netstat -anp | grep 11000` 和 `netstat -anp | grep 3112` 检查端口可用性。

### Q: 如何指定只同步特定的表或字段，而不是全量同步？
A: 在 `flysync.ini` 配置文件中，使用参数 `property=replicator.filter.replicate.do` 指定需要同步的表对象，并支持通过正则表达式进行更精细的过滤。

### Q: KFS支持Oracle数据库吗？是否需要修改Oracle配置？
A: 支持。KFS支持Oracle无侵入式远程日志解析，将Oracle日志传输到第三方服务器上进行增量数据捕获，无需侵入生产库。

### Q: 部署完成后，如何验证同步链路是否正常？
A: 检查KFS服务进程是否运行正常，监听端口（11000/3112）是否处于LISTEN状态。可通过源端插入测试数据，观察目标端是否实时同步，并检查KFS日志中是否有解析成功记录。

### Q: 如果同步过程中数据库重启，数据会丢失吗？
A: 不会。KFS支持断点续传功能。在数据库重启、主备集群切换或同步软件故障后，KFS能够自动恢复并继续同步，确保事务完整性。

## 6. 最佳实践

### 6.1 生产环境部署建议
- **资源隔离**：为KFS分配独立的CPU和内存资源，避免与业务数据库争抢资源。
- **监控集成**：将KFS的日志文件（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`）接入日志监控系统，设置关键错误告警。

### 6.2 性能优化提示
- **并行解析**：KFS支持多线程并行解析和入库，可根据服务器CPU核心数调整线程数，提升同步吞吐量。
- **事务合并**：启用小事务合并入库功能，减少目标端的写入压力。
- **传输压缩**：启用数据传输压缩，降低网络带宽消耗，特别适用于跨地域同步场景。
- **资源配额**：配置CPU占用率限制（如5%以内），防止KFS同步任务影响业务数据库性能。

### 6.3 安全与备份策略
- **密码管理**：`flysync.ini` 中的 `replication-password` 应妥善保管，建议使用环境变量或加密存储。
- **定期备份**：虽然KFS支持断点续传，但仍建议定期备份源端和目标端的关键数据，以防极端情况下的数据丢失。

💡 **建议**：对于高并发场景，建议结合KFS的企业版特性，利用其最小数据同步延迟50ms的能力，优化应用层的数据读取策略，以实现最佳的用户体验。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
