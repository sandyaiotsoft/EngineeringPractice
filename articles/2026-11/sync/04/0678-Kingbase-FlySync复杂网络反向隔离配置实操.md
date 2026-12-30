# Kingbase FlySync复杂网络反向隔离配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/05b43131-d8d0-4103-b3fe-df7586f5f384.webp)

本文旨在指导运维工程师在存在防火墙、单向通信光闸或跨网段隔离的复杂网络环境中，配置电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)实现数据同步。KFS原生支持跨网段、跨网络隔离装置、单向通信光闸及物理隔离网络等复杂拓扑结构。通过正确配置同步拓扑、连接信息及对象过滤规则，可确保在**严格网络隔离环境下数据链路的稳定连通**。

## 1. 操作目标与适用环境

本指南适用于已采购KFS的DBA和运维工程师。操作目标是在源端与目标端之间存在网络隔离设备（如防火墙、单向光闸）的场景下，完成[KFS的安装、配置及验证](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。

**适用环境**：
- 源端与目标端服务器操作系统兼容（参考官方文档）。
- 网络层面允许特定端口的通信（或为单向光闸场景，需配合特定拓扑）。
- 源端和目标端数据库账户具备CDC读取权限及同步账户权限。

## 2. 安装部署

### 步骤 1：安装 KFS 组件
在源端和目标端分别解压KFS安装包，并在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。

**预期结果**：KFS 服务进程运行正常，管理控制台可访问。

**验证方法**：执行 `fspm validate` 校验配置文件，随后执行 `fspm install` 安装服务。

### 步骤 2：初始化配置
安装完成后，复制 `license.dat` 到安装目录，并启动服务。

**预期结果**：`replicator start` 执行后，服务状态显示为 `ONLINE`。

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置步骤（反向隔离核心）

### 步骤 1：选择同步拓扑
在 `flysync.ini` 中配置源端与目标端的角色及连接信息。KFS支持1对1、1对多、多对1、级联、双向等拓扑。在隔离环境中，需根据网络允许的数据流向选择**单向同步或双向同步模式**。

### 步骤 2：配置连接信息
填写源端和目标端的数据库连接参数（IP、端口、用户名、密码）。在反向隔离场景中，需特别注意防火墙策略是否允许KFS管理通道和数据通道的通信。

**关键配置示例**：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# ... 其他HA配置 ...

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# ... 其他配置 ...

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

### 步骤 3：配置对象过滤（可选但推荐）
使用 `property=replicator.filter.replicate.do` 参数指定需要同步的表对象，避免全表扫描，减轻网络负载。

**预期结果**：仅同步配置中指定的表对象DML。

**验证方法**：在源端插入测试数据，检查目标端是否仅出现指定表的数据变更。

**关键配置示例**：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 步骤 4：配置事务一致性（企业版）
开启基于事务的同步选项，确保端到端事务级完整性。

**预期结果**：源端事务提交后，目标端数据保持一致，无丢失或重复。

**验证方法**：在源端执行事务操作，检查目标端数据状态及日志中的 `appliedLastSeqno` 增长情况。

## 4. 验证测试

### 步骤 1：启动同步任务
在控制台启动同步任务，观察日志输出。

### 步骤 2：验证链路连通性
查看同步任务日志，确认无连接超时或拒绝错误。

**关键信息**：同步状态使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控。

### 步骤 3：数据一致性验证
在源端插入测试数据，检查目标端是否实时或准实时出现。

**预期结果**：目标端数据与源端一致，无丢失或重复。

### 步骤 4：反向/隔离场景专项验证
模拟网络中断或单向光闸限制，观察KFS的重试机制和日志记录。

**验证方法**：检查 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 日志文件，确认重试策略生效。

## 5. 常见问题

### Q：配置后同步任务启动失败，提示连接超时？
A：检查防火墙/光闸策略，确保KFS管理端口和数据端口在允许通信的方向上是开放的。

### Q：如何只同步特定表，避免全表扫描？
A：使用 `property=replicator.filter.replicate.do` 参数指定正则表达式过滤对象。

### Q：双向同步配置后，出现数据冲突怎么办？
A：检查双向同步配置，确保冲突解决策略已设置，或检查业务逻辑是否允许双向写入。

### Q：单向光闸环境下，如何实现反向数据同步？
A：单向光闸通常只允许单向通信，需评估是否需部署反向光闸或使用KFS的特定单向同步拓扑，并配合人工或批处理脚本实现反向数据回传。

### Q：同步性能下降，如何优化？
A：检查网络带宽，优化过滤规则，减少需要同步的对象数量，启用基于事务的同步以减少网络交互。

## 6. 最佳实践

💡 **建议**：为KFS同步账户分配**最小必要权限**，遵循最小权限原则，降低安全风险。

💡 **建议**：务必配置对象过滤，避免同步不必要的大表或日志表，减轻网络和数据库负载。

💡 **建议**：启用KFS的告警功能，监控同步延迟和错误，及时通过账号搜索用户订阅信息排查问题。

💡 **建议**：定期使用KFS的评估功能，检查配置是否符合同步服务安装要求，并导出评估报告。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
