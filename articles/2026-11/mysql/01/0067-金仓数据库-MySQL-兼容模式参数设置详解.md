# 金仓数据库 MySQL 兼容模式参数设置详解

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8f602ed1-3f9d-446c-b40a-387380746951.webp)


你有没有遇到过这样的场景：迁移数据库时，原本在 MySQL 里跑得飞快的 SQL 语句，换到新的数据库环境后突然报错，或者查出来的结果和预期不一样？特别是当涉及到字符串截取、分组查询或者日期处理时，那种“明明语法没错，为什么结果不对”的困惑，往往是数据库底层实现细节差异造成的。

很多开发者在跨数据库迁移或双写架构中，常因忽略 SQL 标准的细微差异而踩坑。例如，同样是 `SUBSTRING` 函数，MySQL 允许传入负数位置或小数，而遵循标准 SQL 的数据库可能直接报错。这种看似微小的行为差异，如果不在参数层面进行精准对齐，就会导致应用层逻辑混乱，甚至引发数据不一致。

今天，我们就深入聊聊金仓数据库在 MySQL 兼容模式下的参数设置，看看如何通过精细化的配置，让数据库“听懂”你的 MySQL 方言。

## 字符串与数值处理的“方言”对齐

在数据库迁移或兼容场景中，函数行为的差异是最常见的痛点。以字符串处理为例，MySQL 的 `SUBSTRING` 函数非常灵活，它允许位置参数为负数（表示从字符串末尾开始截取）或者小数（表示向下取整）。然而，严格遵循 SQL 标准的数据库通常不支持负数位置，或者对小数位置的处理方式不同。

如果你在金仓数据库中直接运行 MySQL 风格的截取代码，可能会遇到截断位置计算错误的情况。为了解决这个问题，金仓数据库提供了 `mysqlsubstringcompatible` 参数。

**这个参数的作用是什么？**

它就像一个“翻译官”。当设置为 `on` 时，金仓数据库会模拟 MySQL 的行为规则，处理 `SUBSTRING` 函数中的负数位置和小数位置。例如，`SUBSTRING('Hello', -3, 2)` 在 MySQL 中会截取最后两个字符，而在默认模式下可能报错。开启该参数后，金仓数据库就能给出与 MySQL 一致的结果。

**默认状态与设置方法**

需要注意的是，`mysqlsubstringcompatible` 参数默认是关闭的（`off`）。这是出于对 SQL 标准兼容性的考虑。如果你正在迁移 MySQL 应用，需要在 `kingbase.conf` 配置文件中将其显式设置为 `on`。

```sql
-- 在 kingbase.conf 中配置
mysqlsubstringcompatible = on
```

除了字符串函数，数值函数也是重灾区。金仓数据库在 MySQL 兼容模式下，原生支持 MySQL 常用的数值函数，如 `ACOS`、`CEIL`、`CEILING` 等。这些函数在金仓数据库内核中已经过专门适配，确保在 MySQL 兼容模式下行为一致。

**为什么需要关注这些细节？**

因为应用代码中的逻辑往往依赖于这些函数的特定返回值。如果底层数据库行为不一致，可能导致排序错误、分页异常或计算结果偏差。通过参数调整，你可以在不修改代码的前提下，实现平滑兼容。

## 分组查询与 SQL 语法的宽松度

如果说函数差异是“点”的问题，那么 SQL 语法的宽松度则是“面”的挑战。其中，`GROUP BY` 子句的处理差异最为典型。

在 MySQL 中，有一个著名的“宽松”特性：允许 `SELECT` 列表中的非聚合列不出现在 `GROUP BY` 子句中。这违反了 SQL 标准，但在 MySQL 中是合法的，且常被开发者使用。相比之下，金仓数据库默认遵循 SQL 标准，要求 `GROUP BY` 必须包含所有非聚合列。

**这会导致什么问题？**

当你将 MySQL 的 SQL 脚本直接导入金仓数据库时，如果脚本中使用了这种“宽松”写法，默认情况下会报错。例如：

```sql
-- MySQL 中合法的写法
SELECT dept_name, AVG(salary), city FROM employees GROUP BY dept_name;
```

