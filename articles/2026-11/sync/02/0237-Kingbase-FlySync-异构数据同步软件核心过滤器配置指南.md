# Kingbase FlySync 异构数据同步软件核心过滤器配置指南

本文旨在指导运维工程师和DBA配置电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的核心过滤器，实现精准的数据同步控制。通过配置过滤器，您可以实现细粒度的数据集成、数据脱敏及容灾保护，确保同步任务仅处理业务所需的数据变更。适用环境为已部署KFS组件的生产或测试环境，且源端与目标端数据库网络连通正常。

## 环境准备与基础配置

在配置过滤器之前，请确保系统满足Linux或Windows服务器要求，且KFS服务已正常启动。前置检查需确认源端已开启归档或Redo日志，目标端拥有足够的写入权限。

⚠️ **警告**：在进行任何过滤器配置变更前，务必备份 `flysync.ini` 文件及现有的JSON配置文件，以便在配置错误时快速回滚。

KFS的安装部署完成后，核心配置文件位于安装目录下的 `flysync.ini`。初始化同步任务的基本结构依赖于该文件中的 `[defaults]` 及具体数据源段（如 `[mysql_master]`、`[kes_slave]`）。过滤器配置主要通过在 `flysync.ini` 中添加 `property` 键值对，或引用外部JSON配置文件来实现。

## 关键过滤器配置实操

### 基于操作类型的过滤 (`skipeventbytype`)

该功能允许针对不同表设置仅允许特定的操作类型进行同步。例如，针对表T1仅允许同步INSERT操作，忽略UPDATE和DELETE。

在 `flysync.ini` 中，通过配置 `skipeventbytype` 属性来定义过滤规则。虽然具体JSON结构需参考官方文档，但通常逻辑是定义表名与允许的操作类型映射。

**预期结果**：配置生效后，源端对T1表执行的UPDATE或DELETE语句将被KFS捕获但丢弃，不会发送至目标端。

**验证方法**：在源端执行针对T1表的UPDATE语句，检查KFS日志中是否有丢弃记录，并确认目标端T1表数据未发生变化。

### 基于字段值的过滤 (`fieldvalue`)

KFS支持基于字段值过滤DML。当源端数据变更符合特定条件时，可以选择不同步该条记录。

配置方式通常涉及定义JSON规则，指定字段名、操作符及期望值。例如，过滤掉状态为“无效”的数据变更。

**预期结果**：源端修改符合条件字段的记录，KFS解析后判断不满足同步条件，从而跳过该事务。

**验证方法**：源端修改符合过滤条件的字段值，观察目标端对应记录未发生更新。

### 基于列的过滤 (`dropcolumn`)

`dropcolumn` 过滤器用于从解析出的SQL中移除指定列。这常用于数据脱敏或避免同步敏感列。

配置需在KFS安装目录创建 `dropcolumn.json` 文件，指定schema、table和columns。

```json
{
  "schema": "public",
  "table": "user_info",
  "columns": ["id_card", "phone"]
}
```

**预期结果**：源端更新 `id_card` 或 `phone` 列时，KFS在生成目标端SQL时会剔除这些列，目标端该列值保持不变（或保持上次同步值）。

**验证方法**：源端更新被过滤列的值，检查目标端该列数据未随源端变更而更新。

### DDL 同步控制 (`ddlSupport` & `dropstatementdata`)

DDL同步控制分为两部分：`ddlSupport` 用于同步指定对象的DDL（支持模式/表级过滤），而 `dropstatementdata` 用于控制是否解析DDL。

建议在目标端配置 `dropstatementdata` 为 `true` 以不解析DDL，或者配置为 `false` 以启用 `ddlSupport` 的精细过滤。

**预期结果**：源端执行非同步范围的DDL（如创建无关表），目标端无报错且结构未变；或执行允许范围内的DDL，目标端结构同步更新。

**验证方法**：源端执行非同步范围的DDL，确认目标端无报错且结构未变。

### 数据对象范围过滤 (`replicate` & 正则)

`replicate` 过滤器用于指定同步的范围，例如配置 `flysync.*` 表示同步 `flysync` 库下的所有表。同时，KFS支持通过正则表达式进行数据对象过滤，适用于批量过滤特定命名规则的对象。

在 `flysync.ini` 中配置：

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

或使用正则表达式配置对象匹配规则。

**预期结果**：源端同步范围外的表操作，KFS日志无记录，目标端无变化。

**验证方法**：源端对范围外的表执行DML，检查KFS日志无相关记录。

### 延迟同步配置 (`delay`)

延迟同步允许源端和目标端的同步始终保持一个时间差。当源端发生误操作时，可以在一定时间内在目标端进行补救（数据找回）。

配置 `delay` 参数，单位通常为秒或分钟（具体需参考官方文档）。例如，设置延迟1小时。

**预期结果**：源端误操作后，目标端数据在延迟窗口内保持旧状态，为恢复提供时间窗口。

**验证方法**：源端执行误操作，在延迟窗口内恢复源端数据，确认目标端数据未被污染。

## 验证测试

配置完成后，需检查KFS服务状态及日志以确认过滤器生效。

1. **检查服务状态**：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看 `state: ONLINE`。
2. **查看日志**：检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。
3. **关键字搜索**：在日志中搜索 `drop`、`filter`、`skip` 等关键字，确认过滤逻辑已执行。

## 常见问题

### Q：配置 `skipeventbytype` 后，如何确认过滤器是否真正生效？
A：在源端对配置过滤的操作类型（如UPDATE）执行变更，观察KFS日志中是否有关于该事件被丢弃的记录，并检查目标端数据是否未发生变化。

### Q：`dropcolumn` 过滤器是删除目标端的列，还是仅仅不同步该列的值？
A：`dropcolumn` 是通过JSON配置将指定列从**解析出的SQL中删除**。这意味着目标端的表结构不会改变，但目标端该列的值在同步过程中不会被源端的变更所更新。

### Q：延迟同步（`delay`）配置后，如果源端在延迟期间执行了DROP TABLE操作，目标端会受影响吗？
A：延迟同步主要适用于DML补救。对于DDL操作，需结合 `ddlSupport` 和 `dropstatementdata` 配置。若未配置DDL延迟或同步，DDL可能立即生效或不被同步。需根据具体DDL过滤器配置判断。

### Q：正则表达式过滤数据对象时，语法格式是怎样的？
A：KFS支持通过正则表达式进行数据对象过滤。建议参考官方文档中 `replicate` 或相关过滤器配置章节，通常遵循标准正则语法，并在 `flysync.ini` 或JSON配置中指定正则模式。

### Q：`ddlSupport` 和 `dropstatementdata` 可以同时使用吗？优先级如何？
A：`ddlSupport` 用于同步指定对象DDL，而 `dropstatementdata` 建议配置在目标端且不解析DDL。两者功能侧重不同，`dropstatementdata` 更像是一个开关。若配置为不解析，则可能忽略 `ddlSupport` 的详细过滤规则。建议先配置 `dropstatementdata` 为false（即解析DDL），再使用 `ddlSupport` 进行精细过滤。

## 最佳实践

💡 **建议**：在生产环境配置变更前，务必先在测试环境验证过滤器的性能影响。过滤器会增加KFS的解析开销，**合理配置过滤器范围**可以减少不必要的解析工作，提升同步性能。

💡 **建议**：采用灰度发布策略，先对少量表或特定操作类型启用过滤器，观察日志无误后再全量推广。

💡 **建议**：定期清理无效或过时的过滤器配置，避免配置冗余导致维护困难。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
