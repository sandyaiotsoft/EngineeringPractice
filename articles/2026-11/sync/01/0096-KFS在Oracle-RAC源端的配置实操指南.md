# KFS在Oracle RAC源端的配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/83767ef7-7add-4cb7-891a-146fc8f540d6.webp)


本文旨在指导运维工程师在 Oracle RAC 环境中完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）源端的安装与基础配置。操作目标是确保 KFS 实例成功启动，能够连接 Oracle RAC 并捕获变更数据，实现从 Oracle 到 KingbaseES（KES）的稳定同步。

## 1. 环境准备

### 1.1 系统依赖与前置检查
在部署 KFS 之前，必须确保 Oracle 数据库处于 `ARCHIVELOG` 模式，并开启补充日志（Supplemental Logging），这是捕获 CDC 数据的基础。需创建专用的数据库用户，并根据选择的解析方式授予相应权限（如 `SELECT ANY TRANSACTION` 或 `LOGMINER` 角色）。同时，KFS 服务器必须能通过网络访问 Oracle RAC 的 VIP 或 SCAN IP，确保监听端口连通。

### 1.2 软件包准备
下载对应操作系统版本的 KFS 安装包。务必确认 Oracle 客户端库（Instant Client 或完整客户端）已安装，并正确配置 `LD_LIBRARY_PATH` 环境变量，否则 KFS 进程启动时可能因缺少动态库而失败。

## 2. 安装部署

### 2.1 解压与初始化
将安装包上传至目标服务器，解压至指定目录。
```bash
tar -zxvf kfs_linux_x86_64.tar.gz -C /opt/kingbase/
```
**预期结果**：`/opt/kingbase/kfs` 目录下生成 `bin`, `lib`, `conf` 等标准目录结构。

### 2.2 安装服务
执行安装脚本，指定安装用户、路径及 RMI 端口。
- `user`：软件安装运行用户（如 `kfsadmin`）。
- `install-directory`：软件安装路径（如 `/opt/kingbase/kfs`）。
- `rmi-port`：RMI 远程访问端口（示例默认值 11000，需确保未被占用）。

**验证方法**：检查安装日志无报错，服务进程列表中包含 KFS 相关进程。

## 3. 配置步骤

### 3.1 核心配置文件 `flysync.ini`
配置文件位于 `conf/flysync.ini`。在 RAC 环境下，需重点关注以下参数：
- `role`：**源端必须设置为 `master`**。
- `master`：源端 KFS 服务所在服务器 IP 地址。
- `members`：当前服务器 IP 地址（RAC 环境下若为多节点部署，需配置所有节点 IP）。
- `kufl-port`：源端 KFS 服务的 kufl 端口号，默认 3112（需与目标端配置一致）。

### 3.2 Oracle RAC 源端特有配置
KFS 支持基于 Oracle 作为源端的数据同步，提供 **Redo** 和 **Logminer** 两种解析方式。
- **Redo 解析**：直接解析 Redo 日志，性能较高，但对数据库版本和配置有特定要求。
- **Logminer 解析**：基于在线日志解析，灵活性高，需配置 `LogMiner` 相关参数。

在 RAC 环境中，需确保 KFS 能读取到所有节点的归档日志或在线日志。通常通过配置 TNS 连接字符串指向 VIP 或 SCAN IP，或配置集群文件系统访问来实现。

### 3.3 防回环配置（高级功能）
针对 V2R2C4 及以上版本，可启用基于事务的防回环功能，防止数据在 Oracle 和 KES 之间循环同步。
```ini
property=replicator.extractor.dbms.filterTagData=true
```
**注意**：该功能在特定版本（如 V2R2C4）中经过验证，适用于 Oracle 和 KES V8r6 数据源场景。生产环境使用前请确认版本兼容性。

### 3.4 目标端连接配置
配置 KFS 连接目标端 KingbaseES 的参数：
- `replication-host`：目标端数据库 IP。
- `replication-port`：目标端数据库端口。
- `replication-user` / `replication-password`：目标端数据库用户及密码。
- `kingbase-dbname`：目标端 KES 数据库名称。
- `datasource-type`：目标端数据库类型（如 `kingbase` 或 `kes`）。
- `datasource-version`：目标端 KES 版本号。

## 4. 验证测试

### 4.1 服务状态检查
检查 KFS 进程是否运行，端口是否监听。
```bash
ps -ef | grep kfs
netstat -tlnp | grep <rmi-port>
netstat -tlnp | grep <kufl-port>
```
**预期结果**：进程存在，端口处于 LISTEN 状态。

### 4.2 日志捕获验证
在 Oracle RAC 源端执行简单的 DML 操作（INSERT/UPDATE/DELETE）。查看 KFS 源端日志（`logs/flysync.log`），确认是否有对应的捕获记录。检查目标端 KES 数据库，确认数据是否实时同步。

### 4.3 防回环验证
若启用了防回环功能，在 KES 目标端执行修改操作，观察 Oracle 源端是否收到回传数据。**预期结果**：若配置正确，Oracle 端不应收到来自 KES 的回传变更。

## 5. 常见问题

### Q：KFS 在 Oracle RAC 环境下支持哪些数据解析方式？
A：支持 Redo 和 Logminer 两种解析方式。Redo 直接解析日志，性能高；Logminer 基于在线日志解析，灵活性高。

### Q：如何在 KFS 中配置基于事务的防回环功能？
A：在源端 `flysync.ini` 中添加 `property=replicator.extractor.dbms.filterTagData=true`。注意该功能在 V2R2C4 版本中经过验证，需确认版本兼容性。

### Q：`flysync.ini` 中 `role` 参数在源端应设置为什么值？
A：源端必须设置为 `master`，目标端设置为 `slave`。

### Q：配置 KFS 源端时，`kufl-port` 和 `rmi-port` 的作用及默认值是什么？
A：`rmi-port` 为 RMI 远程访问端口，示例默认 11000；`kufl-port` 为 KFS 服务间通信端口，默认 3112。两者需确保不冲突且与目标端一致。

### Q：当 Oracle 源端和目标端 KES 之间出现数据循环同步时，应如何排查？
A：首先确认 KFS 版本是否 >= V2R2C4；其次检查 `property=replicator.extractor.dbms.filterTagData=true` 是否配置在源端 `flysync.ini` 中；最后确认目标端 KES 版本为 V8r6 或兼容版本。

## 6. 最佳实践

💡 **建议**：在高并发场景下，优先评估 Redo 解析方式，因其资源消耗通常低于 Logminer。同时，`replication-password` 等敏感信息建议通过环境变量或加密方式配置，避免明文存储。在启用“基于事务的防回环”功能前，务必在测试环境验证 Oracle 和 KES 版本的兼容性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
