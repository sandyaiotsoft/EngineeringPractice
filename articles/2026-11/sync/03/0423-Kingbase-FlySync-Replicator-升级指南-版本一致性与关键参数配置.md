# Kingbase FlySync Replicator 升级指南：版本一致性与关键参数配置

本文档旨在指导 DBA 和运维工程师完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 replicator 组件升级或新部署。核心目标是确保源端与目标端 KFS 版本的一致性，并正确配置 `serverId`、端口及过滤参数，以避免通信冲突和同步错误。

**适用环境**：异构数据同步场景，源端为多种主流关系型数据库，目标端为多种主流关系型数据库。

## 1. 操作目标与环境准备

### 1.1 操作目标：确保 KFS Replicator 版本一致性与链路连通

KFS 作为实时数据同步工具，其 replicator 组件负责解析源端数据库日志并传输至目标端。**版本一致性是升级或部署的首要前提**。根据官方建议，解压 KFS replicator 压缩文件时，建议使用 C4 版本，且**版本一定要与源端 KFS 保持一致**。版本不一致可能导致通信协议不兼容、启动失败或数据解析错误。

### 1.2 环境准备：系统要求与前置检查清单

在执行升级或部署前，请完成以下检查：
1.  **网络连通性**：确保源端数据库、源端 KFS 节点、目标端 KFS 节点、目标端数据库之间的网络互通，特别是 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）的防火墙策略已开放。
2.  **端口规划**：检查目标服务器上 11000、11001（JMX）、3112 等端口是否被占用。
3.  **配置文件备份**：**务必备份现有的 `flysync.ini` 配置文件**，以便在升级失败时快速回滚。

## 2. 安装部署：版本一致性与服务启动

### 2.1 解压与安装：C4 版本解压规范

1.  将 KFS 安装包上传至目标服务器指定目录。
2.  使用推荐的 C4 版本进行解压。请确保解压后的文件结构与源端 KFS 保持一致。
3.  在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。

**预期结果**：安装目录结构完整，配置文件 `flysync.ini` 存在且语法正确。

### 2.2 启动验证：检查 RMI 与 KUFL 端口状态

启动 KFS 服务后，需验证关键端口是否处于监听状态。

**验证方法**：
执行命令检查端口监听情况：
```bash
netstat -tlnp | grep -E '11000|3112'
```
**预期结果**：
- `11000` (RMI 端口) 显示为 LISTEN 状态。
- `3112` (KUFL 端口) 显示为 LISTEN 状态。
- 若端口未监听，请检查 `flysync.ini` 中的端口配置及防火墙设置。

## 3. 配置步骤：关键参数与冲突规避

### 3.1 标识配置：serverId 唯一性设置

`serverId` 是 KFS 实例在同步拓扑中的唯一标识。

- **参数键**：`property=replicator.extractor.dbms.serverId`
- **配置要求**：该值必须唯一，**不能重复**。
- **冲突处理**：若遇到报错提示与数据库节点 `serverId` 冲突，请修改此参数为一个全局唯一的 ID（如 1001, 1002 等），确保不与数据库本身的 `serverId` 重复。

### 3.2 网络配置：RMI 与 KUFL 端口规划

端口配置需避免与系统其他服务冲突，并保证源端与目标端配置对应。

- **`rmi-port`**：KFS 实例的 RMI 端口号，**默认为 11000**。
- **`kufl-port`**：KFS 服务的 KUFL 端口号，**默认为 3112**，用户可自行定义。
- **`master-kufl-port`**：指定源端 KFS 服务的 KUFL 端口号。**必须与源端配置中的 `kufl-port` 值保持一致**。

**⚠️ 警告**：若默认端口被占用，请在 `flysync.ini` 中修改 `rmi-port` 和 `kufl-port`。修改后需确保源端和目标端的 `master-kufl-port` 与对方的 `kufl-port` 相互匹配。

### 3.3 同步控制：库表过滤与大小写转换配置

#### 3.3.1 指定同步范围
默认情况下，KFS 解析所有表对象的 DML 语句。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- **`property=replicator.filter.replicate.do`**：指定同步的表对象。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。

#### 3.3.2 异构数据库大小写转换
当源端与目标端默认大小写敏感规则不一致时，需启用大小写转换过滤器。

- **`svc-remote-filters`**：设置为 `casetransform`。
- **`property=replicator.filter.casetransform.to_upper_case`**：
    - `true`：转换为大写。
    - `false`：转换为小写。

**预期结果**：配置生效后，KFS 将在传输 DML 前自动转换字符串大小写，避免目标端因大小写敏感导致同步失败。

## 4. 验证测试：链路连通性与数据同步验证

### 4.1 服务状态验证

启动 replicator 服务后，检查服务状态。

**验证方法**：
使用 `fsrepctl` 命令检查服务状态：
```bash
fsrepctl services
```
**预期结果**：
- 服务状态显示为 `state: ONLINE`。
- 若显示 `OFFLINE` 或 `ERROR`，请查看日志文件 `fsrepsvc.log` 和 `replicator-user.log` 排查错误。

### 4.2 数据同步链路验证

1.  在源端数据库的指定库表中插入测试数据。
2.  观察目标端数据库是否实时出现相同数据。
3.  检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在合理范围。

**预期结果**：目标端数据与源端保持一致，同步延迟在可接受范围内。

## 5. 常见问题：高频故障快速排查

### Q: KFS Replicator 升级时，源端和目标端的版本必须完全一致吗？
**A:** 是的。根据官方建议，解压 KFS replicator 压缩文件时建议使用 C4 版本，且版本**一定要与源端 KFS 保持一致**。版本不一致可能导致通信协议不兼容或启动失败。

### Q: 启动 KFS 时提示 "serverId 冲突" 或 "与数据库节点冲突"，如何解决？
**A:** 这是 `property=replicator.extractor.dbms.serverId` 配置冲突导致的。请修改此参数为一个全局唯一的 ID，确保不与数据库本身的 serverId 重复。

### Q: 默认端口 11000 (RMI) 和 3112 (KUFL) 被占用怎么办？
**A:** 您可以自定义端口。在配置文件中修改 `rmi-port` (默认11000) 和 `kufl-port` (默认3112)。注意，`master-kufl-port` 必须与源端配置的 `kufl-port` 值保持一致。

### Q: 从多种主流关系型数据库同步数据到其他主流关系型数据库时，因大小写敏感导致同步失败，如何配置过滤器？
**A:** 启用大小写转换过滤器。配置 `svc-remote-filters=casetransform`，并根据目标端要求设置 `property=replicator.filter.casetransform.to_upper_case=true` (转大写) 或 `false` (转小写)。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 6. 最佳实践：升级与运维建议

💡 **建议**：
1.  **升级前备份**：在执行任何升级操作前，务必备份 `flysync.ini` 配置文件及现有数据，以便快速回滚。
2.  **异构场景优先配置过滤器**：在多种主流关系型数据库之间的异构同步场景中，建议优先配置 `casetransform` 过滤器，以避免因大小写敏感规则不同导致的数据解析失败。
3.  **自定义端口**：生产环境中，建议自定义 `kufl-port` 和 `rmi-port`，避免与系统其他服务或默认端口冲突，提高部署的灵活性和安全性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
