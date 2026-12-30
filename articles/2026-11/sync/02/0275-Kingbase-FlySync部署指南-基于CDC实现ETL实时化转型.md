# Kingbase FlySync部署指南：基于CDC实现ETL实时化转型

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e891f692-05a4-495b-bbee-bd55b05de6dd.webp)


本文档旨在指导运维工程师完成电科金仓[异构数据同步软件Kingbase FlySync](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)（简称KFS）的安装与基础CDC（变更数据捕获）同步链路配置。通过解析物理日志，KFS能够实现从传统批量ETL向实时增量同步的转型，消除数据延迟。本文适用于已采购KFS、源端与目标端数据库已就绪的生产或测试环境。

## 1. 操作目标与适用环境

**操作目标**：完成KFS核心服务的部署，配置源端到目标端的单向主备或双活同步链路，验证数据实时同步与一致性比对能力。
**适用环境**：
- **源端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- **目标端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- **网络**：源端与目标端之间网络互通，KFS管控平台端口（默认8089、8090、8091）及同步通信端口（默认11000/11001、3112）已放行。

## 2. 环境准备

在部署前，需确保操作系统兼容Linux发行版，并准备JDK运行环境及数据库驱动包。

**前置检查清单**：
1.  **日志开启**：源端数据库必须开启归档日志（Oracle/PostgreSQL）或二进制日志（MySQL），这是CDC解析的基础。
2.  **权限配置**：同步用户需具备读取日志及目标端写入权限。
3.  **产品界限**：KFS是数据同步工具，与KingbaseES数据库是不同产品。KFS不依赖KingbaseES本地安装，仅需配置连接信息。

⚠️ **警告**：请勿将KFS的安装目录与KingbaseES的数据目录混淆。KFS配置写在`flysync.ini`中，而非数据库配置文件。

## 3. 安装部署

KFS采用命令行形态进行安装，流程标准化。

### 步骤 1：解压安装包
将安装包解压至工作目录，例如`/opt/kfs`。
**预期结果**：目录结构完整，包含`bin`、`conf`、`lib`等子目录。

### 步骤 2：初始化配置
在安装用户 `$HOME` 目录下创建`flysync.ini`配置文件。
**预期结果**：配置文件存在且格式正确。

### 步骤 3：校验与安装
执行校验命令，确保配置无误后安装。
**预期结果**：无报错输出，安装脚本更新环境变量。

### 步骤 4：启动服务
复制`license.dat`到安装目录，启动Replicator服务。
**预期结果**：服务进程启动，日志中无ERROR级别报错。

**验证方法**：
执行`fsrepctl services`或`fsrepctl -service <服务名> status`，应看到`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`。

## 4. 配置步骤

KFS的配置核心在于`flysync.ini`文件，需分别配置源端（Master）和目标端（Slave）信息。

### 4.1 源端捕获配置
配置`[mysql_master]`（或对应源端段），指定`role=master`。
- **关键参数**：
  - `datasource-type`：指定源端类型（如`mysql`, `kingbase`, `oracle`）。
  - `replication-host/port/user/password`：源端数据库连接信息。
  - `property=replicator.filter.replicate.do`：控制同步范围，如`flysync.*`。
  - `enable-heterogeneous-master=true`：开启异构主库支持。

### 4.2 目标端投递配置
配置`[kes_slave]`（或对应目标端段），指定`role=slave`。
- **关键参数**：
  - `master`：指向源端IP。
  - `replication-host/port`：目标端数据库连接信息。
  - `datasource-type`：指定目标端类型。

### 4.3 版本适配性说明
- **Oracle**：需确保源端开启归档模式，配置`datasource-mysql-conf`类似路径指向Oracle客户端配置。
- **MySQL**：需确保`binlog_format=ROW`。
- **KingbaseES**：需配置`datasource-kingbase-conf`指向KingbaseES客户端配置。

⚠️ **警告**：修改配置文件前务必备份。DDL同步配置需谨慎，建议先在测试环境验证表结构变更的兼容性。

**验证方法**：
执行`fspm validate`，若无报错，说明配置语法正确。

## 5. 验证测试

### 5.1 链路连通性测试
启动同步链路后，观察进程状态。
**预期结果**：Extract和Replicat进程状态均为`ONLINE`。

### 5.2 数据一致性验证
在源端插入测试数据，检查目标端是否出现。
**预期结果**：目标端数据行数与源端一致，关键字段值匹配。

### 5.3 实时性测试
在源端执行高频插入，观察目标端延迟。
**预期结果**：延迟在毫秒级，`appliedLatency`指标稳定。

**验证方法**：
使用`fsrepctl wait -state ONLINE -limit 60`等待服务就绪。检查日志`replicator-user.log`中的`appliedLastSeqno`是否增长。

## 6. 常见问题

### Q：Extract 进程启动失败，日志报错“无法连接源库”。
A：检查`flysync.ini`中的`replication-host`、`port`、`user`、`password`是否正确。确认源端数据库服务已启动且网络可达。检查防火墙是否放行相关端口。

### Q：同步过程中出现断点，如何恢复？
A：KFS支持断点续传。重启Replicator服务后，系统会自动从上次提交的位点继续同步。若数据不一致，可使用管控平台的一致性比对功能进行修复。

### Q：异构数据源类型映射错误如何处理？
A：检查`datasource-type`配置是否与源/目标端实际类型一致。检查字段类型映射，特别是日期、大字段类型，需在配置中指定转换规则。

### Q：如何监控同步链路的延迟？
A：通过KFS可视化管控平台监控`appliedLatency`指标。也可通过命令行`fsrepctl status`查看实时延迟数据。

### Q：DDL 语句同步失败常见原因。
A：检查源端DDL语法是否与目标端兼容。确认同步用户具备DDL权限。检查`flysync.ini`中是否启用了DDL同步过滤规则。

## 7. 最佳实践

💡 **建议：高可用部署**
利用KFS支持的多拓扑结构（如单向主备、双活），构建高可用同步链路。配置HA集群时，确保至少2台机器加1个虚拟节点，虚拟节点仅参与仲裁。

💡 **建议：性能优化**
调整批处理大小与并发线程数。对于1C2G环境，增量同步能力约为文档给出的吞吐口径/天；全量搬迁对外口径为文档给出的全量搬迁口径。请勿线性外推性能，具体性能需结合实际测试。

💡 **建议：监控告警**
配置关键指标监控，确保数据流转可统计、状态可监控。重点关注`state`状态及`appliedLatency`，发现`OFFLINE`或`ERROR`及时告警。

**恢复参数默认值**：
- `repl_auto_recovery_max_attempts=30`（示例值，手册中可能为100，请以实际配置为准）
- `repl_auto_recovery_delay_interval=60s`（示例值，手册中可能为10s）
- `repl_auto_recovery_reset_interval=300s`

**端口白名单**：
- 11000/11001：RMI/JMX
- 3112：KUFL
- 8089：管控平台
- 8090：服务中心
- 8091：比对服务

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
