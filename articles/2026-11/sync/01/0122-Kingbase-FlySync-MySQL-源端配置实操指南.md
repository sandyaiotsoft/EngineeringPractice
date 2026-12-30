# Kingbase FlySync MySQL 源端配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3262f67e-704f-4a9c-8661-3d66f03f705c.webp)

本文档旨在指导 DBA 和运维工程师完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)针对 MySQL 源端的配置工作。通过本指南，您将掌握如何正确配置 KFS 以 MySQL 作为数据源，实现增量数据同步或在线迁移。

**操作目标**：在已安装 KFS 的环境中，配置 MySQL 为源端（Master），确保 KFS 能伪装成 MySQL 从机读取 binlog，并成功启动同步服务。
**适用环境**：Linux 操作系统，MySQL 单机环境（5.7/8.0 等主流版本），KFS 已安装并处于离线状态。

## 1. 操作目标与环境准备

### 1.1 适用场景与同步原理

KFS 支持以 MySQL 作为源端进行实时数据同步。其核心原理是利用 MySQL 的 binlog 机制，KFS 同步程序伪装成 MySQL 的 Slave 节点，获取主数据库的 binlog 日志，通过事件解析获取数据并同步至目标端。

**关键前提**：现有资料主要覆盖 MySQL 单机配置场景。若您的 MySQL 架构为 MGR 或 InnoDB Cluster 等高可用集群，配置逻辑可能涉及额外的路由或解析规则，具体兼容性建议联系厂商确认。此外，KFS 的版本序列与数据库产品相互独立，不同版本的配置细节可能存在差异，请务必以您部署的 KFS 版本官方文档为准。

### 1.2 前置检查清单

在开始配置前，请确保满足以下条件：
1.  **MySQL Binlog 开启**：源端 MySQL 必须开启 binlog 功能，且格式建议为 `ROW` 或 `MIXED`。
2.  **同步用户权限**：创建一个专用的同步用户（如 `sync_user`），并赋予 `REPLICATION SLAVE`, `REPLICATION CLIENT`, `SELECT` 等必要权限。
3.  **网络连通性**：确保 KFS 服务器能通过网络访问 MySQL 的监听端口（默认 3306）。
4.  **端口规划**：确认 KFS 实例的 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）未被占用，且防火墙已放行。

## 2. 安装部署与基础环境

本节侧重前置依赖确认。KFS 的安装包解压及基础环境配置（如 `flysync.ini` 的初始创建）需参考通用安装手册。此处重点确认运行依赖。

### 2.1 KFS 运行环境依赖

KFS 依赖于 Java 运行环境（JRE/JDK）。请确保安装目录下包含完整的 JRE 支持。同时，确保操作系统层面的时区设置与 MySQL 一致，避免时间戳解析错误。

### 2.2 服务端口规划

KFS 服务运行涉及多个端口，需在配置文件中明确，并在操作系统防火墙中开放：
*   **RMI 端口**：默认 11000，用于服务间通信。
*   **KUFL 端口**：默认 3112，用于同步数据流传输。
*   **管控平台端口**：默认 8089，用于 Web 管理界面。
*   **服务中心端口**：默认 8090。
*   **比对服务端口**：默认 8091。

**注意**：若使用自定义端口，请确保在 `flysync.ini` 的 `[defaults]` 段中正确配置 `rmi-port` 和 `kufl-port`。

## 3. MySQL 源端配置实操

配置的核心在于 `flysync.ini` 文件中针对 MySQL 源端的服务段定义。

### 3.1 配置文件核心参数详解

在 `flysync.ini` 中，需新增一个服务段，建议命名全部小写，例如 `[mysql_master]`。以下是关键参数说明：

| 参数名 | 说明 | 示例值/建议 |
| :--- | :--- | :--- |
| `role` | 角色定义，源端必须为 master | `master` |
| `datasource-type` | 数据源类型 | `mysql` |
| `replication-host` | MySQL 源端 IP 地址 | `DB_HOST` |
| `replication-port` | MySQL 监听端口 | `3306` |
| `replication-user` | 同步专用用户名 | `sync_user` |
| `replication-password` | 同步专用用户密码 | `<密码>` |
| `datasource-mysql-conf` | MySQL my.cnf 配置文件路径 | `/etc/my.cnf` |
| `enable-heterogeneous-master` | 启用异构主库支持，解决乱码 | `true` |
| `property=replicator.extractor.dbms.serverId` | KFS 伪装成的 Slave Server ID | `1001` (需唯一) |
| `property=replicator.filter.replicate.do` | 同步范围过滤 | `flysync.*` |

### 3.2 配置示例与注意事项

以下是一个标准的 MySQL 源端配置片段：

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

