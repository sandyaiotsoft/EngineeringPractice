# 从Oracle到金仓：KFS基于LogMiner的部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4956cef6-3262-44ca-a0de-565242e5d923.webp)

本文档旨在指导 DBA 和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>基于 LogMiner 技术，从 Oracle 数据库向 KingbaseES 或其他主流关系型数据库进行实时增量数据同步的部署与配置。

**适用环境**：
- **源端**：Oracle RAC、Oracle DG 主机、Oracle ADG 主机（注意：若源端为 Oracle ADG 备机，由于只读特性，LogMiner 方式不可用，仅支持 Redo 方式）。
- **目标端**：KingbaseES 或其他主流关系型数据库。
- **部署模式**：支持集中部署与分离部署。

## 1. 操作目标

本次操作的核心目标是建立一条稳定、低延迟的数据同步链路。通过配置 KFS 的 LogMiner 解析器，实时捕获 Oracle 源端的日志变更，并应用至目标端。

**关键前提**：
- **LogMiner 适用场景**：适用于 Oracle RAC 和 Primary DG 主机。对于**压缩表或加密表**，KFS 不支持 Redo 解析，**必须使用 LogMiner 方式**。
- **ADG 备机限制**：若源端为 Oracle ADG 备机，由于是只读状态，LogMiner 解析后的中间数据无法写回数据库，因此**仅支持 Redo 解析方式**。
- **性能预期**：LogMiner 对源端性能影响较小，经验值 CPU 占用 < 10%，内存占用 < 128MB。需注意，LogMiner 作为 Oracle 官方接口，解析性能有限，一般解析速度不足 2M/S。

## 2. 环境准备

在开始安装前，请确保满足以下环境与前置条件。

### 2.1 源端类型确认

请根据实际架构选择解析方式：
- **Oracle RAC / Primary DG**：支持 LogMiner 和 Redo 两种方式。若存在压缩/加密表，强制使用 LogMiner。
- **Oracle ADG 备机**：仅支持 Redo 方式。

### 2.2 部署模式选择

- **集中部署**：KFS 与 Oracle 数据库部署在同一台机器。适用于 Redo 解析方式，或 ESV7 兼容模式（需读取本地文件）。
- **分离部署（推荐）**：KFS 与 Oracle 数据库分离。适用于 LogMiner 方式，特别是当客户不允许 KFS 与数据库同机部署时。

### 2.3 NFS 配置（分离部署关键步骤）

⚠️ **警告**：若采用分离部署模式，KFS 无法直接访问本地 Oracle 日志目录，**必须配置 NFS 服务**。

1. 在 Oracle 服务器端，将包含 Redo/Archive Log 的目录共享为 NFS。
2. 在 KFS 服务器端，挂载该 NFS 共享目录。
3. **验证方法**：在 KFS 服务器执行 `mount | grep <nfs-mount-point>`，确保挂载成功且 KFS 进程用户对该目录具有读取权限。

## 3. 安装部署

### 3.1 解压与初始化

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/
cd /opt/kfs/install
```

### 3.2 编写 flysync.ini

在安装用户 $HOME 目录下创建 `flysync.ini`。对于 LogMiner 场景，需配置源端为 Oracle 类型。

**示例配置（LogMiner 分离部署）**：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=false
# 若需 HA，需配置 repl_ha_local_cluster_* 等参数

[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 关键：指定使用 logminer 解析
property=replicator.extractor.dbms.serverId=1001
# 分离部署时，若需指定日志路径，确保 NFS 挂载点正确
# 注意：LogMiner 方式不需要配置 ASM 相关参数
```

### 3.3 验证与安装

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制 License
cp license.dat /opt/kfs/install/

