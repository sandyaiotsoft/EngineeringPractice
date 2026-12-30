# Kingbase FlySync 高级参数配置与同步范围优化指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师在已部署基础环境的 Kingbase FlySync（简称 KFS）中，进行精细化的高级参数配置。通过配置同步范围过滤、HA 高可用恢复策略及企业版高级参数，您可以精准控制数据同步对象，优化同步性能与稳定性。

**适用环境**：已安装 KFS 基础组件的生产或测试环境，源端与目标端数据库连接正常。

## 1. 环境准备与前置检查

在修改高级参数前，必须确保基础环境稳定。

1.  **权限确认**：确保操作账号具备 KFS 管理权限，以及源/目标数据库的 DDL/DML 权限。
2.  **服务状态检查**：确认 KFS 基础服务进程正常运行。
3.  **数据备份建议**：修改同步范围或 HA 参数可能影响正在运行的同步任务。建议在低峰期操作，并提前备份 `flysync.ini` 及 `config.properties` 配置文件。

**验证方法**：执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。

## 2. 端口默认值确认与网络连通性

KFS 各组件依赖特定端口进行通信。明确默认端口是排查网络故障的第一步。

*   **HA 节点通信端口**：在 KFS-HA 配置示例中，节点地址格式为 `IP:8081::优先级`。**8081** 是 HA 节点间通信的默认示例端口。
*   **其他核心服务端口**：管控平台、服务中心、比对服务等核心服务的默认端口需查阅对应版本的《安装部署手册》或联系厂商确认实际部署中的端口配置。

**操作建议**：
请务必查阅对应版本的《安装部署手册》或联系厂商确认实际部署中的端口配置，避免端口冲突。

**验证方法**：
使用 `netstat -anp | grep 8081` 或 `telnet <HA节点IP> 8081` 验证 HA 端口连通性。若连接被拒，请检查防火墙策略是否放行了 HA 节点间通信端口。

## 3. 配置步骤：关键高级参数实操

### 3.1 同步范围过滤配置

KFS 解析 DML 时，默认解析所有表对象。若未指定同步范围，可能导致性能损耗或敏感数据泄露。

**操作步骤**：
1.  编辑 `flysync.ini` 配置文件。
2.  在对应服务段（如 `[mysql_master]`）添加或修改参数 `property=replicator.filter.replicate.do`。
3.  指定需要同步的库和表模式，例如 `flysync.*` 表示仅同步 `flysync` 库下的所有表。

```ini
[mysql_master]
# ... 其他配置
# 仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：KFS 仅捕获并同步指定库下的 DML 操作，其他库的数据变更将被忽略。

**验证方法**：
在源端非 `flysync` 库执行 INSERT/UPDATE/DELETE 操作，观察目标端无数据变化；在 `flysync` 库执行操作，观察目标端数据实时同步。

### 3.2 HA 自动恢复策略配置

当同步链路中断时，KFS 支持配置自动恢复策略，以最小化人工干预。

**操作步骤**：
1.  在 `flysync.ini` 的对应服务段配置以下三个参数：
    *   `repl_auto_recovery_max_attempts`：最大尝试次数（默认 100）。
    *   `repl_auto_recovery_delay_interval`：重试间隔（默认 10s）。
    *   `repl_auto_recovery_reset_interval`：重置间隔（默认 300s）。

```ini
[kes_slave]
# ... 其他配置
# 自动恢复最大尝试次数（示例值，默认100）
repl_auto_recovery_max_attempts=100
# 重试间隔（示例值，默认10s）
repl_auto_recovery_delay_interval=10s
# 重置间隔（示例值，默认300s）
repl_auto_recovery_reset_interval=300s
```

**注意**：上述值为示例值，实际生产中应根据网络稳定性调整。若网络抖动频繁，可适当增加重试间隔以避免日志爆炸。

**预期结果**：链路中断后，KFS 将自动尝试重连，直至达到最大尝试次数或链路恢复。

**验证方法**：
模拟 HA 节点断网或进程重启，观察 `fsrepsvc.log` 日志，确认是否触发自动恢复逻辑，且恢复次数符合配置。

### 3.3 企业版高级参数配置

KFS 企业版支持配置源端和目标端的高级参数，以实现更精细化的控制。

**操作步骤**：
1.  参考官方最新文档获取具体的参数列表及默认值。
2.  在 `flysync.ini` 的 `[mysql_master]`（源端）和 `[kes_slave]`（目标端）段中配置相应参数。

**提示**：
具体参数列表及默认值需参考官方最新手册或联系技术支持获取完整参数清单。

## 4. 常见问题（FAQ）

### Q：KFS 默认同步所有表吗？如何改为只同步指定库？
A：是的，默认解析所有表对象。通过配置 `property=replicator.filter.replicate.do` 参数（如 `flysync.*`）可精确指定同步的库和表。

### Q：HA 节点间通信的默认端口是多少？
A：在 KFS-HA 配置示例中，节点地址格式为 `IP:8081::优先级`，**8081** 是 HA 节点间通信的默认示例端口。

### Q：如何配置 KFS 在断连后自动重试的次数和间隔？
A：在 `flysync.ini` 中配置 `repl_auto_recovery_max_attempts`（默认 100）、`repl_auto_recovery_delay_interval`（默认 10s）和 `repl_auto_recovery_reset_interval`（默认 300s）。

### Q：企业版的高级参数在哪里配置？有哪些关键参数？
A：在 `flysync.ini` 的源端（如 `[mysql_master]`）和目标端（如 `[kes_slave]`）段中配置。具体参数列表需参考官方最新文档。

### Q：如果不知道管控平台或其他服务的默认端口，该如何查找？
A：管控平台、服务中心、比对服务等核心服务的默认端口需查阅对应版本的《安装部署手册》或联系厂商确认实际部署中的端口配置。

## 5. 最佳实践

💡 **建议**：遵循**最小权限原则**，同步范围尽量精确到库或表，避免同步 `*` 导致的全表扫描性能损耗。

💡 **建议**：生产环境建议根据网络质量调整 `repl_auto_recovery_delay_interval`，避免频繁重试造成日志爆炸。

💡 **建议**：严格记录管控平台、服务中心等非 8081 端口的实际配置值，防止与其他服务冲突。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
