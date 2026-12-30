# Kingbase FlySync 连接 Oracle RAC 配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f6bb3bca-8269-4791-b022-607a7e1bc921.webp)

本文档旨在指导运维工程师在 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 环境中，针对 **Oracle RAC** 架构进行源端或目标端的配置与安装。通过本指南，您可以完成从环境准备、服务安装、关键参数配置到链路验证的全流程操作。

**核心能力说明**：KFS 支持基于 **Oracle RAC** 作为源端或目标端的数据同步。推荐使用 **[Redo 日志解析方式](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)**，该方式直接解析 redo 日志，对源端 Oracle 性能影响较小，解析效率高，且天然支持断点续传，确保数据一致性。

## 1. 适用场景与环境

### 1.1 适用场景
本指南适用于以下场景：
- **源端为 Oracle RAC**：需要将 Oracle RAC 中的实时数据同步至其他数据库。
- **目标端为 Oracle RAC**：需要将其他数据库的数据同步至 Oracle RAC。
- **高可用同步需求**：依赖 Oracle SCAN IP 实现节点故障转移（Failover）时的无缝切换，无需人工干预修改同步配置。

### 1.2 环境要求
- **操作系统**：Linux（主流发行版，如 CentOS 7/8, Ubuntu 18.04/20.04）。
- **网络环境**：KFS 服务器需能访问 Oracle 数据库的 SCAN IP 及端口，以及 HA 集群节点间的通信端口。
- **权限要求**：安装用户需具备 sudo 权限，Oracle 端需具备读取 Redo 日志或访问归档日志的权限。

## 2. 环境准备

### 2.1 版本与兼容性检查
在开始配置前，请确认软件版本兼容性：
- **KFS 版本**：需确保 KFS 版本为 **V1R6C4** 及以上，才正式支持 Oracle RAC One Node。
- **Oracle 版本**：KFS 支持 Oracle 10g、11g、12c 和 19c 版本作为源端或目标端。

> **验证方法**：执行 `fspm version` 查看当前 KFS 版本，确保主版本号符合 V1R6C4 及以上要求。

### 2.2 前置检查清单
1. **Oracle 端配置**：
   - 确认 Oracle 数据库已启用归档模式（Archive Log Mode）。
   - 确认 Oracle 已配置 **SCAN IP**，且 `remote_listener` 参数值指向 SCAN IP。这是实现节点切换后 KFS 无需更改 IP 即可访问数据库和 ASM 存储的关键。
2. **KFS 端准备**：
   - 准备安装包及 `license.dat`。
   - 确保防火墙开放必要端口（详见第 4.3 节）。

## 3. 安装部署

### 3.1 KFS 安装前准备
1. 解压安装包至指定目录。
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 KFS 服务安装与启动
遵循标准安装链路，确保服务正常启动：

1. **校验配置**：
   ```bash
   # 执行整行不带参数，校验 flysync.ini 语法
   fspm validate
   ```
   > **预期结果**：输出校验通过信息，无错误提示。

2. **安装服务**：
   ```bash
   fspm install
   ```
   > **预期结果**：安装完成，提示服务注册成功。

3. **部署 License**：
   ```bash
   # 将 license.dat 复制到安装目录
   cp license.dat /opt/kfs/install/
   ```

4. **启动服务**：
   ```bash
   replicator start
   ```

5. **验证服务状态**：
   ```bash
   fsrepctl services
   # 或查看特定服务状态
   fsrepctl -service <服务名> status
   ```
   > **预期结果**：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 Oracle 源端/目标端关键配置
为确保 KFS 能稳定连接并支持故障转移，**必须**在 Oracle 端进行以下配置：

1. **配置 SCAN IP**：
   确保 Oracle 监听器配置使用 SCAN IP，而非单个节点 VIP。
2. **配置 remote_listener**：
   在 Oracle 数据库中执行：
   ```sql
   ALTER SYSTEM SET remote_listener='scan_ip_address:1521' SCOPE=BOTH;
   ```
   > **关键信息**：此配置确保当 RAC One Node 实例迁移到新节点时，SCAN IP 依然有效指向新节点，KFS 无需重新配置 IP 即可继续同步。

### 4.2 KFS 同步任务配置（Redo解析模式）
在 `flysync.ini` 中配置源端或目标端连接信息。以下以 **Oracle 作为源端** 为例：

