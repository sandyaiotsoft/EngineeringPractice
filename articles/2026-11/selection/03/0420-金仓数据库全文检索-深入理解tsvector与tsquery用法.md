# 金仓数据库全文检索：深入理解tsvector与tsquery用法

你是否曾遇到过这样的场景：业务数据库中存入了海量的文本数据，如用户评论、产品描述或日志记录，当你试图通过 `LIKE '%关键词%'` 进行模糊查询时，数据库响应缓慢，甚至导致系统卡顿？随着数据量的增长，这种基于通配符的匹配方式不仅效率极低，更无法处理中文分词、同义词扩展等复杂的语义搜索需求。对于许多开发者而言，如何在关系型数据库中高效地实现接近搜索引擎级别的文本检索能力，始终是一个令人头疼的技术挑战。

为了解决这一痛点，现代数据库内核引入了全文检索机制，其核心在于将非结构化的文本转化为计算机可高效处理的特殊数据类型。在金仓数据库 KingbaseES 中，这一机制主要依赖于 `tsvector`（文本向量）和 `tsquery`（文本查询）两种内置数据类型。理解这两者的区别与协作方式，不仅是掌握全文索引的关键，更是优化复杂文本搜索性能的基础。本文将深入剖析 `tsvector` 与 `tsquery` 的技术原理，并结合 KingbaseES 的最佳实践，帮助你构建高效、精准的全文检索方案。

## 为什么普通 LIKE 查询无法满足现代搜索需求？

在传统的 SQL 开发中，开发者习惯使用 `LIKE '%keyword%'` 来查找包含特定关键词的记录。这种方式简单直观，但在面对大规模文本数据时存在致命缺陷。首先，`LIKE` 查询无法利用常规的 B-Tree 索引，因为前导通配符 `%` 会导致数据库引擎进行全表扫描，时间复杂度为 $O(N)$，其中 $N$ 为行数。其次，`LIKE` 是精确字符匹配，无法识别“猫”与“cats”的同义关系，也无法处理中文的分词逻辑。例如，搜索“苹果”时，`LIKE` 无法自动关联到“iPhone”或“水果”，也无法区分“苹果手机”和“苹果水果”的语境差异。

为了解决上述问题，数据库内核引入了全文检索引擎。其核心思想是将自然语言文本预处理为一种标准化的、去重且排序后的词位列表，即 `tsvector`；同时将用户的查询意图转化为结构化的查询表达式，即 `tsquery`。通过这种预处理，数据库可以将文本搜索转化为高效的索引查找，将时间复杂度从线性扫描降低至对数级别甚至常数级别。在金仓数据库 KingbaseES 中，这种机制被深度集成，允许开发者利用 SQL 标准语法轻松实现高性能的全文检索。

## tsvector 与 tsquery：全文检索的“词典”与“检索式”

要理解金仓数据库的全文检索，首先要厘清 `tsvector` 和 `tsquery` 这两个核心概念。你可以将 `tsvector` 想象成一本经过精心编排的“词典索引”，而 `tsquery` 则是你拿着的“检索指令”。

`tsvector` 表示一个经过预处理和正规化后的文档。所谓“正规化”，是指数据库引擎会对原始文本进行分词、去除停用词（如“的”、“是”）、词干提取（如将“running”提取为“run”）等操作。经过处理后的文本被转换为一组排序且去重的词位（lexemes）。例如，原始文本 "The fat cats sat on the mat" 在经过 `to_tsvector` 处理后，可能会变成 `'cat' 'fat' 'mat' 'on' 'sat' 'the'`。注意，这里不仅去除了重复的 "the" 和 "fat"，还按照字母顺序排列，并且去除了无实际语义的停用词（具体取决于配置）。这种结构使得数据库可以快速定位包含特定词位的文档。

相比之下，`tsquery` 表示一个文本查询。它不仅仅是用户输入的自然语言，而是包含逻辑运算符的结构化表达式。`tsquery` 中的术语必须是已经正规化的词位，并且可以使用 `AND` (`&`)、`OR` (`|`)、`NOT` (`!`) 以及 `FOLLOWED BY` (`<->`) 等操作符组合多个术语。例如，用户搜索 "fat cat"，在转换为 `tsquery` 时，可能会变成 `'fat' & 'cat'`，表示必须同时包含 "fat" 和 "cat" 这两个词位。

在金仓数据库 KingbaseES 中，全文搜索基于匹配操作符 `@@`。当且仅当一个 `tsvector`（文档）匹配一个 `tsquery`（查询）时，`@@` 操作符返回 `true`。这种设计使得查询逻辑与文档结构完全解耦，极大地提高了搜索的灵活性和性能。

