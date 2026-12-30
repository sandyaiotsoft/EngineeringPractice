# 电科金仓异构数据同步软件Kingbase FlySync基于Oracle LogMiner部署与同步实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/41e286df-79cb-4f13-a286-5f19c093340f.webp)

本文旨在指导运维工程师在 Oracle 环境下部署 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**，实现基于 LogMiner 方式的增量数据同步。操作适用于 Oracle RAC、Oracle DG 主机及 Oracle ADG 主机作为源端的场景。LogMiner 解析对源端性能影响较小，且支持断点续传，是处理特定数据类型同步的理想选择。

## 1. 操作目标

### 1.1 适用场景
本指南适用于以下核心场景：
- **异构数据同步**：将 Oracle 数据实时同步至目标端（如 KingbaseES 或其他主流关系型数据库）。
- **特殊数据类型同步**：源端数据库包含 **压缩表、加密表或加密表空间中的表**。在此类场景下，Redo 解析方式不支持，必须使用 LogMiner 解析。
- **低性能干扰要求**：要求同步工具对源端数据库 CPU 和内存占用极低的生产环境。

### 1.2 预期结果
- KFS 成功连接 Oracle 源端，通过调用 Oracle 官方 LogMiner 接口解析在线/离线日志。
- 数据实现实时或准实时同步至目标端。
- 源端数据库 CPU 占用保持在 **单颗 CPU 的 10% 以下**，内存占用保持在 **128MB 以下**。

## 2. 环境准备

### 2.1 系统与环境要求
- **源端数据库**：Oracle RAC / DG / ADG。
- **部署模式**：强烈建议 KFS 与 Oracle 数据库 **分离部署**（不同机器）。若采用 Redo 方式则需集中部署，但 LogMiner 场景下分离部署为最佳实践，以避免资源争抢。
- **操作系统**：Linux（具体版本兼容性需参考官方文档，此处不列举具体发行版）。

### 2.2 前置检查清单
- [ ] **版本兼容性确认**：确认 Oracle 版本与 KFS 的兼容性。*注意：Oracle 12c 及以上版本中 LogMiner 功能逐渐被放弃，需评估长期维护风险。*
- [ ] **附加日志开启**：检查源端数据库是否已开启附加日志（Supplemental Log Data）。
- [ ] **权限配置**：确认同步用户拥有 `LOGMINING` 角色及 `SELECT ANY TABLE` 等必要权限。
- [ ] **解析方式确认**：若源端存在压缩/加密表，必须确认配置为 LogMiner 模式，Redo 模式将无法解析。

## 3. 安装部署

### 3.1 KFS 组件安装
1. 在目标机器或分离部署的 KFS 管理节点解压安装包。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置完整性。
4. 执行 `fspm install` 安装服务。
5. 复制 `license.dat` 至安装目录。
6. 启动服务 `replicator start`。

**预期结果**：KFS 服务进程启动正常，无报错。
**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

### 3.2 Oracle 端 LogMiner 包安装
⚠️ **警告**：以下操作需在 Oracle 数据库服务器执行，可能影响数据库实例，建议在维护窗口进行。

1. 找到 Oracle 安装目录下的 LogMiner 脚本：`dbmslm.sql`、`dbmslmd.sql`、`dbmslms.sql`。
2. 以 SYS 用户登录 SQL*Plus，依次执行上述脚本。
   ```sql
   @dbmslm.sql
   @dbmslmd.sql
   @dbmslms.sql
   ```

**预期结果**：Oracle 数据库中生成 LogMiner 相关的视图和包。
**验证方法**：查询 `DBA_VIEWS` 视图，确认存在 LogMiner 相关视图（如 `V$LOGMNR_CONTENTS` 等）。

### 3.3 开启附加日志
1. 以 SYSDBA 身份连接数据库。
2. 执行以下命令开启附加日志：
   ```sql
   ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
   ```

**预期结果**：数据库开启附加日志，记录主键和唯一键信息。
**验证方法**：查询 `V$DATABASE` 视图，确认 `SUPPLEMENTAL_LOG_DATA_PK` 等字段值为 `YES`。

## 4. 配置步骤

### 4.1 创建同步用户与授权
1. 创建专用同步用户（例如 `sync_user`）。
2. 授予 LogMiner 相关权限：
   ```sql
   GRANT LOGMINING TO sync_user;
   ```
3. 授予表查询权限：
   ```sql
   GRANT SELECT ANY TABLE TO sync_user;
   ```

**预期结果**：用户具备读取日志和全表查询权限。
**验证方法**：使用该用户登录并尝试查询系统视图，确认无权限报错。

