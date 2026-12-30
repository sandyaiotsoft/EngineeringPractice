# 国产数据库适配 Activiti，国产替代方案来了

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b1645f4c-dbba-4d2e-b816-8d7ffa520909.webp)


在过去十年里，工作流引擎与关系型数据库的绑定通常被视为一种“既定事实”，而非技术约束。Activiti 作为全球领先的 BPMN 2.0 流程引擎，其核心设计深深植根于对标准 SQL 的支持以及特定的数据库方言识别机制中。然而，随着信创战略从边缘业务向核心生产系统深入，许多技术决策者面临着一个棘手的现实：当试图将承载关键业务流程的 Activiti 迁移至国产数据库时，往往会遭遇底层驱动识别失败、方言不匹配以及自动建表逻辑冲突等“隐形墙”。

这并非简单的驱动替换问题，而是涉及数据库方言映射、Schema 管理策略以及应用层适配的深层架构博弈。你需要的不只是一个能跑通的数据库驱动，而是一套能够平滑承接工作流引擎复杂事务语义、确保流程状态一致性的完整技术路径。

## 从“不支持”到“深度兼容”：破解方言识别的死结

Activiti 引擎在启动初始化时，会通过 JDBC 连接获取数据库的产品名称（Database Product Name），以此推断当前的数据库方言（Dialect），从而生成特定的 SQL 语句（如分页、序列生成、大小写敏感处理等）。

当这一机制遇到未在白名单中的数据库产品时，引擎会抛出 `couldn't deduct database type from database product name` 异常。这本质上是因为 Activiti 的代码逻辑中，硬编码了对 MySQL、Oracle、PostgreSQL、SQL Server 等主流商业或开源数据库的识别逻辑，而对于新兴的国产数据库，由于其产品名称标识与内置字典不匹配，导致引擎无法加载对应的方言处理器。

在国内数据库领域，电科金仓（原人大金仓）在 KingbaseES V9 及后续版本中，通过兼容 PostgreSQL 生态与语法，为这一问题提供了优雅的解法。KingbaseES 在底层协议和驱动标识上，保持了与 PostgreSQL 的高度一致性。

**方案一：配置映射（推荐）**

这是最轻量级且风险最低的适配方式。你只需要在 Activiti 的配置文件中，显式指定 `databaseType` 为 `postgres`。

```xml
<bean id="processEngineConfiguration" class="org.activiti.engine.impl.cfg.StandaloneProcessEngineConfiguration">
    <property name="jdbcDriver" value="com.kingbase8.Driver"></property>
    <property name="jdbcUrl" value="${db.url}"></property>
    <property name="jdbcUsername" value="${db.username}"></property>
    <property name="jdbcPassword" value="${db.password}"></property>

    <property name="databaseSchemaUpdate" value="true"></property>

    <property name="databaseType" value="postgres"></property>
</bean>
```

这种方式的原理是告诉 Activiti 引擎：“不要尝试猜我是谁，我遵循 PostgreSQL 的 SQL 方言标准。”由于 KingbaseES 与 PostgreSQL 在 SQL 语法、数据类型映射以及事务隔离级别上的高度相似性，这种映射通常能覆盖 90% 以上的标准 BPMN 流程执行需求。

**方案二：驱动参数伪装**

在 Spring Boot 等现代框架中，由于 `activiti-spring-boot-starter-basic` 默认未暴露 `databaseType` 配置项，你可能需要通过扩展配置类或修改驱动连接参数来实现。

例如，在 `application.properties` 或 `application.yml` 中，通过 JDBC URL 参数或驱动属性指定 `productName=PostgreSQL`：

```properties
spring.datasource.url=jdbc:kingbase8://DB_HOST:54321/TEST?productName=PostgreSQL
```

或者，通过自定义 `ActivitiConfig.java` 扩展数据源属性，强制注入方言识别逻辑。这种方式适用于无法修改核心 XML 配置或需要动态切换方言的场景。

## 自动建表与大小写敏感的“陷阱”

在解决方言识别问题后，许多团队会进入第二阶段挑战：表结构管理。Activiti 默认配置 `databaseSchemaUpdate=true`，意味着引擎会在启动时检查并自动创建或更新流程引擎所需的 20+ 张核心表（如 `ACT_RE_DEPLOYMENT`, `ACT_RU_TASK` 等）。

这里隐藏着一个经典的兼容性陷阱：**大小写敏感性问题**。

PostgreSQL 默认将未加双引号的标识符（表名、列名）转换为小写。而 KingbaseES 在某些版本或兼容模式下，默认行为可能偏向于保持标识符的大小写敏感性，或者默认采用大写规范（特别是在 Oracle 兼容模式下）。

当你首次启动 Activiti 时，引擎可能成功创建了名为 `act_ru_task` 的表。但在第二次启动时，如果引擎内部逻辑期望查找 `ACT_RU_TASK`（大写），而数据库中实际存在的是 `act_ru_task`（小写），或者反之，就会抛出 `Table already exists` 或 `Table not found` 异常。

**解决方案：状态机切换**

在确认流程引擎成功完成首次初始化并创建所有必要表后，必须将 `databaseSchemaUpdate` 的值从 `true` 修改为 `none`。

```xml
<property name="databaseSchemaUpdate" value="none"></property>
```

