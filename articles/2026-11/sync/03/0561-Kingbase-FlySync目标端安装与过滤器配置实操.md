# Kingbase FlySync目标端安装与过滤器配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)目标端的安装部署与基础配置。适用场景包括异构数据源的实时同步（CDC）及数据迁移任务。目标端环境需为Linux或Unix操作系统，且已部署支持的目标端数据库，如PostgreSQL、KingbaseES、Oracle、MariaDB或MySQL等主流关系型数据库。

**操作核心目标**是确保KFS服务在目标端稳定运行，并通过配置过滤器精确控制数据同步范围，特别是处理异构环境下的DDL同步限制及对象级过滤需求。

## 1. 环境准备

在开始安装前，必须确认目标端数据库环境符合KFS的兼容性要求。KFS支持多种异构数据库作为目标端，包括PostgreSQL（单机）、KingbaseES（单机）、Oracle（单机/DG/RAC）、MariaDB（单机）以及MySQL（单机）。

**关键前提**：确保目标端数据库服务正常运行，且网络连通性良好。源端到目标端的同步端口（如KUFL端口、数据库业务端口）必须在防火墙中开放。同时，需具备目标端数据库的管理员权限，以便创建专用的同步用户并授予必要的连接及对象操作权限。

## 2. 安装部署

KFS目标端的安装遵循标准命令行形态。请在安装用户的主目录（$HOME）下解压安装包，并编写基础配置文件 `flysync.ini`。

### 2.1 安装流程

1.  **校验配置**：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
2.  **执行安装**：执行 `fspm install` 完成服务安装。
3.  **授权许可**：将 `license.dat` 复制到安装目录（`install-directory`）。
4.  **启动服务**：执行 `replicator start` 启动同步服务。
5.  **状态检查**：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 确认服务状态。

**预期结果**：服务启动后，状态应显示为 `state: ONLINE`。

**验证方法**：执行 `fsrepctl wait -state ONLINE -limit 60`，若命令返回成功，说明服务已就绪。

### 2.2 数据库初始化

在目标端数据库中创建专用的同步用户（如 `sync_user`）。该用户需具备连接数据库及创建/修改同步相关对象的权限。具体SQL语句需根据目标端数据库类型（如MySQL、KingbaseES等）调整语法。

## 3. 配置步骤

KFS的目标端配置核心在于 `flysync.ini` 文件。该文件定义了数据源类型、连接信息及同步过滤器。

### 3.1 关键配置文件：flysync.ini

配置文件通常位于安装目录或 `/etc/flysync/` 下。以下是目标端（Slave）配置的关键片段示例：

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

**版本适配性**：配置语法在不同版本间可能微调，请核对当前版本文档。`datasource-type` 需根据实际目标端数据库类型填写（如 `mysql`, `kingbase`, `oracle` 等）。

### 3.2 配置对象级过滤

KFS支持基于对象名称的过滤配置，用于精确控制同步范围。在 `flysync.ini` 的目标端服务段中，需启用 `replicate` 过滤器，并配置忽略规则。

```ini
# 启用过滤器
svc-remote-filters=replicate

# 配置忽略规则：忽略 test1 库下的 table2 表，以及 test2 库下的所有表
property=replicator.filter.replicate.ignore=test1.table2,test2.*
```

**预期结果**：配置生效后，源端对 `test1.table2` 或 `test2.*` 的变更将不会同步到目标端。

**验证方法**：在源端执行针对被忽略对象的DML操作，观察目标端对应表数据是否未发生变化。

### 3.3 配置DDL同步过滤器

**关键限制**：KFS暂不支持异构数据库间的自动DDL同步。若源端执行了目标端不兼容的DDL语句，可能导致同步中断或目标端异常。

为解决此问题，需配置 `ddlSupport` 过滤器。若因DDL语法兼容问题导致目标端异常，需手动在目标端执行转换后的语法，并通过命令跳过出错的序列号。

## 4. 验证测试

配置完成后，需进行全面的验证测试，确保同步链路畅通且过滤器生效。

### 4.1 基础连通性验证

使用 `fsrepctl` 工具检查与目标端数据库的连接状态。

**预期结果**：显示连接成功，无认证错误或网络超时。

### 4.2 数据同步验证

在源端插入测试数据，检查目标端对应表是否实时出现数据。

**验证方法**：对比源端和目标端的数据一致性，确认 `appliedLastSeqno` 持续增长，且 `appliedLatency` 在正常范围内。

### 4.3 过滤器验证

触发配置中忽略的表或模式的DDL/DML操作。

**预期结果**：目标端未发生相应变化，且同步进程日志中无报错退出，状态保持 `ONLINE`。

## 5. 常见问题

### Q：KFS目标端支持哪些数据库类型？
A：KFS支持多种异构数据库作为目标端，包括PostgreSQL、KingbaseES、Oracle（单机/DG/RAC）、MariaDB、MySQL等多种主流关系型数据库及云数据库。

### Q：如何在KFS中配置忽略特定表或模式的数据同步？
A：在目标端 `flysync.ini` 文件中，通过 `svc-remote-filters=replicate` 启用过滤器，并使用 `property=replicator.filter.replicate.ignore` 指定忽略的模式和表名（如 `test1.table2,test2.*`）。

### Q：异构数据库间DDL同步失败如何恢复？
A：首先检查并配置 `ddlSupport` 过滤器。若已发生异常，需手动在目标端执行转换后的DDL语句，然后使用命令 `fsrepctl online -skip-seqno=<错误的seqno号>` 跳过出错序列号，恢复同步。

### Q：配置 ddlSupport 过滤器的作用是什么？
A：由于KFS暂不支持异构数据库间的自动DDL同步，配置 `ddlSupport` 旨在处理DDL语法兼容性问题，防止因DDL操作导致同步链路中断或目标端异常。

### Q：如何验证过滤器配置是否生效？
A：通过创建测试数据并观察目标端反应来验证。若配置了忽略规则，目标端应无变化；若未配置，应有变化。同时检查同步日志，确认无因过滤规则冲突导致的错误。

## 6. 最佳实践

💡 **建议**：在生产环境中，先通过日志模式或低流量时段测试过滤器配置，避免误过滤关键业务数据。

💡 **建议**：鉴于异构DDL支持的局限性，建议在跨异构库同步前，预先评估DDL变更的影响，必要时采用手动迁移或特定工具转换方案，而非依赖自动同步。

💡 **建议**：建立对同步延迟、错误日志的监控，特别是针对 `skip-seqno` 操作，应记录人工干预日志，以便审计。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
