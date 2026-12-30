# 电科金仓异构数据同步软件Kingbase FlySync配置Oracle RAC源端实操指南｜1. 操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/266b45bc-60bd-4f92-8c42-435d8669a881.webp)

本文档旨在指导运维工程师在已采购 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 的环境中，完成基于 **Oracle RAC** 架构作为源端的数据同步配置。KFS 支持基于 Oracle RAC 和 RAC OneNode 作为源端，提供 **Redo** 和 **Logminer** 两种解析方式。本指南重点阐述连接 RAC 的关键网络配置（SCAN IP）、前置检查项及标准部署流程。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将 **Oracle RAC**、**Oracle RAC OneNode** 或 **Oracle DataGuard** 环境中的数据实时同步至目标端（如 KingbaseES 或其他支持的关系型数据库）的场景。KFS 作为数据同步工具，独立于数据库运行，不承载业务数据存储。

### 1.2 预期成果
完成配置后，KFS 的 Extract 进程将成功连接 Oracle RAC 集群，**必须使用 SCAN IP** 进行连接，并正确识别集群节点。通过验证，Extract 进程状态应显示为 `ONLINE`，并能持续捕获源端日志变更。

## 2. 环境准备与前置检查

在部署 KFS 之前，必须确保 Oracle 源端满足特定的网络与参数要求，否则 KFS 将无法发现所有 RAC 节点。

### 2.1 系统与环境要求
- 确保安装 KFS 的服务器与 Oracle 源端网络互通。
- 确保 Oracle 数据库处于 **归档模式（Archive Log Mode）**，这是日志解析的基础。

### 2.2 Oracle RAC 源端关键配置检查

#### 2.2.1 SCAN IP 与 remote_listener 配置
**这是配置成功的关键约束。** 根据产品能力基线，连接 Oracle RAC 源端时，**必须使用 Oracle 的 SCAN IP**，且 Oracle 数据库需配置 `remote_listener` 参数。

1. 确认 Oracle RAC 的 SCAN IP 地址。
2. 在 Oracle 数据库侧执行以下命令，将 `remote_listener` 设置为 SCAN IP（含端口，通常为 1521）：
   ```sql
   ALTER SYSTEM SET remote_listener='scan_ip_address:1521' SCOPE=BOTH;
   ```
   **预期结果**：执行后，KFS 能够通过 SCAN IP 发现 RAC 集群中的所有节点。若未配置此项，KFS 可能只能连接到单个节点或无法识别集群拓扑。

#### 2.2.2 数据库模式与归档检查
- 检查数据库是否开启归档：`ARCHIVE LOG LIST;`
- 若使用 Logminer 解析方式，需确保开启了补充日志（Supplemental Logging）：
   ```sql
   ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
   ```

### 2.3 网络连通性验证
使用 `tnsping` 或 `sqlplus` 通过 SCAN IP 连接数据库，确保网络延迟在可接受范围内，且无防火墙拦截。

## 3. 安装部署 KFS Extract 进程

KFS 的 Extract 进程（Agent）需部署在靠近 Oracle 源端的服务器上，以便低延迟读取日志。

### 3.1 安装 KFS Agent/Extract
1. 将 KFS 安装包解压至目标服务器。
2. 创建 KFS 安装目录，例如 `/opt/kfs/install`。
3. 在安装用户 $HOME 下创建配置文件 `flysync.ini`。

⚠️ **警告**：请勿使用 root 用户直接运行同步进程，建议使用专用运维账户。

### 3.2 创建 Extract 进程目录
在 KFS 安装目录下，为 Extract 进程创建专用的工作目录，用于存放日志和临时文件。

## 4. 配置步骤：源端参数设置

### 4.1 解析方式选择：Redo vs Logminer
KFS 支持两种解析方式，需根据业务场景选择：
- **Redo 解析**：直接读取 Redo 日志，**性能更高，对源库影响更小**，适合高性能、低延迟要求的场景。
- **Logminer 解析**：通过 SQL 接口查询日志，配置相对简单，但需开启补充日志，对源库有一定性能开销。

### 4.2 连接配置示例（基于 SCAN IP）
在 `flysync.ini` 或相应的 Extract 配置文件中，数据源连接信息必须包含 SCAN IP。

```ini
[extract_oracle_rac]
role=master
# 必须使用 SCAN IP，而非单个节点 VIP 或 Public IP
replication-host=scan_ip_address
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 指定解析方式，例如 redo 或 logminer
parsing-mode=redo
```

### 4.3 关键参数说明
- **replication-host**：填写 SCAN IP。
- **parsing-mode**：根据第 4.1 节选择的解析方式填写。
- **datasource-type**：固定为 `oracle`。

## 5. 验证测试

### 5.1 Extract 进程状态验证
启动 Extract 进程后，使用 KFS 提供的状态检查命令验证进程状态。

```bash
# 查看服务状态
fsrepctl services
```
**预期结果**：
- Extract 进程状态应显示为 `state: ONLINE`。
- 日志中应出现成功连接数据库及捕获 SCN 的记录。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 5.2 数据同步链路验证
1. 在 Oracle 源端执行少量 DML 操作（如 `INSERT`）。
2. 观察目标端数据库，确认数据是否同步到达。
3. 检查 KFS 监控界面或命令行，确认 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

## 6. 常见问题与解决

### Q：KFS 支持哪些 Oracle 版本的 RAC 作为源端？
A：KFS 支持主流 Oracle 版本（如 11g, 12c, 19c）作为源端。具体兼容性建议向厂商确认，因不同版本可能存在细微差异。

### Q：连接 Oracle RAC 源端时，为什么必须使用 SCAN IP？
A：KFS 需要通过 SCAN IP 连接以发现 RAC 集群中的所有节点。同时，Oracle 数据库必须配置 `remote_listener` 参数值为 SCAN IP，否则 KFS 无法正确获取所有节点的 Redo 日志信息，导致同步中断或数据不一致。

### Q：Redo 解析和 Logminer 解析有什么区别？我该如何选择？
A：Redo 解析直接读取 Redo 日志，**性能更高，对源库影响更小**，但配置相对复杂；Logminer 解析通过 SQL 接口查询日志，配置简单，但需要开启补充日志，对源库有一定性能开销。建议高性能场景选 Redo，简单迁移选 Logminer。

### Q：配置 KFS 源端时，`remote_listener` 参数怎么配？
A：在 Oracle 数据库侧，需执行 SQL 命令将 `remote_listener` 参数设置为 RAC 的 SCAN IP 地址。例如：`ALTER SYSTEM SET remote_listener='scan_ip:1521' SCOPE=BOTH;`。

### Q：如果 Extract 进程启动失败，常见原因有哪些？
A：常见原因包括：1. 未配置正确的 SCAN IP 连接；2. Oracle 的 `remote_listener` 参数未指向 SCAN IP；3. 源库未开启归档模式或补充日志（针对 Logminer）；4. 网络不通或防火墙拦截。

## 7. 最佳实践

### 7.1 解析方式选型建议
- **高性能场景**：优先选择 **Redo** 解析方式，以最小化对源库的性能影响。
- **简单迁移场景**：若对源库性能影响不敏感，且希望快速部署，可选择 **Logminer** 解析方式。

### 7.2 性能优化注意事项
- 确保 KFS 服务器与 Oracle 源端之间的网络带宽充足，避免成为同步瓶颈。
- 定期监控 Extract 进程的延迟（Latency），若延迟过高，需检查源库负载及网络状况。
- 对于大规模数据同步，建议分批次进行，避免一次性全量同步对源库造成过大压力。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
