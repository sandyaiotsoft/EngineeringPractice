# 金仓数据库 ROWNUM 伪列：让分页查询更简单

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否曾为了在屏幕上展示“第1页到第10页”的数据，而在应用代码里反复计算偏移量？

或者，当业务需要从排序后的结果集中精准截取“前N条”记录时，面对复杂的子查询和嵌套逻辑感到头疼？

在数据库开发的日常场景中，分页查询是最基础也最高频的操作之一。传统的分页方式往往需要开发者在 SQL 语句中手动编写 `LIMIT`、`OFFSET` 或者复杂的窗口函数，这不仅增加了代码的复杂度，还容易在逻辑判断上出现细微的偏差。

对于许多从 Oracle 迁移至金仓数据库的企业应用而言，这种“代码适配”的痛苦尤为明显。开发者需要花费大量时间去理解不同数据库在分页逻辑上的差异，甚至要为了兼容不同数据库而编写多套 SQL 逻辑。

电科金仓（原人大金仓）KingbaseES V9 深谙此道。通过提供高度兼容且直观的 `ROWNUM` 伪列，金仓数据库将分页查询的复杂度从“应用层”下沉到了“数据库层”，让开发者只需关注业务逻辑本身，而非分页的繁琐实现。

## 痛点：分页查询背后的代码负担

想象一下，你正在开发一个学生成绩管理系统。

需求很简单：找出“物理系”成绩最高的前4名学生名单。

如果使用传统的非 `ROWNUM` 方式，或者在不支持原生 `ROWNUM` 的数据库中，你通常需要这样写 SQL：

```sql
SELECT name, grade
FROM (
    SELECT name, grade,
           ROW_NUMBER() OVER (PARTITION BY department ORDER BY grade DESC) as rn
    FROM student
) t
WHERE rn <= 4;
```

这段代码逻辑清晰，但略显冗长。

更糟糕的是，如果你需要处理“跳过前10条，取接下来10条”这种典型的分页场景，SQL 会变得更加晦涩难懂。

```sql
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (ORDER BY id) as rn
    FROM orders
) t
WHERE rn > 10 AND rn <= 20;
```

对于不熟悉窗口函数或复杂子查询嵌套的开发者来说，这不仅是记忆负担，更是维护负担。

一旦数据量变大，或者排序字段发生变化，这种基于行号计算的逻辑极易出错。

此外，对于从 Oracle 迁移过来的系统，`ROWNUM` 是它们最熟悉的“老朋友”。

突然换到一个不支持原生 `ROWNUM` 的环境，开发者必须重写所有涉及分页、Top-N 查询的代码。

这种“重复造轮子”的过程，不仅浪费开发资源，还引入了潜在的兼容性风险。

## 创新：KingbaseES 的 ROWNUM 原生支持

金仓数据库 KingbaseES 在兼容 Oracle 生态方面做出了巨大努力，其中 `ROWNUM` 伪列的支持就是一个典型的技术亮点。

在 KingbaseES V9 中，`ROWNUM` 不仅仅是一个简单的符号，它是一个行为与普通列相似，但值不与表存储在一起的“伪列”。

这意味着，你可以像查询普通字段一样查询 `ROWNUM`，但不能修改它。

### 它是如何工作的？

当你执行一个查询时，KingbaseES 会按照记录被选取或连接产生的顺序，自动为每一条记录分配一个数值。

第一条被选择的记录，`ROWNUM` 为 1；第二条为 2，以此类推。

这种机制允许你使用极其简洁的 SQL 语法来实现分页和限制记录数量。

**注意：KingbaseES 的 `ROWNUM` 是在排序前分配的，与 Oracle “先排序后分配序号”的语义不同。** 若需实现“先排序后取前N条”的效果，必须使用嵌套子查询，确保内层完成排序，外层应用 `ROWNUM` 进行截断。

例如，获取物理系成绩最高的前4名学生：

```sql
SELECT * FROM (
    SELECT name, grade
    FROM (
        SELECT name, grade
        FROM student
        WHERE department = 'physics'
        ORDER BY grade DESC
    ) inner_q
) outer_q
WHERE ROWNUM <= 4;
```

注意这里的关键点：`ORDER BY` 在**最内层**子查询中执行，而 `ROWNUM` 的判断放在**外层**。

这是 `ROWNUM` 的工作机制决定的：它是在记录被提取时立即分配序号的。

如果在外层直接对 `ROWNUM > 4` 进行判断，你会发现永远查不到数据。

由于 `ROWNUM` 是按需分配的，只有当记录满足 `ROWNUM=1` 时才会被分配序号并返回。如果条件是 `ROWNUM > 4`，第一条记录尝试分配 `ROWNUM=1` 时不满足 `>4`，故不被返回，后续序号也无法生成。

这种设计虽然需要开发者理解其顺序逻辑，但一旦掌握，它提供了比窗口函数更轻量、更简洁的分页体验。

