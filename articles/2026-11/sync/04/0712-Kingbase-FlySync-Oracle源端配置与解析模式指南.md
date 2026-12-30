# Kingbase FlySync Oracle源端配置与解析模式指南

本文旨在指导运维工程师完成**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**针对Oracle数据库作为源端的配置工作。通过本指南，读者将掌握从Oracle前置环境准备、KFS源端服务部署到解析模式选择的全流程操作，确保异构数据同步链路的稳定运行。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是建立从Oracle数据库到目标端（如KingbaseES）的稳定数据同步通道。**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**作为源端代理，需正确解析Oracle事务日志，并将变更数据实时或准实时地传输至目标库。

### 1.2 适用环境与解析模式
KFS支持基于Oracle作为源端的数据同步，提供两种解析方式以适应不同场景：
1. **Redo模式**：直接解析Redo日志，适用于对延迟要求极高的场景。
2. **Logminer模式**：基于解析在线日志的形式，由Logminer引擎做日志解析，适用于标准生产环境，稳定性高。

### 1.3 前置检查清单
在部署KFS之前，请确保满足以下条件：
*   Oracle数据库处于归档模式（Archive Log Mode）。
*   已开启补充日志（Supplemental Log Data）。
*   网络连通性：KFS服务器与Oracle数据库服务器之间网络互通。
*   权限准备：KFS同步账号需具备查询视图、访问字典表等权限。

## 2. Oracle源端基础配置

### 2.1 Oracle数据库前置设置
请参照Oracle官方文档开启归档日志和补充日志。通常需执行以下逻辑操作（具体SQL语句因Oracle版本和策略而异，建议DBA执行）：
1.  确保数据库处于ARCHIVELOG模式。
2.  开启最小补充日志：`ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;`
3.  为需要同步的表开启主键或唯一键补充日志（若表无主键，需开启行ID补充日志）。

### 2.2 KFS源端服务安装与启动
在源端服务器安装KFS软件包。若使用龙芯平台UOS操作系统，需注意JDK兼容性。
*   **注意**：龙芯平台UOS下使用KFS自带JDK安装包部署时，可能出现图形化安装界面显示异常。
*   **解决方案**：需从服务器厂商获取对应版本的JDK8进行部署，以确保兼容性。

启动KFS源端服务，确保服务进程正常运行。

### 2.3 核心配置文件修改
KFS的配置主要依赖于`application.properties`及相关同步配置文件。以下是源端配置的关键参数说明，请根据实际环境修改：

```properties
# KFS 源端配置示例

# 指定KFS同步服务的角色，源端必须设置为 master
role=master

# 源端服务所在服务器的IP地址
master=DB_HOST

# 指定源端KFS服务的kufl端口号（用于内部通信）
master-kufl-port=3111

# 目标端数据库的IP地址
replication-host=DB_HOST

# 目标端数据库的端口号
replication-port=54321

# 目标端数据库的用户名
replication-user=kfs_sync

# 目标端数据库的密码
replication-password=REDACTED

# 目标端数据库类型，例如 kingbase 或 mysql
datasource-type=kingbase

# 目标端数据库名称
kingbase-dbname=sync_db

# 关闭重连重试功能（设置为0表示关闭）
repl_auto_recovery_max_attempts=0
```

**预期结果**：配置文件修改后，重启KFS源端服务，服务应能读取新的IP和端口配置，无报错日志。

## 3. 解析模式配置详解

### 3.1 Redo解析模式配置要点
Redo模式直接解析Oracle Redo日志。
*   **适用场景**：对延迟要求极高，且Oracle数据库支持直接读取Redo日志文件（通常需配置Oracle客户端或特定驱动）。
*   **配置重点**：确保`datasource-type`正确指向Oracle源端，并配置好Redo日志路径或连接参数。

### 3.2 Logminer解析模式配置要点
Logminer模式通过Oracle提供的Logminer工具解析在线日志。
*   **适用场景**：标准生产环境推荐，稳定性高，对Oracle版本兼容性较好。
*   **配置重点**：需确保KFS服务器具备访问Oracle在线日志目录的权限，或配置正确的Oracle连接信息以便Logminer工作。
*   **优势**：相比Redo模式，Logminer对日志格式的解析更为规范。

### 3.3 关键参数说明与适配
在配置文件中，以下参数需特别注意：

| 参数名 | 说明 | 示例值 |
| :--- | :--- | :--- |
| `role` | 指定KFS同步服务的角色，源端使用 `master` | `master` |
| `master` | KFS源端服务所在服务器的IP地址 | `DB_HOST` |
| `kufl-port` | 目标端KFS服务的kufl端口号（默认3112，可自定义） | `3112` |
| `svc-remote-filters` | 过滤规则，如大小写转换 | `casetransform property=replicator.filter.casetransform.to_upper_case=true` |

**💡 建议**：若目标端为KingbaseES（SQLServer兼容模式）作为元信息库，可能会遇到数据比对报错问题。
*   **解决方案**：需手动在`application.properties`文件中的JDBC连接串中增加 `&initParams=nocount=off`。

## 4. 验证测试与排错

### 4.1 服务状态验证
启动KFS源端服务后，检查进程状态。
```bash
# 检查KFS源端进程是否运行
ps -ef | grep kfs
```
**预期结果**：应看到KFS源端进程（role=master）正在运行，且无异常退出。

### 4.2 同步链路连通性验证
检查KFS源端与Oracle数据库、以及KFS源端与目标端之间的网络连通性。
*   验证Oracle源端端口（默认1521）是否可达。
*   验证目标端数据库端口是否可达。
*   检查KFS内部通信端口（如3111/3112）是否开放。

### 4.3 数据一致性快速验证
启动同步任务后，观察KFS控制台或日志输出。
*   **验证方法**：在源端Oracle插入一条测试数据，观察目标端是否在规定时间内出现该数据。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS源端支持哪些版本的Oracle数据库？
A：KFS支持基于Oracle作为源端的数据同步，具体版本兼容性建议向厂商确认，但需严格遵循关于宽表、压缩表和长表名的限制。

### Q：Redo模式和Logminer模式的主要区别是什么？
A：Redo模式直接解析Redo日志，速度可能更快但对日志格式要求严格；Logminer模式基于解析在线日志，由Logminer引擎处理，稳定性更高，是生产环境的常见选择。

### Q：为什么同步报错“不支持无主键宽表解析”？
A：当前版本未适配无主键宽表的Redo日志格式解析，特别是列数超过110列的表。建议为同步表添加主键，或避免同步此类宽表。

### Q：Oracle源端表名长度超过30字符如何处理？
A：Oracle 12C后支持表名超过30字符，但默认不记录事务日志，KFS无法解析。建议修改表名为30字符以内，或联系厂商确认是否有补丁支持。

### Q：如何确认KFS源端服务已正确启动并监听？
A：检查进程状态及日志文件，确认`role=master`进程存在，且无连接超时或权限拒绝的报错信息。

### 5.2 项目经验最佳实践

**💡 建议**：在生产环境中，优先选择**Logminer**模式进行配置，除非有明确的低延迟需求且测试证明Redo模式更优。

**💡 建议**：对于元信息库使用KingbaseES（SQLServer兼容模式）的场景，务必在JDBC连接串中添加`&initParams=nocount=off`，以避免数据比对报错。

**💡 建议**：在部署前，务必对源端Oracle表结构进行扫描，排除超过110列的无主键表、压缩表及长表名表，避免同步任务启动后频繁失败。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
