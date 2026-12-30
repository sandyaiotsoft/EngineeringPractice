# Kingbase FlySync源端断点续传：多数据库指定偏移量实操

本文旨在解决电科金仓异构数据同步软件Kingbase FlySync（简称KFS）在同步链路中断后，如何从指定的全量备份点恢复增量同步的问题。适用场景包括源库重启、网络中断或KFS进程异常后的断点续传，**适用版本为KFS企业版**。操作前需确保源数据库服务可用且日志完整，避免从头全量解析或数据遗漏。

## 环境准备

在开始断点续传配置前，需确认以下前置条件：

1. **系统要求**：KFS Manager节点与源数据库网络连通，防火墙放行相关端口。
2. **权限检查**：拥有源数据库的读取权限及KFS管理权限。
3. **日志完整性**：确认全量备份文件及对应的日志文件（Binlog/Archive Log/Backup Set）完整且未过期。

## 配置步骤

### 1. MySQL源端：指定Binlog偏移量

**获取断点**：在MySQL源端查询当前或备份时刻的binlog位置。

**执行命令**：
```bash
fsrepctl -service mysql online -from-event <binlog_file>:<offset>
```

**参数说明**：
- `<binlog_file>`：如 `mysql-bin.000016`
- `<offset>`：如 `154`

**预期结果**：KFS从指定偏移量开始解析增量事件。

**验证方法**：执行后应看到同步状态变更为 `state: ONLINE`，并检查 `appliedLastSeqno` 是否从指定偏移量后开始增长。

### 2. SQL Server源端：指定Event ID

**获取断点**：从SQL Server全量备份中获取对应的`eventID`。

**执行命令**：
```bash
fsrepctl -service sqlserver online -from-event ${eventID}
```

**参数说明**：
- `${eventID}`：备份转换得来的唯一标识符。

**预期结果**：KFS从该Event ID对应的日志位置开始持续解析。

**验证方法**：检查 `fsrepsvc.log` 日志，确认无 `Error` 或 `Skip` 异常记录，同步状态显示为 `state: ONLINE`。

### 3. Oracle源端：重置后指定断点

**前置操作**：执行重置命令以清除旧的同步状态。

```bash
fsrepctl -service oracle reset -all -y
```

**执行启动**：重置后启动服务，KFS将尝试从最新可用断点或默认检查点恢复。

**预期结果**：KFS服务状态变更为 `state: ONLINE`，并开始从重置后的检查点同步数据。

**验证方法**：检查 `fsrepsvc.log` 日志，确认无 `Error` 或 `Skip` 异常记录，同步状态显示为 `state: ONLINE`。

## 验证测试

- **同步状态检查**：
  ```bash
  fsrepctl -service <source_type> status
  ```
  - **预期结果**：状态显示为 `state: ONLINE`。

- **数据一致性验证**：
  - 对比源端与目标端在指定断点后的数据行数或校验和。
  - 检查KFS日志文件，确认无 `Error` 或 `Skip` 异常记录。

- **链路连通性**：使用 `fsrepctl ping` 或类似命令测试源端到KFS代理的连接。

## 常见问题

### Q：如何获取MySQL binlog的精确偏移量？
A：在MySQL中使用 `SHOW MASTER STATUS;` 或查询备份时的 `SHOW BINARY LOG STATUS` 获取精确位置。

### Q：SQL Server的Event ID是如何生成的？
A：通常由KFS备份工具在生成备份集时记录，或从备份文件的元数据中提取。

### Q：Oracle源端执行reset后，具体的断点指定命令是什么？
A：需结合Oracle RMAN备份信息，参考官方文档补充完整的`reset`后指定参数命令。

### Q：断点续传失败时，如何排查日志错误？
A：检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，定位具体的错误代码和描述。

### Q：执行断点重新指定前，需要备份哪些关键配置文件？
A：建议备份 `flysync.ini` 配置文件，以便在操作失败时快速回滚。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