### 为什么这很重要？

1. **语法兼容性**：对于仅使用 `ROWNUM` 限制物理行数（不涉及排序后截取）的场景，代码兼容；若涉及排序后截取，需调整 SQL 结构以符合 KingbaseES 的 `ROWNUM` 分配机制。
2. **代码简洁**：无需嵌套子查询和复杂的窗口定义，SQL 更易于阅读和维护。
3. **性能考量**：`ROWNUM` 在只需要简单限制行数时，计算开销通常较小，但具体性能表现需结合具体执行计划和数据量评估。

## 体验对比：从前到后的变化

为了让你更直观地感受 `ROWNUM` 带来的体验提升，我们对比两种开发场景。

### 场景一：获取最新发布的10条公告

**不使用 ROWNUM（传统方式）：**

你需要使用 `LIMIT` 和 `OFFSET`，或者 `TOP` 语法（取决于具体方言），如果数据库标准不统一，还需要用 `FETCH FIRST`。

```sql
SELECT * FROM announcements
ORDER BY publish_time DESC
FETCH FIRST 10 ROWS ONLY;
```
*注：虽然标准 SQL 支持 FETCH FIRST，但在某些老旧或特定方言数据库中，语法可能不支持或性能不佳。*

**使用 ROWNUM（金仓方式）：**

```sql
SELECT * FROM (
    SELECT * FROM announcements
    ORDER BY publish_time DESC
)
WHERE ROWNUM <= 10;
```

*注意：上述写法在 KingbaseES 中获取的是“物理读取顺序”的前10条，而非“排序后”的前10条。若要获取排序后的前10条，需采用嵌套子查询：*

```sql
SELECT * FROM (
    SELECT * FROM (
        SELECT * FROM announcements
        ORDER BY publish_time DESC
    ) inner_q
) outer_q
WHERE ROWNUM <= 10;
```

如果你的应用需要同时兼容 Oracle 和 KingbaseES，使用 `ROWNUM` 可以让你编写一套代码，双库通用（需注意语义差异）。

### 场景二：分页显示用户列表

假设每页显示 20 条，当前是第 3 页。

**不使用 ROWNUM：**

你需要计算 `OFFSET`。第3页的偏移量是 `(3-1) * 20 = 40`。

```sql
SELECT * FROM users
ORDER BY user_id
LIMIT 20 OFFSET 40;
```

这在大多数数据库中可行，但如果你需要动态生成 SQL 字符串，拼接 `OFFSET` 变量时容易出错。

**使用 ROWNUM：**

```sql
SELECT * FROM (
    SELECT *, ROWNUM as rn FROM (
        SELECT * FROM users ORDER BY user_id
    ) inner_q
) outer_q
WHERE rn > 40 AND rn <= 60;
```

虽然 `ROWNUM` 分页需要两层嵌套，但它提供了一种基于“行号过滤”的思维模型。

在某些复杂排序或动态 SQL 拼接场景中，这种基于伪列的逻辑判断比处理 `OFFSET` 边界条件更加稳健。

## 用户价值：从“怎么写”到“怎么想”

金仓数据库提供 `ROWNUM` 伪列，其核心价值不在于“又多了一个功能”，而在于“降低了迁移和开发的认知成本”。

### 1. 降低迁移门槛

对于许多金融、政务、能源行业的企业，其核心系统往往基于 Oracle 构建。

迁移到国产数据库时，最大的阻力往往不是性能，而是 SQL 的兼容性。

`ROWNUM` 的原生支持，消除了这部分迁移成本。

DBA 和开发者无需花费数周时间进行 SQL 改写和测试，只需确认 `ROWNUM` 的逻辑符合预期即可。

### 2. 提升开发效率

对于新开发者，`ROWNUM` 的语义非常直观：“取前N条”。

它不需要理解窗口函数的分区（Partition By）和排序（Order By）的复杂组合。

这种“所见即所得”的体验，让开发者能将更多精力投入到业务逻辑的创新上，而不是纠结于 SQL 语法的细节。

### 3. 保障业务连续性

在混合云或多活架构中，应用可能需要连接不同的数据库实例。

如果底层数据库都能提供一致的 `ROWNUM` 语义，应用层的分页中间件或动态 SQL 生成器就可以保持一致。

这种一致性，是构建高可用、高弹性架构的重要基石。

## 结语

数据库技术的演进，最终是为了服务于人。

金仓数据库 KingbaseES 通过支持 `ROWNUM` 伪列，展现了对用户真实痛点的深刻洞察。

它没有强行改变用户的习惯，而是以一种温柔而坚定的方式，兼容了过去的经验，照亮了未来的路径。

当你再次编写分页查询时，不妨试试 `ROWNUM`。

你会发现，简单，有时候就是最强大的力量。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [应用开发与 SQL 实践](../README.md) · [金仓数据库工程实践](../../../../README.md)