这一配置的含义是：“生产环境中，禁止引擎自动修改表结构。”这是企业级应用的最佳实践。不仅是为了避免大小写冲突，更是为了防止非预期的 Schema 变更导致的数据不一致。在 KingbaseES 环境中，建议结合金仓数据库的 `sys_` 系统前缀规范，仔细核对表结构的元数据定义，确保应用层与数据库层的元数据视图保持一致。

## 版本兼容性与 Jar 包替换的权衡

除了配置适配，你还需要考虑 Activiti 引擎 Jar 包与数据库驱动的兼容性矩阵。

根据电科金仓的技术实践与兼容性测试数据，针对 KingbaseES 的适配，业界通常有两种路径：

1.  **配置映射路径（通用性强）**：通过配置 `databaseType=postgres`，适用于大多数 Activiti 版本。这种方式不修改核心 Jar 包，升级灵活，但需人工干预配置。
2.  **Jar 包替换路径（集成度高）**：部分第三方适配包或特定版本的 `activiti-engine.jar` 已经内置了对 KingbaseES 的方言支持。

然而，替换 Jar 包存在显著风险：不同版本的 Activiti 引擎内部 SQL 生成逻辑存在差异，且 Jar 包替换往往涉及依赖冲突。因此，**在大多数企业级迁移场景中，推荐使用配置映射方式**，因为它将兼容性逻辑从二进制代码中剥离，转化为可配置的策略，更易于维护和审计。

## 高可用与事务一致性：生产环境的基石

适配成功只是第一步。在工作流引擎中，流程实例的状态变更（如任务分配、节点流转）通常涉及多表更新，且必须在同一事务中完成。如果数据库出现主备切换或网络分区，如何保证流程状态的最终一致性？

在金仓数据库的架构设计中，**主备集群 + 自动故障切换**机制为这类场景提供了坚实保障。

KingbaseES 具备高可用能力，确保了在底层数据库发生故障时，流程引擎的应用层无需感知数据库底层的切换过程。配合读写分离集群（KES RWC），你可以将流程引擎的“写”操作指向主库，将流程统计、历史报表查询等“读”操作指向从库，从而在不影响流程执行实时性的前提下，提升系统整体吞吐量。

对于分布式部署的场景，KingbaseES RAC 或分布式集群方案能够支撑高并发下的流程实例创建与状态更新，确保在微服务架构中，不同服务实例对同一流程实例的并发操作能够通过分布式事务或最终一致性机制得到妥善处理。

## 前瞻性建议：从“适配”走向“原生融合”

作为技术决策者，你应当意识到，适配 Activiti 只是国产化替代的缩影。未来的工作流引擎与数据库的关系，将从“通过 JDBC 驱动桥接”走向“原生能力融合”。

金仓数据库在 KingbaseES V9 中引入的**五模融合能力**（关系、向量、文档、时序、空间），虽然目前不直接改变 Activiti 的 SQL 生成逻辑，但为未来工作流引擎扩展提供了无限可能。例如：

*   **向量数据模型**：未来，工作流引擎可能不再仅仅基于静态规则流转，而是结合 AI 语义分析，根据历史流程数据的向量相似度，智能推荐下一节点的处理人。KingbaseES 内置的向量类型与索引（HNSW/IVFFlat）可直接存储和检索这些流程特征数据，无需引入外部向量数据库。
*   **文档数据模型**：对于非结构化的流程附件、表单数据，KingbaseES 的文档数据模型（JSONB 扩展）提供了比传统关系表更灵活的存储方式，与流程引擎的业务数据模型无缝对接。

这意味着，你在评估数据库时，不应仅关注“能否跑通 Activiti”，而应评估该数据库是否具备支撑未来智能流程、复杂业务数据模型演进的底层能力。

## 实践启示：构建稳健的迁移评估框架

基于上述分析，建议你在推进国产数据库适配 Activiti 时，遵循以下评估框架：

1.  **方言兼容性验证**：不要仅依赖驱动加载成功。必须部署一套完整的测试流程，覆盖启动建表、流程发起、任务流转、历史查询、回滚等全生命周期操作，确认 `databaseType=postgres` 映射下的 SQL 生成逻辑完全符合预期。
2.  **Schema 管理策略固化**：在生产环境部署前，强制将 `databaseSchemaUpdate` 设置为 `none`，并通过版本控制工具（如 Flyway 或 Liquibase）管理流程引擎的表结构变更，实现数据库 Schema 的独立版本化管理。
3.  **高可用架构预演**：在测试环境中模拟数据库主备切换、网络抖动等故障场景，验证 Activiti 应用层的事务回滚机制与重试策略是否能与金仓数据库的高可用机制协同工作。
4.  **长期技术债评估**：关注数据库对多模数据的支持能力，评估其是否能降低未来引入额外数据组件（如向量库、文档库）的架构复杂度，从而降低长期的 TCO（总拥有成本）。

国产数据库适配 Activiti，表面看是一个驱动配置问题，实则是检验数据库方言兼容性、事务一致性以及架构扩展性的试金石。通过正确的配置策略和对底层原理的深入理解，你可以将这一挑战转化为构建更稳健、更具前瞻性的企业级流程平台的契机。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [异构数据库迁移与适配](../README.md) · [金仓数据库工程实践](../../../../README.md)