## 深入原理：从文本到索引的转换流程

理解 `tsvector` 和 `tsquery` 的底层原理，有助于开发者避免常见的性能陷阱。在金仓数据库 KingbaseES 中，全文检索的核心流程分为三个阶段：文本预处理、查询转换和索引匹配。

首先，文本预处理阶段将原始文档转换为 `tsvector`。这一过程通常由 `to_tsvector` 函数执行。该函数会调用文本解析器（Text Parser）将字符串拆分为词元（Token），然后调用文本过滤器（Text Filter）对词元进行正规化处理。正规化过程包括去除标点、转换小写、词干提取等。例如，`to_tsvector('fat cats ate fat rats')` 会将 "cats" 和 "rats" 分别处理为 "cat" 和 "rat" 的词干形式（具体取决于语言配置），并生成排序后的词位列表。这一过程是计算密集型的，因此建议在数据写入时预先计算并存储 `tsvector`，而不是在每次查询时动态转换。

其次，查询转换阶段将用户输入的自然语言转换为 `tsquery`。金仓数据库提供了多个辅助函数来实现这一目标：
- `to_tsquery('query')`：将输入字符串转换为 `tsquery`，要求输入已经是正规化的词位，并使用操作符连接。
- `plainto_tsquery('query')`：将纯文本转换为 `tsquery`，自动处理分词和正规化，适用于简单搜索。
- `phraseto_tsquery('query')`：将短语转换为 `tsquery`，确保词位之间的顺序和邻接关系，适用于精确短语匹配。

最后，索引匹配阶段利用 GIN（Generalized Inverted Index）或 GiST（Generalized Search Tree）索引加速 `@@` 操作。GIN 索引特别适合全文检索，因为它为每个词位建立倒排索引，能够高效地处理 `AND`、`OR` 等复杂逻辑查询。在金仓数据库 KingbaseES 中，推荐使用 GIN 索引来存储 `tsvector` 列，也可以考虑 RUM 索引作为备选，以实现高效的全文检索响应。

## 实践应用：在 KingbaseES 中构建高效全文检索

在实际项目中，如何高效利用 `tsvector` 和 `tsquery` 构建全文检索功能？以下以 KingbaseES 为例，介绍最佳实践。

### 1. 配置文本搜索范式

首先，需要配置数据库的文本搜索范式（Text Search Configuration），以支持中文分词或其他特定语言的处理。金仓数据库 KingbaseES 提供了丰富的内置范式，如 `chinese`、`english` 等。你可以通过以下命令查看和配置范式：

```sql
SELECT cfgname FROM pg_ts_config;
```

### 2. 创建全文检索索引

为了提高查询性能，建议在包含大量文本数据的列上创建 GIN 索引。例如，假设有一个 `articles` 表，包含 `title` 和 `content` 字段，你可以执行以下 SQL 创建索引：

```sql
-- 添加 tsvector 列用于存储预处理后的文档
ALTER TABLE articles ADD COLUMN search_vector tsvector;

-- 更新 search_vector 列
UPDATE articles SET search_vector = to_tsvector('chinese', title || ' ' || content);

-- 创建 GIN 索引
CREATE INDEX idx_articles_search ON articles USING GIN (search_vector);
```

### 3. 执行全文检索查询

在查询时，使用 `to_tsquery` 或 `plainto_tsquery` 将用户输入转换为 `tsquery`，并与 `tsvector` 列进行匹配。例如：

```sql
-- 使用 plainto_tsquery 进行简单搜索
SELECT title, content
FROM articles
WHERE search_vector @@ plainto_tsvector('chinese', '数据库全文检索');

-- 使用 to_tsquery 进行复杂逻辑搜索
SELECT title, content
FROM articles
WHERE search_vector @@ to_tsquery('chinese', '数据库 & 全文');
```

### 4. 优化与排名

金仓数据库 KingbaseES 还支持对搜索结果进行排名，以便返回最相关的文档。你可以使用 `ts_rank` 或 `ts_rank_cd` 函数，结合词位频率、位置等信息计算相关性得分。例如：

```sql
SELECT title, ts_rank(search_vector, plainto_tsquery('chinese', '数据库全文检索')) AS rank
FROM articles
WHERE search_vector @@ plainto_tsquery('chinese', '数据库全文检索')
ORDER BY rank DESC;
```

通过这种方式，金仓数据库 KingbaseES 能够帮助开发者轻松实现高性能、高精度的全文检索功能，满足现代应用对文本搜索的复杂需求。

---

[本组目录](./README.md) · [数据库选型与采购评估](../README.md) · [金仓数据库工程实践](../../../../README.md)
