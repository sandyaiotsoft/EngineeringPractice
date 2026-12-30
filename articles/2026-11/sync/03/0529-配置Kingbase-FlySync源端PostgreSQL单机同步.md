# 配置Kingbase FlySync源端PostgreSQL单机同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a1649461-b9e7-4e60-898a-8eafb515f83a.webp)

本文旨在指导运维工程师在 **电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）** 环境中，完成基于 **PostgreSQL 单机版** 作为源端的数据同步配置。通过本文，您将掌握 KFS 识别并连接 PostgreSQL 源端的关键参数设置、同步范围过滤配置以及链路验证方法。

**适用环境**：
- 源端：PostgreSQL 单机数据库。
- 同步软件：电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）。
- 目标端：多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等）。

## 环境准备与前置检查

在开始配置之前，请确保满足以下基础条件，这是保障同步链路稳定的前提。

1.  **网络连通性检查**
    KFS 服务器必须能够访问 PostgreSQL 数据库的监听端口。请确认防火墙已开放 PostgreSQL 服务端口，以及 KFS 实例所需的内部通信端口。

2.  **端口规划**
    根据 KFS 标准配置，源端服务涉及以下默认端口，请确保这些端口未被占用且网络策略允许通信：
    - **RMI 端口**：默认 `11000`（用于服务间通信）。
    - **KUFL 端口**：默认 `3112`（用于捕获日志流）。
    - **PostgreSQL 端口**：默认 `5432`（若使用非默认端口，需在配置中指定）。

3.  **权限准备**
    在 PostgreSQL 端创建专用的同步用户。该用户需要具备连接数据库的权限以及读取 WAL（Write-Ahead Logging）日志的权限。

## 安装部署与初始化

KFS 的部署遵循标准链路。请按照以下步骤完成源端服务的初始化。

### 步骤 1：解压与基础配置
将 KFS 安装包解压至指定目录。在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。

**预期结果**：配置文件 `flysync.ini` 存在于 `$HOME` 目录下。

### 步骤 2：执行校验
运行 `fspm validate` 命令校验配置文件的语法正确性。

```bash
# 执行整行校验，不带其他参数
fspm validate
```

**预期结果**：命令执行成功，无报错信息输出。

### 步骤 3：安装服务
执行安装命令，将配置写入系统。

```bash
fspm install
```

**预期结果**：服务安装完成，相关配置文件已生成至安装目录。

### 步骤 4：启动服务
复制 License 文件至安装目录后，启动源端服务。

```bash
# 假设安装目录为 /opt/kfs/install
cp license.dat /opt/kfs/install/
replicator start
```

**预期结果**：源端服务启动成功。

### 步骤 5：验证服务状态
使用 `fsrepctl` 工具检查服务状态，确保其处于在线状态。

```bash
fsrepctl services
```

**预期结果**：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 配置源端连接参数

在 `flysync.ini` 文件中，针对 PostgreSQL 源端进行详细配置。源端在 KFS 中的角色必须定义为 `master`。

### 步骤 1：配置基础连接信息
在 `[pg_source]` 或对应的源端服务段中，配置以下关键参数。请根据实际环境替换 `<占位符>` 中的内容。

```ini
[pg_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=5432
replication-user=sync_user
replication-password=<您的数据库密码>
datasource-type=postgresql
```

**关键参数说明**：
- `role=master`：指定该节点为源端主服务。
- `replication-host`：PostgreSQL 数据库的 IP 地址。
- `replication-port`：PostgreSQL 数据库的端口号。
- `replication-user` / `replication-password`：用于连接数据库的专用同步账号及密码。

⚠️ **警告**：生产环境中，密码严禁明文硬编码。建议通过 KFS 提供的加密配置机制或环境变量管理敏感信息。

### 步骤 2：配置同步范围
KFS 默认会解析所有表对象的 DML 语句。若需指定同步范围，使用 `property` 参数进行过滤。

```ini
# 默认解析所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

# 示例：若需指定特定表
# property=replicator.filter.replicate.do=public.user_table
```

**预期结果**：配置生效后，KFS 将仅同步符合过滤规则的表对象。

## 验证与测试配置

配置完成后，需通过以下步骤验证源端链路是否打通及同步能力是否正常。

### 验证 1：检查服务监听端口
确认 KFS 源端服务是否正在监听配置的 RMI 和 KUFL 端口。

```bash
netstat -tlnp | grep -E '11000|3112'
```

**预期结果**：输出中应包含 `11000` 和 `3112` 端口的监听状态。

### 验证 2：测试链路连通性
在 KFS 管理界面或使用命令行工具测试与 PostgreSQL 的连接。

**预期结果**：测试成功，能够获取到 PostgreSQL 的元数据信息（如数据库列表、表结构等）。

### 验证 3：CDC 捕获能力验证
在 PostgreSQL 源端执行简单的 DML 操作，观察 KFS 日志。

```sql
-- 在 PostgreSQL 中执行
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test');
```

**预期结果**：
1. 查看 KFS 源端日志文件 `fsrepsvc.log` 或 `replicator-user.log`。
2. 应看到捕获到对应的日志流或事务记录。
3. 在目标端数据库中，应能查询到同步过来的数据。

## 常见问题 (FAQ)

### Q：KFS 源端配置中，`role` 参数应该填什么值？
A：应填写 `master`，表示该节点作为源端主服务角色。

### Q：如果 PostgreSQL 不在默认端口 5432，如何配置？
A：在配置文件中修改 `replication-port` 参数为实际的 PG 端口号。

### Q：默认情况下 KFS 会同步 PostgreSQL 的所有表吗？
A：是的，默认解析所有表对象的 DML 语句。如需过滤，需配置 `replicator.filter.replicate.do`。

### Q：KFS 源端服务占用了哪些默认端口？
A：RMI 端口默认为 `11000`，KUFL 端口默认为 `3112`。

### Q：配置源端连接信息时，需要配置 JDBC 驱动吗？
A：根据现有配置规范，KFS 通过 `replication-host/port/user/password` 直接连接，未提及需手动配置 JDBC 驱动参数，具体驱动集成方式请参考官方安装部署指南。

## 最佳实践

💡 **建议**：遵循 **最小权限原则**。为 KFS 创建专用的 replication 用户，仅授予必要的连接权限和 WAL 读取权限，避免使用超级用户账号，以降低安全风险。

💡 **建议**：实施 **网络隔离**。KFS 的管理端口（RMI 11000、KUFL 3112）建议仅在运维网段开放，禁止对公网暴露，防止未授权访问。

💡 **建议**：建立 **日志监控机制**。定期轮转 KFS 日志文件（`fsrepsvc.log`、`failure_record_file.log`），并监控 `replicator-user.log` 中的同步线程状态，及时发现同步延迟或中断问题。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
