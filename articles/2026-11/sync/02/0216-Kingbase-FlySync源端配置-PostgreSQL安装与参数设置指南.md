# Kingbase FlySync源端配置：PostgreSQL安装与参数设置指南

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份从数据库底层参数调整到KFS软件配置、再到链路验证的完整操作指南。通过本指南，您可以快速完成PostgreSQL作为源端（Source）的单机配置，确保KFS能够稳定捕获源端数据变更。

## 1. 操作目标

### 1.1 本文目标
本文的核心目标是帮助您在PostgreSQL环境中成功部署KFS源端服务。配置过程分为两个核心部分：一是调整PostgreSQL数据库内部的日志与复制参数，以满足KFS捕获数据变更（CDC）的技术要求；二是配置KFS软件端的 `flysync.ini` 文件，建立KFS与PostgreSQL之间的连接通道。

### 1.2 适用环境
- **源端数据库**：PostgreSQL（单机模式）。
- **同步软件**：电科金仓异构数据同步软件Kingbase FlySync（简称KFS）。
- **目标端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- **适用角色**：负责数据集成、实时同步链路搭建的DBA及运维工程师。

## 2. 环境准备

### 2.1 系统要求
确保运行KFS的安装主机满足以下基本条件：
- **操作系统**：Linux（如CentOS 7/8, Ubuntu 18.04/20.04等主流发行版）。
- **用户权限**：需具备 `root` 或具有 `sudo` 权限的管理员账户，用于解压安装包及修改系统配置。
- **网络连通性**：安装KFS的主机需能通过网络访问PostgreSQL数据库实例（默认端口通常为5432，具体以实际配置为准），且KFS各组件间端口（如RMI端口、KUFL端口）互通。

### 2.2 前置检查清单（PostgreSQL 源端特有）
在开始安装KFS之前，请确认PostgreSQL源端已满足以下基础条件：
- **数据库版本**：建议使用PostgreSQL 9.4及以上版本，以确保对逻辑解码或流复制的良好支持。
- **用户权限**：创建一个专用的同步用户（如 `sync_user`），该用户需具备 `REPLICATION` 权限，以便KFS能够读取WAL日志或执行逻辑解码。
- **磁盘空间**：确保KFS安装目录及日志目录有足够的磁盘空间，建议预留至少10GB以上空间用于日志滚动及临时文件。

## 3. 安装部署

### 3.1 KFS 软件安装
KFS的安装采用命令行解压与配置脚本结合的方式。请按照以下步骤操作：

1. **解压安装包**
   将KFS安装包上传至目标服务器，并解压到指定目录。
   ```bash
   tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
   ```

2. **编写基础配置文件**
   在安装用户（如 `kfsadmin`）的 `$HOME` 目录下创建 `flysync.ini` 文件。这是KFS的核心配置文件，用于定义安装路径、端口及源端连接信息。
   ```ini
   [defaults]
   user=kfsadmin
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   ```

3. **执行安装命令**
   进入KFS解压后的根目录，执行 `fspm install` 命令。该命令会自动读取 `flysync.ini` 并初始化运行环境。
   ```bash
   cd /opt/kfs
   ./fspm install
   ```

4. **复制License文件**
   将购买的 `license.dat` 文件复制到KFS的安装目录下，确保软件授权生效。
   ```bash
   cp /path/to/license.dat /opt/kfs/install/
   ```

5. **启动源端服务**
   使用 `replicator start` 命令启动KFS源端服务。
   ```bash
   ./fspm start
   ```

### 3.2 预期结果与验证
- **预期结果**：服务启动后，KFS进程应在后台正常运行，无报错退出。
- **验证方法**：
  执行以下命令查看服务状态，若显示 `state: ONLINE`，则表明KFS源端服务已成功启动。
  ```bash
  ./fsrepctl services
  ```
  或者针对特定服务查看状态：
  ```bash
  ./fsrepctl -service replicator status
  ```

## 4. 配置步骤

### 4.1 PostgreSQL 数据库参数调整（框架与检查点）
KFS需要借助PostgreSQL的底层特性来捕获数据变更。由于不同版本的PostgreSQL参数细节存在差异，**请务必参考您所使用的PostgreSQL版本官方文档**，重点检查以下参数是否已正确配置：

1. **开启日志解析支持**
   确保 `kingbase.conf` 中的 `wal_level` 设置为 `logical` 或 `replica`。这是KFS进行逻辑解码或流复制的前提。
   ```ini
   # 示例配置，请以官方文档为准
   wal_level = logical
   ```

2. **配置复制用户与槽位**
   确保 `max_wal_senders` 和 `max_replication_slots` 的值大于0，以允许KFS建立复制连接。
   ```ini
   max_wal_senders = 10
   max_replication_slots = 10
   ```

3. **配置 sys_hba.conf 认证**
   在 `sys_hba.conf` 中允许KFS所在IP通过 `replication` 或 `md5/scram-sha-256` 方式连接数据库。
   ```text
   # 示例：允许特定IP使用同步用户连接
   host    replication    sync_user    <KFS_IP>/32    scram-sha-256
   ```