# 4. 启动服务
replicator start
```

**验证方法**：
执行 `fsrepctl services`，确认状态为 `state: ONLINE`。若状态为 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤

### 4.1 LogMiner 特殊配置

**无 ASM 参数要求**：LogMiner 方式解析 Oracle 日志时，**不需要配置 ASM 相关参数**，简化了部署复杂度。

### 4.2 ADG 备机特殊配置（若使用 Redo 方式）

若源端确认为 Oracle ADG 备机，必须使用 Redo 方式，并配置中间数据写入文件，避免写回只读数据库。

```ini
[oracle_adg_slave]
role=slave
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 关键：将 KUFL 数据源指向文件
property=replicator.store.kufl.dataSource=file_metadata
```

### 4.3 版本适配与日志维护

- **Oracle 11g**：开启 LogMiner 后会产生 `alter` 日志文件，该行为在 10.2.05 版本引入且无法关闭。**需定期清空或轮转 alter 日志**，避免磁盘空间耗尽。
- **Oracle 12c+**：LogMiner 功能在 Oracle 12c 中逐渐被放弃，不再维护。建议评估升级 Oracle 原生 CDC 方案或接受其性能限制。

## 5. 验证测试

### 5.1 链路连通性验证

1. 在 Oracle 源端执行 DML 操作（INSERT/UPDATE/DELETE）。
2. 在 Kingbase 目标端查询对应表，确认数据变更是否实时同步。
3. 检查 KFS 日志 `replicator-user.log`，确认无解析报错。

### 5.2 性能与资源验证

**关键监控指标**：
- **CPU 占用**：应低于 10%。
- **内存占用**：应低于 128MB。
- **解析速度**：预期解析吞吐量不足 2M/S。若超过此值，需检查是否误配了 Redo 解析或硬件性能瓶颈。

**验证命令**：
```bash
# 监控 KFS 进程资源
top -p <kfs-pid>

# 检查同步延迟
fsrepctl status
```
预期输出中 `appliedLatency` 应随源端 DML 操作增长而小幅波动，`appliedLastSeqno` 应持续增长。

## 6. 常见问题

### Q: 为什么我的 ADG 备机同步失败？
A: Oracle ADG 备机是只读的，LogMiner 方式解析后的中间数据无法保存在数据库中。因此，基于 ADG 备机作为源端时，**仅支持 Redo 解析方式**。若需同步 ADG 备机，请使用 Redo 方式并配置 `property=replicator.store.kufl.dataSource=file_metadata`。

### Q: 源端有压缩或加密表，同步报错？
A: KFS 不支持基于 Oracle 压缩/加密表使用 Redo 解析。请确保在 `flysync.ini` 中配置为 **LogMiner 解析方式**。

### Q: LogMiner 同步速度很慢？
A: LogMiner 是 Oracle 官方接口，KFS 视为黑盒，无法修复接口自带 BUG。其解析性能不高，一般情况下解析速度**不足 2M/S**。这是已知限制，建议评估数据量级，若对实时性要求极高，需考虑其他 CDC 方案或升级 Oracle 原生功能。

### Q: 主键更新导致目标端冲突？
A: 在主键表使用 `update+1` 更新主键时，LogMiner 日志顺序可能反转，导致目标端全部冲突。需避免此类更新模式，或在应用层处理主键变更逻辑。

### Q: 分离部署时，KFS 找不到 Oracle 日志？
A: 检查 NFS 服务是否正常运行，挂载点是否正确，以及 KFS 进程用户是否有读取权限。确保 NFS 挂载点在 KFS 启动前已就绪。

## 7. 最佳实践

💡 **建议采用分离部署**：推荐将 KFS 与 Oracle 数据库分离部署，并通过 NFS 共享日志目录。这样可以**显著减少对源端数据库资源的占用**，避免同步工具与业务数据库争抢 CPU 和内存。

💡 **日志维护策略**：对于 Oracle 11g 环境，务必制定定期清理或轮转 `alter` 日志的策略。由于该日志记录行为无法关闭，磁盘空间耗尽将导致同步中断。

💡 **大对象处理**：注意大对象（CLOB/BLOB）在复杂场景下可能不被 LogMiner 记录。在生产环境使用前，**务必进行大对象同步的专项测试验证**，确认业务容忍度。

💡 **性能监控**：持续监控 KFS 的资源占用，确保 CPU < 10% 且内存 < 128MB。若资源占用超标，请检查是否误配了解析方式或存在大量未提交事务。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
