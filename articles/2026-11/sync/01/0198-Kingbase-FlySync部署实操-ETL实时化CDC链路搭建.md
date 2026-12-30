# Kingbase FlySync部署实操：ETL实时化CDC链路搭建

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7d77b412-41e5-43d4-90d0-2d84f1c50699.webp)

**操作目标**
本文旨在为 DBA 和运维工程师提供一份可落地的实操指南，指导用户完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的安装与配置，打通从传统关系型数据库到 KingbaseES 的实时数据同步链路。通过本指南，您将掌握如何规避国产化环境下的常见配置陷阱，快速验证链路状态，实现 ETL 任务从“T+1”批处理向“实时”增量同步的转型。

**适用环境**
- **源端/目标端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- **运行环境**：X86_64、飞腾、龙芯、鲲鹏、申威等 CPU 架构；CentOS、Redhat、Kylin、UOS 等操作系统。
- **核心组件**：管控平台、服务中心、比对服务、同步程序。

## 1. 操作目标与环境准备

### 1.1 实现 ETL 实时化的核心价值
传统 ETL 依赖定时任务，存在延迟高、数据孤岛等问题。KFS 基于物理日志解析技术，能够实现异构数据平台间任意方向的实时、增量数据同步。其核心价值在于**保证数据不丢失、状态可监控、流转数据量可统计**，特别适用于异地容灾、数据集中共享及双中心双活等场景。

### 1.2 环境兼容性检查
在部署前，请确认运行环境符合以下要求：
- **CPU 架构**：支持 X86_64、飞腾 (Phytium-FT1500A)、龙芯 (Loongson-3B系列)、鲲鹏 (920)、申威等。
- **操作系统**：支持 CentOS (6.X-8.X)、Redhat (6.X-9.X)、Kylin (4.0/6.0)、UOS (22)、AIX (7.X) 等。
- **数据库支持**：源端和目标端均可支持 Oracle、MySQL、SQL Server、KingbaseES 等多种异构数据源。

## 2. 安装部署

### 2.1 解压与目录规划
将安装包解压至目标服务器。KFS 的安装依赖 `$HOME` 下的配置文件，建议由专用运维用户执行操作。

### 2.2 组件安装与启动
KFS 安装包包含图形化安装程序及手动部署包（服务中心、管控平台、比对服务、同步程序）。标准部署链路如下：

1.  **编写配置文件**：在安装用户 `$HOME` 目录下创建 `flysync.ini`。
2.  **校验配置**：执行 `fspm validate` 命令校验 `flysync.ini` 语法。
    - **预期结果**：命令无报错输出，提示配置校验通过。
3.  **执行安装**：运行 `fspm install` 命令。
    - **预期结果**：安装程序自动更新 profile-script 并部署相关组件。
4.  **部署 License**：复制 `license.dat` 文件至安装目录 (`install-directory`)。
5.  **启动服务**：执行 `replicator start` 启动同步程序。

⚠️ **警告**：请勿臆造 `start.sh` 或 `<安装包解压目录>/tools` 等路径，所有配置均通过 `flysync.ini` 的 `[defaults]` 段管理，由 `fspm install` 自动处理环境变量。

### 2.3 关键组件验证
启动后，使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态。
- **预期结果**：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

## 3. 配置步骤

### 3.1 核心配置文件解析
`flysync.ini` 是 KFS 的核心配置，需包含 `[defaults]`、源端服务段（如 `[mysql_master]`）和目标端服务段（如 `[kes_slave]`）。

**关键配置项说明：**
- **RMI 端口**：默认 `11000`，用于服务间通信。
- **KUFL 端口**：默认 `3112`，用于物理日志解析。
- **同步范围**：通过 `property=replicator.filter.replicate.do` 指定。默认解析所有表 DML，可通过此参数过滤特定表。

### 3.2 高可用 (HA) 节点配置
若需部署 HA 集群，需在 `flysync.ini` 中配置 HA 集群参数，并在 HA 包 `conf` 目录下创建 `config.properties`。

