# Kingbase FlySync命令行工具配置源端与目标端连接参数实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


本文旨在指导运维工程师使用电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的命令行工具，完成源端与目标端数据库连接参数的配置。通过明确参数含义、角色分配及异构场景下的特殊处理，确保同步链路建立成功。

## 1. 操作目标与适用环境

### 1.1 本文目标
配置KFS实例以连接异构数据源。核心操作包括：
1. **参数详解**：明确 `replication-host`、`replication-port` 等参数在源端与目标端的指向差异。
2. **角色配置**：区分源端（Master）与目标端（Slave）的KFS服务配置。
3. **特殊场景处理**：配置MySQL特有的ServerID、乱码处理及大小写过滤。
4. **验证方法**：使用 `cmdcompare` 命令验证链路连通性与数据一致性。

### 1.2 适用版本与环境要求
- **适用产品**：电科金仓异构数据同步软件Kingbase FlySync（KFS）。
- **环境要求**：源端与目标端网络互通；需确保 `rmi-port`（默认11000）与 `kufl-port`（默认3112）未被占用。

## 2. 环境准备与前置检查

### 2.1 网络与端口规划
在配置前，需规划以下端口白名单：
- **RMI/JMX端口**：11000/11001（KFS实例管理端口）。
- **KUFL端口**：3112（KFS服务间通信端口，可自定义）。
- **管控/服务端口**：8089（管控平台）、8090（服务中心）、8091（比对服务）。

⚠️ **警告**：请勿将 8088 误认为默认管控端口，亦不要将 8080/8081 全局替换为默认值，具体端口需按实际配置确认。

### 2.2 数据库前置条件检查
- 确保源端与目标端数据库用户（`replication-user`）具备读取/写入权限。
- 若源端为MySQL，需确保全局 `serverId` 唯一，避免冲突。

## 3. 源端KFS配置实操

### 3.1 配置源端数据库连接参数
在源端KFS配置中，使用以下参数指向源端数据库：
- `replication-host`：源端数据库IP地址。
- `replication-port`：源端数据库端口号。
- `replication-user` / `replication-password`：数据库认证信息。
- `datasource-type`：数据源类型（如 `mysql`）。
- `kingbase-dbname`：若源端为KES，指定同步的数据库名。

### 3.2 配置源端KFS服务角色与端口
源端KFS服务需指定为 `master` 角色，并配置内部通信端口：
- `role=master`：指定当前服务为源端。
- `master`：源端KFS服务所在服务器IP。
- `master-kufl-port`：源端KFS服务的KUFL端口，需与源端配置保持一致。

### 3.3 源端特有参数配置（MySQL示例）
针对MySQL源端，需处理异构同步中的特殊问题：
1. **唯一ServerID**：配置 `property=replicator.extractor.dbms.serverId`，确保值全局唯一。
2. **防乱码**：开启 `enable-heterogeneous-master=true`，避免MySQL解析字符串乱码。
3. **大小写转换**：使用 `svc-remote-filters=casetransform` 配合 `property=replicator.filter.casetransform.to_upper_case=true` 处理大小写差异。

## 4. 目标端KFS配置实操

### 4.1 配置目标端数据库连接参数
在目标端KFS配置中，参数指向目标端数据库：
- `replication-host`：目标端数据库IP地址。
- `replication-port`：目标端数据库端口号。
- `replication-user` / `replication-password`：目标端数据库认证信息。
- `datasource-type`：目标端数据源类型。

### 4.2 配置目标端KFS服务角色与端口
目标端KFS服务需指定为 `slave` 角色：
- `role=slave`：指定当前服务为目标端。
- `kufl-port`：目标端KFS服务的KUFL端口（默认3112，可自定义）。
- `members`：当前服务器IP地址。
- `profile-script`：指定环境变量文件路径。

## 5. 验证测试与数据校验

### 5.1 服务状态验证
配置完成后，通过命令行检查服务状态：
- 执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
- **预期结果**：看到 `state: ONLINE`。若为 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

### 5.2 数据一致性校验 (`cmdcompare`)
使用KFS提供的命令行工具进行数据比对：
1. 切换到命令目录：`cd console/bin`。
2. 查看帮助：`./cmdcompare help`。
3. 执行校验命令，确认源端与目标端数据一致。

## 6. 常见问题与解决方案

### Q: `replication-host` 参数在源端和目标端配置时有什么区别？
A: 参数名相同，但含义取决于当前命令的上下文。在配置源端KFS服务时，它指向源端数据库IP；在配置目标端KFS服务时，它指向目标端数据库IP。请根据配置的服务角色区分。

### Q: 配置源端MySQL同步时，为什么必须设置 `serverId`？
A: `property=replicator.extractor.dbms.serverId` 必须唯一。在MySQL异构同步中，ServerID用于识别数据源节点，重复会导致冲突或同步错误。

### Q: 同步过程中出现数据乱码或大小写不一致，该如何在命令行中解决？
A: 1. **乱码**：在源端配置中增加 `enable-heterogeneous-master=true`。2. **大小写**：使用 `svc-remote-filters` 参数配置 `casetransform` 过滤器，设置 `to_upper_case=true` 或 `false` 进行转换。

### Q: KFS源端和目标端的角色参数 `role` 应该分别设置为什么值？
A: 源端KFS服务角色应设置为 `master`，目标端KFS服务角色应设置为 `slave`。这决定了数据流向和KFS内部的处理逻辑。

### Q: 配置完成后，如何验证同步链路是否真的通了且数据一致？
A: 进入KFS安装目录下的 `console/bin` 路径，使用 `cmdcompare` 命令进行数据校验。参考其帮助文档进行具体的表或库级比对，以确认数据已正确同步。

## 7. 最佳实践建议

💡 **建议**：
1. **服务命名规范**：建议服务名全部小写（如 `[mysql_master]`），避免大小写敏感问题。
2. **唯一性检查**：确保源端MySQL的 `serverId` 在全局范围内唯一。
3. **端口规划**：配置前规划好 `rmi-port` 和 `kufl-port`，避免与现有服务冲突。
4. **故障排查**：若需查看原始错误信息，可将 `repl_auto_recovery_max_attempts` 设置为 `0` 以关闭自动重连。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
