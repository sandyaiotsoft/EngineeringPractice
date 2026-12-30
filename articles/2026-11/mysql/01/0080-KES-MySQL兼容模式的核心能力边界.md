# KES MySQL兼容模式的核心能力边界

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/11b7ee6d-c924-45d1-bf8a-e7c2a6a4a06e.webp)


在将 MySQL 数据库迁移到金仓数据库（KingbaseES）的过程中，明确兼容模式下的能力边界是评估迁移可行性的首要步骤。金仓数据库通过 MySQL 兼容形态，旨在降低应用迁移时的代码修改量。理解“大部分兼容”的具体含义，区分原生支持与通过转换支持的能力，有助于技术团队准确预判迁移工作量。

## 数据类型与操作符的兼容性映射

数据类型是描述数据库系统底层信息资源模式的常用手段。通常，两个数据库系统数据类型的兼容好坏直接影响迁移的难易程度。KingbaseES 对 MySQL 的基本数据类型如数值类型（整型、浮点型、定点数类型）、文本字符串类型（CHAR、VARCHAR、TINYTEXT、MEDIUMTEXT、LONGTEXT）、位类型、日期时间类型（YEAR、TIME、DATE、DATETIME、TIMESTAMP）、枚举类型 ENUM、集合类型 SET、二进制类型（BINARY、VARBINARY、BLOB）、空间类型（GEOMETRY、POINT、LINESTRING、POLYGON）、JSON 类型（JSON 对象、JSON 数组）可以原生支持，或者通过转换进行支持。

支持 MySQL 所有操作符，以及数据类型转换。

具体请参阅 [KingbaseES 与 MySQL 数据类型兼容性说明](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-mysql/)。

## SQL 语法与函数兼容度分析

KingbaseES 支持大部分 MySQL 常用 SQL 语句，这使得将应用从 MySQL 数据库迁移到 KingbaseES 数据库只需做很少的代码修改。KingbaseES 主要兼容如下 MySQL 的 SQL 语句：

- EXCEPT、INTERSECT、UNION 语句
- SELECT ... LIMIT
- SELECT ... INTO
- SELECT ... JOIN
- SELECT ... UNION/INTERSECT/EXCEPT
- 包含等号操作符的子查询
- 包含比较操作符的子查询
- 包含 ANY、IN、SOME 的子查询
- 包含 ALL 的子查询
- 行子查询
- 包含 EXISTS、NOT EXISTS 的子查询
- 包含对外层查询表引用的子查询
- 包含 FROM 子句的子查询
- UPDATE 语句
- VALUES 语句
- WITH AS 语句

具体请参阅 KingbaseES 与 MySQL 的 SQL 语法兼容性说明。

KingbaseES 数据库兼容大部分 MySQL 数据库中支持的内置函数，详细支持信息请参见内置函数（MySQL模式）。具体类别如下：

- 兼容 MySQL 常用的日期时间函数
- 兼容数值函数，如：AWEB、ACOS、CEIL、CEILING 等
- 兼容 BIT_LENGTH、CHAR_LENGTH、CONCAT、FIND_IN_SET、OCTET_LENGTH 等字符函数
- 兼容 AVG、BIT_AND、BIT_OR、GROUP_CONCAT、STDDEV_POP 等聚集函数
- 兼容 CUME_DIST、DENSE_RANK、FIRST_VALUE、LAST_VALUE 等窗口函数
- 兼容 JSON 函数
- 兼容和 base64 的转换函数：to_base64、from_base64 等

具体请参阅 KingbaseES 与 MySQL 常用函数兼容性说明。

## 开发运维工具的替代与对标

在实际应用中，通常客户导出的 DDL 语句和脚本是通过 SQL 交互工具执行的。对标 MySQL，KingbaseES 也提供了如下 SQL 交互工具：

- ksql：命令行的 SQL 交互工具，类似 MySQL 的命令行 mysql。
- Kstudio：图形化的 SQL 交互工具，类似 MySQL 的图形化工具 MySQL Workbench。

通过上述工具，用户可连接数据库服务器，运行数据库实用程序，发送 SQL 语句，运行 SQL 脚本，或运行 KingbaseES 数据库管理命令实施数据库管理等。

## 兼容性评估与迁移自查指南

基于上述能力边界，用户可以使用以下自查方法来判断现有 MySQL 应用迁移至金仓数据库的可行性和所需修改的工作量。

### 1. 数据类型与操作符自查

- **检查点**：扫描应用代码和存储过程，识别使用的数据类型和操作符。
- **验证方法**：确认是否使用了 KingbaseES 原生支持或转换支持的数据类型。检查是否使用了 MySQL 特有的操作符或复杂的类型转换逻辑。
- **预期结果**：大部分标准数据类型和操作符可直接迁移，无需修改。

### 2. SQL 语法与函数自查

- **检查点**：分析应用中的 SQL 语句和内置函数调用。
- **验证方法**：
    - 验证是否使用了兼容的集合操作、LIMIT、INTO、JOIN、子查询、UPDATE、VALUES、WITH AS 等语句。
    - 验证是否使用了兼容的日期时间、数值、字符、聚集、窗口、JSON 及 Base64 转换函数。
- **预期结果**：大部分常用 SQL 语句和内置函数可直接迁移。对于未明确列出的边缘情况，建议先在测试环境进行验证。

### 3. 系统视图与工具链自查

- **检查点**：检查应用是否依赖 MySQL 的系统视图，以及运维团队使用的工具链。
- **验证方法**：
    - KingbaseES 数据库兼容大部分 MySQL 数据库中支持的系统视图，详细支持信息请参见系统视图（MySQL模式）。
    - 确认运维团队是否熟悉 ksql 和 Kstudio 工具。
- **预期结果**：系统视图的兼容有助于应用监控和诊断脚本的平滑迁移。工具链的对标有助于运维团队的快速上手。

### 4. 迁移工作量评估

- **低工作量场景**：应用主要使用标准 SQL 语句、常用内置函数和原生支持的数据类型，且依赖的工具为 ksql 或 Kstudio。
- **中高工作量场景**：应用使用了大量 MySQL 特有语法、复杂存储过程或未明确支持的边缘数据类型。此时需要进行代码适配和测试验证。

通过上述自查，用户可以更准确地评估迁移风险和工作量，制定合理的迁移计划。

---

[本组目录](./README.md) · [MySQL 兼容与迁移](../README.md) · [金仓数据库工程实践](../../../../README.md)