在默认遵循标准的金仓数据库中，`city` 列不在 `GROUP BY` 中且非聚合，会触发错误。

**如何通过参数解决？**

金仓数据库通过 `sql_mode` 参数中的 `ONLY_FULL_GROUP_BY` 选项来控制这一行为。

- **当 `ONLY_FULL_GROUP_BY` 包含在 `sql_mode` 中时**：金仓数据库强制要求 `GROUP BY` 包含所有非聚合列，行为严格遵循 SQL 标准。
- **当 `ONLY_FULL_GROUP_BY` 不包含在 `sql_mode` 中时**：金仓数据库会模仿 MySQL 的宽松语法，允许非聚合列出现在 `SELECT` 中而不出现在 `GROUP BY` 中。

**设置建议**

如果你希望金仓数据库完全兼容 MySQL 的 `GROUP BY` 行为，需要在 `kingbase.conf` 中调整 `sql_mode`。

```sql
-- 在 kingbase.conf 中配置，移除 ONLY_FULL_GROUP_BY
sql_mode = 'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION'
```

通过这种方式，你可以在语法层面实现与 MySQL 的高度兼容，减少应用层的适配成本。

## 高级 SQL 特性与集合操作

除了基础函数和分组语法，MySQL 中的高级 SQL 特性也是兼容性的重点。金仓数据库在 MySQL 兼容模式下，支持大部分 MySQL 常用的 SQL 语句，包括集合操作、子查询、更新语句等。

**集合操作符支持**

MySQL 支持 `UNION`、`INTERSECT`、`EXCEPT` 等集合操作符。金仓数据库在 MySQL 兼容模式下，完全支持这些操作符，确保复杂查询的逻辑一致性。

**子查询与 JOIN**

金仓数据库支持 MySQL 风格的子查询，包括包含等号操作符、比较操作符、`ANY`、`IN`、`SOME`、`ALL` 等子查询。同时，`JOIN` 子句、`UPDATE` 语句、`VALUES` 语句以及 `WITH AS`（CTE）语法均得到原生支持。

**LIMIT 与 INTO 子句**

MySQL 特有的 `LIMIT` 子句和 `SELECT ... INTO` 语句也是兼容重点。金仓数据库在 MySQL 兼容模式下，原生支持 `LIMIT` 子句，确保分页查询行为一致。同时，`SELECT ... INTO` 语句也得到支持，便于将查询结果存入变量或临时表。

**为什么这些细节很重要？**

因为这些特性往往用于复杂的业务逻辑中。如果支持不完整，可能导致应用功能失效或性能下降。金仓数据库通过内核级的适配，确保这些特性在 MySQL 兼容模式下行为一致。

## 实践中的参数管理与工具链

在实际项目中，参数管理往往比参数设置本身更复杂。金仓数据库提供了完善的工具链，帮助开发者高效管理兼容模式参数。

**ksql 工具支持**

金仓数据库提供了 `ksql` 命令行工具，类似 MySQL 的 `mysql` 命令行工具。通过 `ksql`，你可以方便地连接数据库，执行 SQL 脚本，管理参数配置。

```bash
# 使用 ksql 连接数据库并执行脚本
ksql -U username -d database_name -h host_name -p port_number -f script.sql
```

**参数动态调整**

金仓数据库支持通过 `ALTER SYSTEM` 或 `SET` 命令动态调整参数，无需重启数据库。这对于生产环境的调试非常有用。

```sql
-- 动态调整参数
SET mysqlsubstringcompatible = on;
SET sql_mode = 'STRICT_TRANS_TABLES';
```

**配置文件管理**

所有参数配置最终都体现在 `kingbase.conf` 文件中。建议在生产环境中，将参数配置纳入版本控制，确保环境一致性。

## 结语

金仓数据库的 MySQL 兼容模式参数设置，核心在于通过精细化的配置，弥合 SQL 标准与方言差异。从 `mysqlsubstringcompatible` 到 `sql_mode`，每一个参数背后都是对业务场景的深度理解。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [MySQL 兼容与迁移](../README.md) · [金仓数据库工程实践](../../../../README.md)