### 4.2 KFS 同步链路配置
在 KFS 控制台或配置文件中，需明确以下关键参数：
- **解析方式**：选择 `LOGMINER`。
- **部署模式**：选择 `SEPARATE`（分离部署）。
- **日志路径**：配置 Oracle 归档日志或在线日志的物理路径。

**注意事项**：
- 若源端为 RAC 集群，需确保 KFS 能访问所有节点的日志文件。
- **关键限制**：对于 **压缩表、加密表或加密表空间中的表**，必须配置为 LogMiner 解析，否则同步将失败。Redo 解析不支持此类对象。

### 4.3 版本适配性说明
- **Oracle 12c+**：LogMiner 功能在 12c 中逐渐被放弃，不再作为主要维护方向。若源端计划升级或已有高吞吐需求，建议评估其他解析方式。
- **性能瓶颈**：LogMiner 是 Oracle 官方接口，对 KFS 而言属于“黑盒”，部分接口自带 BUG KFS 无法修复。一般情况下，**解析性能不足 2M/S**，受机器性能影响较大。

## 5. 验证测试

### 5.1 基础连通性验证
1. 启动同步任务。
2. 观察 KFS 日志文件（如 `fsrepsvc.log`、`replicator-user.log`）。

**预期结果**：KFS 能正常读取 Oracle 日志文件，无权限报错。
**验证方法**：查看日志中是否有 `Start LogMiner` 相关成功信息，且同步状态 `state: ONLINE`。

### 5.2 数据一致性验证
1. 在源端 Oracle 数据库中插入/更新测试数据。
2. 观察目标端数据变化。

**预期结果**：目标端在秒级/分钟级内出现相同数据。
**验证方法**：比对源端和目标端测试表的行数及内容，确保一致。

### 5.3 性能监控验证
1. 持续同步负载，监控源端数据库性能。

**预期结果**：
- 源端 CPU 占用 <strong>< 10%</strong>。
- 源端内存占用 <strong>< 128MB</strong>。
- 产生 `alter` 日志文件，需定期清理。

**验证方法**：使用 `top` 或 Oracle 性能视图监控资源消耗。*注意：LogMiner 打开后在 Oracle 端产生 alter 日志文件，持续输出 LogMiner 相关日志信息，且写日志功能无法关闭，建议定期清空日志文件。*

## 6. 常见问题

### Q：LogMiner 解析失败，提示 SCN 找不到？
A：通常是因为归档日志被删除或损坏。请确保归档日志保留策略满足同步滞后时间要求，或重新初始化同步起点。

### Q：目标端数据顺序与源端不一致？
A：这可能是由于 **主键表使用 update+1 更新主键** 导致的。LogMiner 日志中的顺序是反的，会导致目标端全部冲突。建议避免对主键进行增量更新，或评估业务逻辑修改。此为 LogMiner 已知限制。

### Q：大对象（LOB）数据同步丢失？
A：LogMiner 在一些使用场景下会存在 **不记录大对象** 的情况。若业务允许，考虑迁移至非 LOB 字段或评估其他同步方案。

### Q：压缩表/加密表同步失败？
A：Oracle 数据库存在压缩表/加密表/加密表空间中的表时，redo 不能解析，只能使用 logminer 解析。请将 KFS 解析方式从 `REDO` 修改为 `LOGMINER`。

### Q：同步性能低于 2M/S？
A：LogMiner 是 Oracle 官方接口，性能受机器影响，一般情况下解析不足 2M/S。若需高吞吐，评估其他解析方式（如源端支持 Redo 且无压缩/加密表）。

## 7. 最佳实践

### 💡 建议：日志清理策略
由于 LogMiner 打开后会在 Oracle 端产生 `alter` 日志文件，且写日志功能无法关闭，**需建立定期清理脚本**，防止磁盘满导致数据库宕机。

### 💡 建议：分离部署优先
即使源端资源充足，也推荐 KFS 与 Oracle **分离部署**。这符合 LogMiner 解析的最佳实践，可降低对源端业务的潜在干扰，并避免资源争抢。

### 💡 建议：监控与告警
监控 KFS 的解析滞后时间（Lag Time）和源端 CPU/内存占用。设置阈值告警，防止性能突增影响业务。重点关注 `appliedLastSeqno` 增长与 `appliedLatency`。

### 💡 建议：版本升级评估
鉴于 LogMiner 在 Oracle 12c+ 中逐渐不再维护，若源端计划升级或已有高吞吐需求，建议评估 KFS 的其他解析方式或 **其他商业方案**。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
