# 基于Kingbase FlySync的MySQL分库分表CDC实时入仓架构设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/015078ac-8eea-45c9-bc4d-5bd9c0424719.webp)


面对核心交易系统从单体数据库向分布式架构演进，以及数据仓库对T+0实时性要求的急剧提升，传统批量ETL已无法支撑业务决策的敏捷性。当源端数据库经历分库分表后，数据分散在多个逻辑或物理节点，如何在不侵入业务代码的前提下，实现高并发写入下的低延迟数据同步至目标数仓，成为架构设计的核心挑战。

[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）在此场景下提供了基于CDC（Change Data Capture）的实时同步方案。KFS并非简单的数据搬运工具，而是通过伪装成MySQL从机，直接解析主库Binlog日志，将写操作事件封装为标准数据流，经由KUFL（Kingbase Unified File Layer）高效传输至目标端。这种设计避免了业务库的额外负载，同时保证了数据的实时性。

KFS通过“解析-存储-传输-入库”的四阶段流水线架构，实现了源端到目标端的解耦，其中断点续传机制确保了在网络抖动或服务重启后的数据不丢失。

### 架构全景：从Binlog到数仓的数据流

在设计MySQL分库分表场景的实时入仓架构时，首先需要构建清晰的数据流动画面。KFS的源端连接器（Extractor）扮演“观察者”角色，它通过配置`replication-user`和`replication-password`获取MySQL的只读权限，模拟从库行为拉取Binlog。

在分库分表场景下，多个MySQL实例可能分布在不同的服务器节点。KFS支持配置`members`参数来指定集群中各节点的IP地址，并通过`master`参数指向主节点。对于每个同步任务，KFS通过`property=replicator.extractor.dbms.serverId`配置唯一的Server ID，必须确保源端MySQL与KFS节点的Server ID不重复，这是避免主从冲突的关键前提。

数据流经过`binlog-to-q`阶段进行事件解析，提取出INSERT、UPDATE、DELETE等DML操作。随后进入`q-to-kufl`阶段，KFS将解析后的数据持久化到本地队列，并更新断点信息。这一设计使得即使目标端暂时不可用，源端数据也不会丢失，体现了高容错与最终一致性的设计哲学。

### 分库分表与实时入仓的关键决策

在MySQL分库分表环境中，数据一致性是核心关注点。传统方案往往需要在业务层埋点或引入复杂的双写逻辑，这不仅增加开发成本，还容易引入Bug。KFS的选择理由在于其“旁路监听”机制：它不修改源库的任何配置（除开启Binlog外），直接通过Binlog捕获变更。

KFS支持通过`property=replicator.filter.replicate.do`参数精细指定同步范围，例如`flysync.*`，从而在分库分表架构中灵活过滤特定库或表的变更，避免全量同步带来的资源浪费。

针对实时入仓，KFS的目标端连接器（Replicator）负责将KUFL中的数据流解析并写入目标数据库。在入仓过程中，DDL（数据定义语言）同步同样重要。KFS支持DDL自动注册，确保目标端数仓的表结构变更与源端保持一致。对于SQL Server等其他源端，KFS甚至支持CDC的自动注册及文件组配置，展现了其异构兼容的广度。

### 实施路线与配置要点

实施分为三个阶段：准备、同步、验证。

**第一阶段：环境准备与连通性测试**
在此阶段，需配置`datasource-type`为MySQL，指定`datasource-mysql-conf`指向MySQL的my.conf文件。
注意：MySQL的`log-bin`参数若设置为非标准前缀（如`on`而非`mysql-bin`），KFS默认以`mysql-bin`为前缀查找会导致报错。实施前务必检查源库Binlog文件名前缀，必要时调整KFS配置或源库参数。同时，启用`enable-heterogeneous-master=true`以避免字符串解析乱码。

**第二阶段：增量同步配置与调优**
配置`replicator.filter.dbselector.db`指定目标库名。对于大事务场景，调整`transaction_frag_size`（如设为1000000）以优化内存使用。
注意：网络超时是导致同步中断的常见原因。若查询表结构超时，KFS会回滚至上一断点并重试。建议配置`repl_auto_recovery_max_attempts`，若设为0则关闭自动重试，便于排查错误日志。对于分库分表场景，需确保每个分片实例的同步任务独立且Server ID唯一。

**第三阶段：实时入仓验证与监控**
验证目标端数据是否与源端实时一致。KFS支持断点续传，若同步中断，重启服务后可从断点继续，无需全量重跑。
注意：管控台目前暂不开放MySQL源端的详细解析视图，需通过服务端日志监控同步状态。性能方面，KFS在1C2G环境下日均处理50G增量数据，全量搬迁能力为200G/小时，实际性能需根据现场硬件资源进行评估，不可直接线性外推。

### 架构优势总结

KFS的设计使得复杂环境下的数据同步变得简单。其KUFL中间层屏蔽了不同数据库协议的差异，使得从MySQL分库分表集群到目标数仓的同步链路标准化。通过参数化配置，如`kufl-port`（默认3112）和`rmi-port`（默认11000），管理员可灵活调整网络拓扑。

KFS的断点续传与重试机制，结合Binlog解析的精确性，确保了在分库分表高并发写入场景下，入仓数据的最终一致性，为实时决策提供了可靠的数据底座。

### FAQ

### Q：KFS是否支持MySQL分库分表场景下的实时同步？
A：支持。KFS支持MySQL集群作为源端，通过配置`members`参数指定各分片节点IP，并通过独立的Server ID和Binlog解析实现对各分库分表实例的实时增量同步。

### Q：如何解决MySQL Binlog文件前缀非标准导致的同步失败？
A：KFS默认查找`mysql-bin`前缀的Binlog文件。若源库`log-bin`配置为非标准前缀（如`on`），会导致KFS无法找到文件报错。需确认源库Binlog命名规范，或在KFS配置中调整相关路径参数以匹配实际前缀。

### Q：KFS在数据同步中断后如何保证数据不丢失？
A：KFS采用断点续传机制。在`q-to-kufl`阶段，KFS会将已处理的数据位置和断点信息持久化存储。当服务恢复或网络重连后，KFS会从最后一个确认的断点继续拉取Binlog，确保数据不重不丢。

### Q：KFS如何处理MySQL与目标库之间的字符集差异导致的乱码？
A：KFS提供了`enable-heterogeneous-master=true`配置项，用于启用异构主库的兼容性处理，有效避免在解析MySQL字符串时出现乱码问题，确保数据在传输过程中的完整性。

### Q：KFS的实时同步性能指标是多少？
A：KFS的同步性能依赖于部署环境的硬件配置。在标准的1C2G测试环境中，增量同步能力约为每天50GB；全量搬迁能力约为200GB/小时。实际性能需根据现场硬件资源进行评估，不可直接线性外推。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
