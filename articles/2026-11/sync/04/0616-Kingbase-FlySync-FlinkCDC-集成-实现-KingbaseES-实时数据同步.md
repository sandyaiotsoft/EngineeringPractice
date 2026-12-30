# Kingbase FlySync FlinkCDC 集成：实现 KingbaseES 实时数据同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e9202853-3271-4d88-a6fb-eb0de0a12b81.webp)


在构建现代实时数据架构时，如何将核心业务数据库的变更数据实时捕获并同步至分析型系统，是技术团队面临的关键挑战。**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 提供了与 Apache Flink CDC（Change Data Capture）的原生集成能力，通过专用的连接器插件，实现了 KingbaseES 数据库数据的高效捕获与同步。

### 什么是 KFS FlinkCDC 集成？

Flink CDC 是一种基于变更数据捕获技术的流式数据采集框架，能够实时识别数据库中的新增、修改和删除操作。**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 通过提供原生连接器插件（如 `flink-sql-connector-kingbase-cdc`），使得 Flink 能够直接连接 KingbaseES 数据库，无需依赖底层复杂的日志解析插件（如 wal2json 等 PG 插件）。

这种集成方式将 KingbaseES 作为数据源或目标端，无缝接入到客户已有的 Flink CDC 数据同步平台中。它允许企业利用现有的 Flink 基础设施，快速扩展对 KingbaseES 的支持，实现跨数据库类型的统一数据治理和实时数据流转。

### 核心优势与价值

#### 1. 统一运维与标准化接入
对于已经建立基于 Flink CDC 的数据同步平台的企业，引入 KingbaseES 时往往面临架构碎片化的问题。KFS 提供的原生连接器遵循 Flink 标准 API，使得配置过程更加规范化。运维团队只需关注 Flink 任务的状态，无需深入探究 KingbaseES 底层的日志机制，从而降低了运维复杂度。

#### 2. 降低迁移与扩展成本
KFS 具备将新增的 KingbaseES 数据库接入到客户已有 Flink CDC 数据同步平台的能力。这意味着企业无需为新的 KingbaseES 实例重新搭建独立的同步链路，极大地降低了架构迁移和扩展的成本。通过统一的入口，企业可以实现对多源数据（包括 MySQL、Oracle 及 KingbaseES）的统一监控和分析。

#### 3. 实时性与数据一致性
基于 CDC 技术，KFS 能够捕获 KingbaseES 中每一行的细微变化，确保下游分析系统看到的是最新的数据状态。这种实时同步机制对于需要高时效性的业务场景（如实时报表、风控决策）至关重要。

### 典型应用场景

*   **新库快速接入**：当企业新增 KingbaseES 数据库实例时，DBA 只需在 Flink 中配置 KFS 提供的连接器，指定源库连接信息和同步策略，即可快速将该库的数据纳入现有的监控和分析体系。
*   **异构数据汇聚**：在混合数据库环境中，KFS 支持将 KingbaseES 与其他数据库（如 MySQL、Oracle）的变动统一汇聚到 Flink 中，进行实时计算或入仓，消除数据孤岛。
*   **高可用与容灾**：在容灾场景中，KFS 通过 Flink CDC 机制，可以将 KingbaseES 中的数据实时同步到备库或分析库。结合 Flink 的状态管理能力，即使主库发生短暂故障，数据流也能保持连续，保障数据不丢失。

### 技术实现要点

Kingbase FlySync 是面向异构数据源的实时数据同步软件/数据集成平台，独立于数据库运行、不承载业务数据存储与查询，与 KingbaseES 互补。在实际部署中，开发者需要在 Flink 环境中引入 `flink-sql-connector-kingbase-cdc` 插件。该插件作为适配器，将 Flink 的标准 SQL 请求转化为 KingbaseES 能理解的查询或日志读取操作。

**请注意，KFS 本身不是数据库，而是一个数据同步工具。** 它与 KingbaseES 数据库是两个独立的产品。KFS 负责“搬运”和“转换”数据，而 KingbaseES 负责“存储”数据。这种解耦设计使得架构更加灵活，便于技术管理者利用团队现有的 Flink 技能栈，快速扩展对新数据库类型的支持。

### 性能与兼容性说明

关于 Flink CDC 的具体版本兼容性（如 Flink 不同版本与连接器插件的匹配），以及具体的集成配置参数，建议参考最新的产品技术资料或联系技术支持团队获取准确信息。不同版本的 Flink 可能需要不同版本的连接器插件，以确保 API 的兼容性。

在性能方面，KFS 的同步能力受硬件配置和网络环境影响。例如，在特定资源限制下（如 1C2G 环境），其增量同步能力约为 50G/天，但这并非全量搬迁的指标，也不代表所有环境下的性能上限。全量搬迁的性能表现通常取决于具体的硬件配置和网络带宽。

### FAQ

**Q：KFS 集成 Flink CDC 后，是否支持 KingbaseES 到 KingbaseES 的同步？**
A：是的。KFS 支持将 KingbaseES 作为源端或目标端。通过 Flink CDC，可以实现 KingbaseES 与其他数据库（如 MySQL、Oracle）之间的单向数据同步，也可以实现 KingbaseES 到 KingbaseES 的实时同步。

**Q：集成 KFS 后，是否需要修改 KingbaseES 的配置文件？**
A：通常不需要修改 KingbaseES 的核心配置文件。KFS 通过标准的 JDBC 或专用协议与数据库交互，或者通过读取标准的日志流（取决于具体部署模式），尽量保持对源数据库的无侵入性。具体连接方式请参考官方文档中的连接器配置指南。

**Q：KFS Flink CDC 集成是否支持历史数据的全量同步？**
A：支持。Flink CDC 通常具备全量+增量同步的能力。KFS 的连接器可以配置为在首次同步时进行全量数据读取，随后切换为增量捕获模式。这确保了新接入的系统能够快速获取历史数据，并实时跟进后续变化。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