### 4.2 KFS 源端 `flysync.ini` 配置
在 `flysync.ini` 中，您需要定义源端服务的角色、连接信息以及同步范围。以下是针对PostgreSQL源端的关键配置模板：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的数据库密码>
datasource-type=PostgreSQL
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**关键参数说明：**
- **`role=master`**：标识该节点为源端（Master）。
- **`datasource-type=PostgreSQL`**：指定源端数据库类型。**注意：具体取值（如 `PostgreSQL` 或 `PG`）请以您手中KFS软件版本的官方配置示例为准，不同版本可能略有差异。**
- **`replication-host/port/user/password`**：填写PostgreSQL数据库的实际连接信息。
- **`property=replicator.filter.replicate.do`**：用于指定同步范围。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。如需同步特定表，可修改为 `public.table1,public.table2`。
- **恢复参数**：`repl_auto_recovery_max_attempts` 默认为30，`repl_auto_recovery_delay_interval` 默认为60s，`repl_auto_recovery_reset_interval` 默认为300s。这些是官方推荐的默认值，可根据现场网络状况微调。

### 4.3 配置验证
修改 `flysync.ini` 后，需重新加载配置并验证。

1. **重新加载配置**
   ```bash
   ./fspm reload
   ```

2. **检查配置文件语法**
   使用 `fspm validate` 命令检查配置文件是否有语法错误。
   ```bash
   ./fspm validate
   ```
   **注意**：该命令仅校验 `flysync.ini` 的语法，不带任何参数。

## 5. 验证测试

### 5.1 链路连通性验证
配置完成后，首先验证KFS是否能成功连接PostgreSQL并获取状态。

1. **查看服务状态**
   执行命令查看源端服务状态，应显示为 `ONLINE`。
   ```bash
   ./fsrepctl services
   ```
   输出示例：
   ```text
   Name: replicator
   State: ONLINE
   ...
   ```

2. **检查日志文件**
   查看KFS安装目录下的日志文件（如 `fsrepsvc.log` 或 `replicator-user.log`），确认是否有连接成功或错误信息。
   ```bash
   tail -f /opt/kfs/install/logs/fsrepsvc.log
   ```

### 5.2 数据同步功能验证
链路连通后，进行实际的数据同步测试。

1. **源端插入测试数据**
   在PostgreSQL源端数据库中，向指定同步表插入一条测试记录。
   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_kfs');
   ```

2. **目标端检查数据**
   登录目标端数据库，检查数据是否已同步到达。
   ```sql
   SELECT * FROM test_table WHERE id = 1;
   ```
   若目标端能查到该记录，则说明KFS源端配置成功，CDC链路工作正常。

## 6. 常见问题

### Q: PostgreSQL 源端需要修改哪些具体的数据库参数才能支持 KFS？
A: KFS需要读取数据库的变更日志。请确保PostgreSQL已开启 `wal_level` 为 `logical` 或 `replica`（视KFS版本对物理/逻辑复制的支持而定），并配置好 `max_wal_senders` 和 `max_replication_slots`。**注：具体参数名称和值请严格参照您使用的PostgreSQL版本官方文档中关于流复制或逻辑解码的部分。**

### Q: 在 `flysync.ini` 中，`datasource-type` 应该填什么？
A: 该参数用于标识源端数据库类型。根据KFS官方配置规范，针对PostgreSQL源端，该值通常设置为 `PostgreSQL` 或 `PG`。**请务必核对您手中KFS软件版本的官方配置示例，以确保取值准确。**

### Q: 配置完 `flysync.ini` 后，如何验证KFS是否成功连接PostgreSQL？
A: 1. 启动KFS源端服务；2. 检查KFS安装目录下的日志文件（如 `fsrepsvc.log`），确认是否有报错或连接成功信息；3. 使用KFS管理工具或命令检查源端状态是否为 `ONLINE`。

### Q: KFS同步PostgreSQL数据时，是否需要开启CDC脚本？
A: KFS内置了针对不同数据源的提取器。对于PostgreSQL，通常基于WAL日志解析。与SQL Server不同，PostgreSQL可能不需要手动执行类似 `setupCDC.sh` 的脚本，而是通过 `flysync.ini` 中的连接信息和数据库参数自动捕获。**具体机制请参考对应版本的部署文档。**

### Q: 如何限制KFS只同步特定的表？
A: 可以在 `flysync.ini` 中使用 `property` 参数进行过滤。例如：`property=replicator.filter.replicate.do=public.table1,public.table2`。这将使KFS仅解析并同步指定表的DML操作。

## 7. 最佳实践

### 7.1 安全与权限建议
- **最小权限原则**：为KFS创建的数据库用户（如 `sync_user`）仅授予 `REPLICATION` 权限和需要同步表的 `SELECT` 权限，避免授予 `SUPERUSER` 或 `DROP` 等高危权限。
- **密码管理**：`flysync.ini` 中的 `replication-password` 为明文存储，建议将配置文件权限设置为 `600`，仅允许安装用户访问。

### 7.2 性能优化建议
- **分步配置**：建议先配置少量测试表，验证无误后再全量配置。这可以避免大规模配置错误导致资源浪费或同步风暴。
- **监控延迟**：在同步过程中，关注 `appliedLatency` 指标。若延迟持续升高，需检查源端数据库负载及网络带宽，必要时调整KFS的并行抽取线程数。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
