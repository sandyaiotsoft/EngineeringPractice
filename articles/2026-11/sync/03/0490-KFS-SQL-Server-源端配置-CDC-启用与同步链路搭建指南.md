# KFS SQL Server 源端配置：CDC 启用与同步链路搭建指南

本文旨在指导运维工程师完成<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>针对 SQL Server 源端的 CDC（变更数据捕获）配置。通过执行官方提供的 CDC 启用脚本，**实现 SQL Server 2008 至 2022 版本数据库的在线不停机数据同步**。操作过程基于增量日志读取，对线上业务无负面影响，确保数据迁移与同步链路的安全稳定。

## 1. 操作目标

### 1.1 适用场景与环境
本指南适用于需要将 SQL Server 数据实时同步至金仓数据库或其他目标库的场景。**KFS 支持 SQL Server 2008/2012/2014/2016/2017/2019/2022 版本**作为源端，但不支持 Express 版本。操作环境需满足 KFS 运行基础要求，且源端 SQL Server 数据库处于正常读写状态。

## 2. 环境准备

### 2.1 前置检查清单
在执行配置前，请确保满足以下条件：
1. **版本确认**：确认 SQL Server 为非 Express 版本。
2. **网络连通**：KFS 运行主机需能访问 SQL Server 的默认端口（1433）或自定义端口。
3. **权限预备**：
   - **sa 权限**：用于执行 CDC 启用脚本，需具备系统管理员权限。
   - **同步账号**：需创建专用同步账号，具备读取 CDC 日志及业务表的权限。

## 3. 安装部署与 CDC 启用

### 3.1 定位 CDC 脚本目录
进入 KFS 安装目录，找到 SQL Server 专用的 CDC 脚本路径。
```bash
# 进入 KFS 安装目录下的 replicator 组件
cd /opt/kfs/install/flysync-replicator/extractors/mssql-cdc
```
**预期结果**：终端成功进入 `mssql-cdc` 目录，能看到 `setupCDC.sh`、`setupCDC.conf` 等文件。

### 3.2 配置 `setupCDC.conf` 关键参数
编辑 `setupCDC.conf` 文件，填入源端数据库连接信息。
```ini
# setupCDC.conf 关键配置示例
db_host=DB_HOST
db_name=YourDatabaseName
sa_user=sa
sa_pass=YourSaPassword
source_user=sync_user
source_password=YourSyncPassword
specific_path=/var/opt/mssql/data
file_group_size=16GB
```
**参数说明**：
- `db_host`：数据库 IP，若为非默认端口，格式通常为 `IP:Port`（如 `DB_HOST:1434`）。
- `sa_user` / `sa_pass`：启用 CDC 所需的高权限账号，**⚠️警告**：配置完成后请立即清理 shell 历史记录或修改文件权限，防止敏感信息泄露。
- `file_group_size`：控制日志文件组大小，默认 16GB。

### 3.3 执行 CDC 启用脚本
使用 `sa` 权限执行脚本以启用数据库 CDC 功能。
```bash
# 赋予脚本执行权限
chmod +x setupCDC.sh

# 执行脚本（根据提示输入 sa 密码或依赖配置文件）
./setupCDC.sh
```
**验证方法**：执行后应看到脚本输出“CDC enabled successfully”或类似成功提示。在 SQL Server 中查询 `sys.dm_cdc_log_scan_sessions`，若返回结果或日志目录有活动记录，则表明 CDC 已生效。

## 4. 配置步骤

### 4.1 同步链路参数配置
在 KFS 的主配置文件（如 `flysync.ini` 或对应 Extractor 配置）中，指定源端类型为 SQL Server。
```ini
# 示例：配置源端连接参数
-source.dbtype=mssql
-source.host=DB_HOST
-source.port=1433
-source.user=sync_user
-source.pass=YourSyncPassword
-source.db=YourDatabaseName
-source.schema=dbo
```
**关键点**：`-source.dbtype` 必须严格设置为 `mssql`，以激活对应的 CDC 提取器逻辑。

### 4.2 非默认端口适配示例
若 SQL Server 未使用默认 1433 端口，需同步修改两处配置：
1. 在 `setupCDC.conf` 中，`db_host` 需写为 `IP:Port` 格式。
2. 在 KFS 同步配置中，`-source.port` 需改为实际端口号。
```ini
# 示例：非默认端口 1434 的配置
db_host=DB_HOST:1434
...
-source.port=1434
```

## 5. 验证测试

### 5.1 源端 CDC 状态验证
登录 SQL Server 数据库，执行以下 SQL 检查 CDC 是否启用：
```sql
SELECT name, is_cdc_enabled FROM sys.databases WHERE name = 'YourDatabaseName';
```
**预期结果**：`is_cdc_enabled` 列应返回 `1`。

### 5.2 KFS 同步链路连通性测试
启动 KFS 提取器服务，观察日志文件 `replicator-user.log` 或 `fsrepsvc.log`。
```bash
# 查看日志最后 50 行
tail -n 50 /opt/kfs/install/log/replicator-user.log
```
**验证方法**：日志中不应出现连接拒绝或权限错误，且应能看到持续读取日志序列号（LSN）的记录，表明 KFS 已成功连接并读取 SQL Server 的增量数据。

## 6. 常见问题 (FAQ)

### Q：KFS 支持哪些版本的 SQL Server 作为源端？
A：支持 SQL Server 2008, 2012, 2014, 2016, 2017, 2019, 2022 版本。请注意，不支持 Express 版本。

### Q：如果 SQL Server 使用的是非默认端口，`setupCDC.conf` 中 `db_host` 如何配置？
A：通常建议尝试 `IP:Port` 格式（如 `DB_HOST:1434`）。同时需确保 KFS 主配置中的 `-source.port` 参数也同步修改为对应端口。

### Q：启用 CDC 脚本 `setupCDC.sh` 需要什么样的数据库权限？
A：需要 `sa` 用户或具有等效系统管理员权限的账号，因为启用 CDC 涉及修改数据库系统设置和创建内部对象。

### Q：`setupCDC.conf` 中的 `file_group_size` 参数默认是多少？
A：默认值为 16GB。该参数用于控制 CDC 日志文件组的切割策略，具体行为需参考对应版本的详细配置文档。

### Q：从 SQL Server 进行全量迁移时，源端需要额外配置吗？
A：全量迁移通常依赖于快照或特定导出机制，CDC 主要用于增量同步。一般不需要修改 CDC 配置，但需确认 KFS 全量读取模式下的连接参数是否正确。

## 7. 最佳实践

💡 **建议定期清理 SQL Server 事务日志**，避免 CDC 读取堆积导致存储压力或性能下降。
💡 **建议使用专用低权限账号作为 `source_user`**，仅授予 CDC 读取权限及业务表查询权限，遵循最小权限原则，提升系统安全性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