**HA 配置硬约束：**
1.  **节点格式**：`IP:PORT::PRIORITY`。
2.  **节点数量**：HA 至少需 2 台物理机器 + 1 个虚拟节点（端口写 `-1`，如 `DB_HOST:-1::0`，仅参与仲裁）。
3.  **列表一致性**：`repl_ha_local_cluster_server_lists`（目标端）与 `repl_ha_master_cluster_server_lists`（源端）必须列出各自集群的全部成员，**不得混列**。
4.  **config.properties**：仅包含 `dataPath`、`groupId`、`nodeId`、`nodeLists` 四个键。

**示例配置片段：**
```ini
[defaults]
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

⚠️ **注意**：示例中的 `8081` 仅为 HA 通信端口示例，非全局默认值。管控平台默认端口为 `8089`，服务中心为 `8090`，比对服务为 `8091`。

### 3.3 恢复参数配置
KFS 支持断点续传，默认恢复参数如下（可根据业务容忍度调整）：
- `repl_auto_recovery_max_attempts=30`（示例值，默认30）
- `repl_auto_recovery_delay_interval=60s`（示例值，默认60s）
- `repl_auto_recovery_reset_interval=300s`

## 4. 验证测试

### 4.1 服务健康状态检查
执行 `fsrepctl services` 确认所有同步服务状态为 `ONLINE`。
- **预期结果**：输出中包含 `state: ONLINE`。

### 4.2 同步链路连通性测试
使用 `fsrepctl wait -state ONLINE -limit <秒>` 命令等待服务完全就绪。
- **预期结果**：命令在指定时间内返回成功，无超时错误。

### 4.3 数据一致性验证
在源端插入测试数据，观察目标端是否实时出现。同时检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。
- **预期结果**：目标端数据与源端一致，日志中无 `ERROR` 级别报错，`appliedLastSeqno` 持续增长。

## 5. 常见问题

### Q: KFS 支持哪些源端和目标端数据库？是否支持 Oracle 到 KingbaseES 的异构同步？
A: 是的。KFS 支持丰富的异构数据源，源端和目标端均可支持 Oracle (10g-19c), MySQL (5.5-8.0), MariaDB, SQL Server (2008-2022), KingbaseES (V7-V9R1) 等。特别适用于 Oracle 到 KingbaseES 的实时迁移场景。

### Q: 部署 KFS 时，默认的 RMI 端口和 KUFL 端口是多少？如果冲突怎么办？
A: KFS 实例的 RMI 端口默认为 `11000`，KUFL 端口默认为 `3112`。HA 示例中出现的 `8081` 为特定配置端口，非全局默认。管控平台、服务中心、比对服务默认端口分别为 `8089`、`8090`、`8091`。若端口冲突，需在 `flysync.ini` 中修改为可用端口，并确保防火墙放行。

### Q: KFS 的安装包包含哪些组件？我需要全部安装吗？
A: 安装包包含图形化安装程序及手动部署包。手动部署包涵盖：服务中心、管控平台、比对服务、同步程序。生产环境建议至少部署管控平台和同步程序。具体部署哪些组件取决于您是采用集中管控模式还是轻量级点对点同步。

### Q: 如何配置只同步特定的表，而不是所有表？
A: 通过修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数指定同步范围。默认情况下，KFS 解析所有表对象的 DML 语句。配置该参数可精确指定表名或使用通配符进行过滤。

### Q: KFS 是否支持断点续传？如果同步中断，数据会丢失吗？
A: 支持。KFS 采用物理日志解析技术，具备断点续传能力。同步中断后，恢复时会自动从断点继续同步，保证数据不丢失。运维人员可通过管控平台监控流转数据量，及时发现异常。

## 6. 最佳实践

💡 **建议**：在生产环境中，务必使用 `fsrepctl wait` 命令确保服务完全就绪后再进行业务验证，避免因服务启动时序问题导致的同步延迟或状态误判。同时，定期检查 `failure_record_file.log`，确保同步链路无静默失败。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