```ini
[oracle_source]
role=master
master=DB_HOST  # Oracle SCAN IP
members=DB_HOST
kufl-port=3112     # 默认 KUFL 端口
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 启用异构主库支持
enable-heterogeneous-master=true
# 配置过滤规则，指定同步对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 配置服务器ID
property=replicator.extractor.dbms.serverId=1001
# 恢复参数配置（示例值，具体需根据业务调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

> **关键信息**：推荐使用 **Redo 日志解析方式**，无需在 Oracle 端开启额外的 LogMiner 或 GoldenGate 组件，直接解析 Redo 日志，对源端性能影响最小。

### 4.3 HA 高可用集群配置
若部署高可用（HA）模式，需在 `flysync.ini` 和 `config.properties` 中正确配置节点信息。

1. **flysync.ini 配置**：
   ```ini
   [defaults]
   # ... 其他配置 ...
   repl_ha_cluster_mode=true
   # 目标端集群配置
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   # 源端集群配置
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```

2. **config.properties 配置**（位于 HA 包 conf 目录）：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```

   > **⚠️ 警告**：
   > - `nodeId` 和 `nodeLists` 格式为 `IP:PORT::PRIORITY`，**数字越大优先级越高**。
   > - 示例中使用的端口 **8081** 仅为配置示例，**非** KFS 默认管理端口。KFS 管控平台默认 HTTP 端口为 **8089**，服务中心默认端口为 **8090**，比对服务默认端口为 **8091**。请确保防火墙开放实际使用的端口。
   > - 目标端 `local` 列表与源端 `master` 列表不得混列。
   > - HA 至少需 2 台机器 + 1 个虚拟节点（端口写 `-1`，如 `DB_HOST:-1::0`，仅参与仲裁）。

## 5. 验证测试

### 5.1 连通性与端口验证
1. **端口检查**：
   确保以下端口在防火墙中已开放：
   - **11000/11001**：RMI/JMX 通信端口（默认 RMI 端口为 11000）。
   - **3112**：KUFL 端口（默认 KUFL 端口为 3112）。
   - **8089/8090/8091**：管控平台、服务中心、比对服务端口。

2. **服务状态验证**：
   执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。

### 5.2 数据同步链路验证
1. **启动同步**：
   ```bash
   fsrepctl start
   ```
2. **检查同步状态**：
   ```bash
   fsrepctl status
   ```
   > **预期结果**：
   > - 状态显示为 `state: ONLINE`。
   > - `appliedLastSeqno` 持续增长。
   > - `appliedLatency` 保持在较低水平。
   > - 日志 `replicator-user.log` 中无报错信息。

3. **断点续传测试**：
   模拟 KFS 服务停止后重启，检查同步是否从断点继续，而非全量重传。

## 6. 常见问题

### Q: KFS 支持哪些 Oracle 版本作为 RAC One Node 的源端或目标端？
A: KFS 支持 Oracle 10g、11g、12c 和 19c 版本。需确保 KFS 版本为 **V1R6C4** 及以上才支持 RAC One Node。

### Q: 连接 Oracle RAC One Node 时，为什么必须使用 SCAN IP？
A: 必须使用 SCAN IP 并配置 `remote_listener` 指向 SCAN IP。这样在节点切换（Failover）后，KFS 无需更改 IP 即可继续访问数据库和 ASM 存储，保证同步链路的连续性。

### Q: KFS 解析 RAC One Node 数据时，推荐哪种解析方式？有什么优势？
A: 推荐使用 **Redo 日志解析方式**。优势在于对源端 Oracle 性能影响较小，解析效率高，且支持断点续传，便于数据一致性恢复。

### Q: KFS 安装后，默认的通信端口有哪些？HA 配置中节点优先级如何设置？
A: 默认 RMI 端口为 **11000**，KUFL 端口为 **3112**。HA 节点配置格式为 `IP:PORT::PRIORITY`，**数字越大优先级越高**。注意：示例中使用的 8081 端口可能为特定场景或旧版示例，官方管控平台默认 HTTP 端口为 8089，请以实际配置为准。

### Q: 如果 Oracle RAC One Node 发生节点切换，KFS 同步会中断吗？
A: 不会中断（前提是配置正确）。通过配置 Oracle 的 `remote_listener` 指向 SCAN IP，KFS 始终通过 SCAN IP 连接。当 RAC One Node 实例迁移到新节点时，SCAN IP 依然有效指向新节点，因此 KFS 无需重新配置 IP 即可继续同步。

## 7. 最佳实践

### 7.1 性能优化建议
- **使用 Redo 解析**：相比基于日志挖掘（LogMiner）或触发器的方式，Redo 解析直接读取日志文件，CPU 开销更低，延迟更小。
- **合理设置恢复参数**：`repl_auto_recovery_max_attempts` 建议设置为 30，`repl_auto_recovery_delay_interval` 建议设置为 60s，`repl_auto_recovery_reset_interval` 建议设置为 300s。这些是默认推荐值，可根据网络波动情况微调。

### 7.2 运维监控要点
- **监控同步延迟**：定期检查 `appliedLatency`，若延迟持续升高，需检查源端 Redo 日志生成速度或网络带宽。
- **监控 HA 节点状态**：确保 HA 集群中至少半数节点在线，否则不会触发选主切换。
- **日志归档**：定期清理 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，避免磁盘空间不足。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
