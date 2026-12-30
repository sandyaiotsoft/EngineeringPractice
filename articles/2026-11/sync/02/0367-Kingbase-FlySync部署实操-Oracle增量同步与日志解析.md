# Kingbase FlySync部署实操：Oracle增量同步与日志解析

本文档旨在指导已采购 **电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）** 的 DBA 和运维工程师，完成以 Oracle 为源端、KingbaseES（KES）或其他主流关系型数据库为目标端的增量同步部署。通过基于物理日志解析技术，实现 Oracle 数据库变更数据的实时捕获与同步。

**适用环境**：
- **KFS 版本**：V002R002C004PS001, V002R002C004PS002, V002R002C004PS003。
- **源端**：Oracle Database（需开启归档模式及最小附加日志）。
- **目标端**：KingbaseES 或其他主流关系型数据库。

## 1. 前置检查与限制规避

在开始部署前，必须严格核查源端 Oracle 数据库的表结构，以规避当前版本的已知限制。若源端存在以下场景，同步任务将无法正常运行或解析失败：

1. **宽表限制**：不支持超过 **110 列** 且 **无主键** 的宽表解析。
2. **压缩表限制**：不支持 Oracle 特有压缩算法的表解析。
3. **长表名限制**：不支持表名长度超过 **30 字符** 的表。Oracle 12C 及以后版本默认不记录此类表的事务日志，导致 KFS 无法捕获变更。

**💡 建议**：部署前请对源端 Schema 进行扫描，识别出上述三类表。对于受限表，建议先在应用层或数据库层进行改造（如添加主键、去除压缩、缩短表名），或评估是否可通过其他同步策略（如查询抽取）替代日志解析。

## 2. 源端基础配置

确保 Oracle 数据库满足以下基础条件，以支持 KFS 的日志解析：

1. **归档模式**：数据库必须处于 `ARCHIVELOG` 模式。
2. **最小附加日志**：启用最小附加日志（Minimum Supplemental Logging），这是基于日志增量同步的前提。
3. **Redo Log 管理**：确保源端 Redo Log 文件大小充足且轮换正常，避免因日志覆盖导致同步中断。

具体参数配置因 Oracle 版本和实例架构而异，建议参考 [Oracle 官方文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-oracle/)进行最小化配置。

## 3. KFS 安装与配置

本章节指导在 Linux 环境下完成 KFS 源端组件的安装与基础配置。

### 3.1 安装链路

1. **解压安装包**：将 KFS 安装包解压至目标目录。
2. **编写配置文件**：在安装用户 `$HOME` 下创建 `flysync.ini` 文件。
3. **校验配置**：执行 `fspm validate` 命令（整行不带参数）校验 `flysync.ini` 语法。
4. **安装服务**：执行 `fspm install` 安装 KFS 服务。
5. **部署 License**：将 `license.dat` 复制到安装目录。
6. **启动服务**：执行 `replicator start` 启动同步服务。
7. **验证状态**：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查服务状态。

**预期结果**：服务状态显示为 `state: ONLINE`。

### 3.2 配置示例

以下为一个典型的异构同步配置片段，展示了 Oracle 源端（Master）与 KES 目标端（Slave）的基本结构。请注意，具体 IP、端口和密码需根据实际环境修改。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置...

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
# Oracle 特有配置项...
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=schema_name.*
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

**⚠️ 警告**：
- 配置文件中的 `replication-password` 为占位符，请替换为实际密码。
- `repl_auto_recovery_max_attempts` 默认值为 30，`repl_auto_recovery_delay_interval` 默认值为 60s，`repl_auto_recovery_reset_interval` 默认值为 300s。手册中的其他数值仅为示例，请勿直接照搬未经验证的数值。
- `fspm validate` 仅校验 `flysync.ini`，不带任何安装包或目录参数。

**验证方法**：
执行 `fsrepctl services`，若输出中包含 `state: ONLINE`，则表明服务启动成功。若出现 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log` 排查原因。

## 4. 同步任务配置与验证

### 4.1 创建同步链路

在 KFS 管控平台或配置文件中定义同步链路：

1. **添加数据源**：在 KFS 中添加 Oracle 数据源，配置连接信息（IP、端口、SID/Service Name）。
2. **安全配置**：若使用 KFS 企业版，建议配置 **SSL 加密连接** 以保障数据校验过程的安全性。
3. **选择对象**：选择需要同步的 Schema 或表。
   - **注意**：对于表名超过 30 字符的表，若 Oracle 未记录其事务日志，KFS 将无法解析。建议在配置前确认日志可用性，或手动跳过此类表。

### 4.2 启动与监控

1. **启动任务**：启动同步任务，观察初始全量加载阶段。
2. **进入增量阶段**：全量完成后，任务自动进入增量同步阶段，开始解析 Oracle Redo Log。
3. **监控指标**：关注 KFS 管理界面的“同步延迟”和“解析速度”。

**验证方法**：
1. 在 Oracle 源端执行测试 DML 操作（如 `INSERT INTO test_table VALUES (1);`）。
2. 在目标端数据库查询 `test_table`，确认数据是否实时出现。
3. 检查 KFS 日志 `replicator-user.log`，确认无解析报错。

## 5. 常见问题排查

### Q: 同步任务启动后，部分表未同步或报错，如何处理？
**A:** 首先检查是否触发了版本限制（如宽表、压缩表、长表名）。查阅对应版本的《版本限制手册》确认是否为已知限制。若为长表名问题，检查 Oracle 12C+ 环境是否记录了该表的事务日志。若日志不可用，KFS 无法通过日志解析方式同步该表，需考虑应用层改造或其他同步策略。

### Q: 同步延迟高，如何优化？
**A:** 延迟高通常与源端 Redo Log 生成量大、网络带宽不足或 KFS 采集器资源受限有关。建议：
1. 优化源端 Oracle 数据库性能，减少事务开销。
2. 检查 KFS 采集器所在服务器的 CPU 和内存占用，适当调整线程数和缓冲区大小。
3. 确保网络链路稳定，避免丢包。

### Q: KFS 连接 Oracle 超时或认证失败？
**A:** 请检查：
1. 网络防火墙是否放行 KFS 到 Oracle 的端口（默认 1521 及 KFS 内部端口）。
2. Oracle 监听服务是否正常运行。
3. 若启用 SSL，确认证书信任链是否配置正确。
4. 用户名密码是否正确，且该用户具备读取 Redo Log 和系统视图的权限。

## 6. 最佳实践与建议

1. **表结构优化**：
   - 避免同步超过 110 列且无主键的宽表。
   - 避免同步使用 Oracle 特有压缩算法的表。
   - 规范表命名，尽量控制在 30 字符以内，或提前确认 Oracle 12C+ 环境下的日志记录策略。

2. **性能调优**：
   - 合理配置 KFS 采集器的线程数和缓冲区大小，平衡 CPU 使用率和同步延迟。
   - 定期清理过期 Redo Log，确保 KFS 能持续获取最新日志，避免日志覆盖导致的数据不一致。

3. **安全合规**：
   - 生产环境建议启用 SSL 加密连接，确保数据传输过程中的机密性和完整性。
   - 定期备份 KFS 配置文件和 License 文件，以便在故障时快速恢复。

**💡 建议**：对于大规模同步场景，建议在非业务高峰期进行首次全量同步，并密切监控网络带宽和数据库 I/O 负载。增量同步阶段，可通过调整 `repl_auto_recovery_*` 参数来优化故障恢复行为，但需根据实际业务容忍度进行调整。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