**关键配置解析**：
1.  **Server ID 唯一性**：`property=replicator.extractor.dbms.serverId` 必须设置一个全局唯一的整数。**若与 MySQL 主库或其他 Slave 冲突，MySQL 主库会拒绝连接或产生日志解析错误**，导致同步中断。
2.  **乱码处理**：务必设置 `enable-heterogeneous-master=true`。因为 MySQL 与目标端（如 KingbaseES）可能存在字符集差异，开启此参数后，KFS 会在解析 binlog 时进行必要的字符集转换，避免数据同步到目标端时出现乱码。
3.  **同步范围**：`property=replicator.filter.replicate.do` 用于指定同步范围。例如 `flysync.*` 表示同步 `flysync` 库下所有表的 DML 操作。若需同步特定表，可设置为 `flysync.table_a, flysync.table_b`。
4.  **MySQL 配置文件路径**：`datasource-mysql-conf` 需指向 MySQL 服务器上的 `my.cnf` 绝对路径。KFS 需要读取此文件以获取 MySQL 的连接信息和字符集配置。

## 4. 服务启动与同步验证

配置完成后，需通过命令行工具启动服务并验证链路。

### 4.1 服务状态重置与启动流程

KFS 服务启动前，若之前运行过，建议先重置状态，确保从指定的 binlog 位置开始同步。

1.  **重置服务状态**：
    ```bash
    fsrepctl -service mysql_master reset -all -y
    ```
    **预期结果**：服务状态重置为初始状态，清除之前的同步位点记录。

2.  **启动服务并指定起始位点**：
    使用 `start -online` 命令启动，并通过 `-from-event` 指定 binlog 文件名和偏移量（position）。
    ```bash
    fsrepctl -service mysql_master start -online -from-event mysql-bin.000001:154
    ```
    **预期结果**：服务开始从指定的 binlog 事件位置读取数据，并尝试连接 MySQL 源端。

    **注意**：如果不指定 `-from-event`，服务可能从最新位置开始，导致丢失中间数据。对于在线不停机迁移，必须精确指定起始位点。

### 4.2 验证同步链路正常性

启动后，需验证服务是否成功上线并建立连接。

1.  **检查服务状态**：
    ```bash
    fsrepctl -service mysql_master status
    ```
    **预期结果**：输出中应包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志。

2.  **查看日志文件**：
    检查 KFS 安装目录下的 `fsrepsvc.log` 和 `replicator-user.log`。
    **预期结果**：日志中应出现连接 MySQL 成功、读取 binlog 成功等关键字。若出现 `Access denied` 或 `Server ID conflict`，请检查用户权限和 Server ID 配置。

3.  **数据验证**：
    在 MySQL 源端执行 DML 操作（如插入一条数据），观察目标端是否实时同步。
    **预期结果**：目标端数据与源端保持一致，延迟极低。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查

**Q: KFS 配置 MySQL 源端时，`datasource-mysql-conf` 参数具体填什么？**
A: 该参数应填写 MySQL 数据库服务器上的 `my.conf`（或 `my.cnf`）文件的绝对路径。KFS 需要读取此文件以获取 MySQL 的连接信息和字符集配置。

**Q: 为什么配置中必须设置 `enable-heterogeneous-master=true`？**
A: 因为 MySQL 与 KFS 目标端（通常是 KingbaseES）可能存在字符集或编码差异。开启此参数后，KFS 会在解析 binlog 时进行必要的字符集转换，避免数据同步到目标端时出现乱码。

**Q: `replicator.extractor.dbms.serverId` 设置不当会有什么后果？**
A: 如果该 Server ID 与 MySQL 主库或其他已存在的 Slave 实例冲突，MySQL 主库可能会拒绝连接或产生日志解析错误，导致 KFS 无法读取 binlog，同步中断。

**Q: 如何只同步 MySQL 中的特定数据库或表？**
A: 使用 `property=replicator.filter.replicate.do` 参数。例如，设置为 `flysync.*` 表示同步 `flysync` 数据库下的所有表；若要同步特定表，可设置为 `flysync.table_a, flysync.table_b`。

**Q: 重启 KFS 服务后，如何确保从正确的 binlog 位置继续同步？**
A: 在启动命令中使用 `-from-event` 参数指定具体的 binlog 文件名和偏移量（position），例如：`fsrepctl -service mysql_master start -online -from-event mysql-bin.000001:154`。如果不指定，服务可能从最新位置开始，导致丢失中间数据。

### 5.2 运维最佳实践

💡 **建议定期监控同步延迟**：通过 `fsrepctl` 查看 `appliedLatency` 指标，确保同步链路健康。若延迟过高，需检查网络带宽或源端 MySQL 负载。

💡 **建议备份 binlog 位点信息**：在执行 `fsrepctl start -from-event` 时，记录当前的 binlog 文件名和 position。若同步中断，这些信息是快速恢复同步的关键依据。

💡 **建议进行小规模测试**：由于缺乏公开的完整 MySQL 版本兼容性矩阵，具体版本兼容性建议向厂商确认。在生产环境全量迁移前，建议在测试环境使用目标 MySQL 版本（如 8.0.26）进行小规模数据同步测试，验证稳定性和性能。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
