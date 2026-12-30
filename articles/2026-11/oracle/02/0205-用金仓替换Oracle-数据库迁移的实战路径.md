# 用金仓替换Oracle：数据库迁移的实战路径

你是否曾盯着满屏的 `PL/SQL` 编译错误，感觉像是在解开一个死结？或者在面对 Oracle 庞大的存储过程时，担心迁移后业务逻辑会出现细微的偏差？

在数据库替换的深水区，很多技术人员最怕的不是语法转换，而是那些藏在角落里的“潜规则”。当迁移进入深水区，如果缺乏对内核机制的深入理解，很容易在字符集、日期格式等细节上踩坑。

## 问题引出：被忽视的“兼容性”陷阱

很多技术管理者在启动“去 O”项目时，往往低估了应用层与数据库内核交互的复杂度。

你以为迁移只是把数据搬个家？实际上，迁移的核心难点在于“业务连续性”与“对象兼容性”。

数据库替换涉及复杂的对象转换。若迁移方案对内核特性处理不当，可能导致业务逻辑偏差或性能波动，需通过充分测试验证。

因此，理解“兼容性”的本质，是制定迁移策略的第一步。

## 概念解释：什么是深度兼容？

简单来说，“深度兼容”不是简单的语法翻译，而是内核行为的一致性。

你可以把 Oracle 数据库想象成一套精密的德语机械表，而金仓数据库（KingbaseES）则是一套精密的德语机械表复刻版。如果只是把表盘上的文字翻译成中文，指针走动的逻辑可能完全不同。

深度兼容意味着：
1.  **语法层**：支持 Oracle 的 SQL 和 PL/SQL 语法。
2.  **语义层**：相同的输入产生相同的结果，包括数据类型、字符集处理、日期格式等。
3.  **行为层**：存储过程、函数、触发器的执行逻辑完全一致。

以金仓数据库为例，其内核提供了大量的 Oracle 兼容特性。这意味着，在实际迁移过程中，一般只需对导出脚本做很少的修改。

这种兼容不是靠外挂插件实现的，而是内嵌在数据库内核中的。它确保了迁移后的系统能够无缝接管原有业务。

## 深入分析：迁移的底层逻辑与内核机制

为什么迁移不能一蹴而就？因为数据库迁移是一个系统工程，包含数据库迁移、用户迁移、数据迁移和应用程序迁移，这些内容必须严格按照顺序进行，否则可能会导致迁移受阻。

**第一层：数据库、用户和模式迁移**

数据库是各种 SQL 和 PL/SQL 数据库对象的存放容器，用户是这些对象的管理者和使用者。

在进行数据迁移前，必须先迁移数据库、用户。

以金仓数据库为例，其启动目标数据库后，在目的数据库 KingbaseES 上创建与源数据库 Oracle 同名的数据库、用户，并授予新建用户使用该数据库和新建模式的权限。

这里有一个关键细节：所创建数据库的字符集应与 Oracle 数据库字符集一致。

**第二层：数据迁移**

确定使用在线迁移还是离线迁移，根据不同需要制定不同的迁移策略，使用 [KES DTS 和 KFS](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/oracle_best_practice) 完成数据库迁移。

KES DTS（Kingbase Data Transformation Service）用于异构数据库对象与数据迁移、智能转换、容错重试、断点续传、失败对象二次迁移和迁移报告。KFS 用于基于日志的增量实时同步。

**第三层：应用程序移植**

应用程序移植是指将 Oracle API 方式或嵌入式 SQL 方式的应用程序迁移至 KingbaseES。

它主要包括接口驱动程序和连接方法的迁移，以及 Oracle 扩展或私有的、且 KingbaseES 未兼容的 API 迁移。通常，该项任务的工作量较少。

在实际应用中，应用程序迁移与移植系统测试与调试通常交叉进行。

**内核级兼容配置详解**

在 KingbaseES 中，你可以通过配置特定的系统参数来模拟 Oracle 的行为，从而减少迁移阻力。

1.  **`nls_length_semantics`**：设定 `char` 类型字段默认单位是 `byte` 还是 `char`。此外，标识符最大长度以此值为单位。如果它为 `char`，则标识符最大长度为 63 个 `char`，否则为 63 `byte`。

    在 KingbaseES 系统参数 `nls_length_semantics` 缺省值是 "CHAR"，需要与待迁移的 Oracle 相同。

    Oracle 字符类型的 `byte|char` 属性的默认值是由 Oracle 提供的数据库参数 `NLS_LENGTH_SEMANTICS` 决定的，可通过下方语句进行查询：

    ```sql
    select value from nls_database_parameters where parameter = 'NLS_LENGTH_SEMANTICS';
    VALUE
    BYTE
    ```

    如果未修改可能会出现：迁移 `char` 类型时，由于数据库存储的类型不同，导致迁移的数据存在多余空格的情况。

2.  **`search_path`**：模式搜索路径。例如 `search_path` 为 `$USER,SCOTT,PUBLIC` 时，系统将首先搜索与登录用户同名的模式对象，然后搜索 SCOTT 模式对象，最后搜索 PUBLIC 模式对象。

3.  **`default_with_oids`**：OID 伪列开关。KingbaseES 的 OID 伪列可兼容 Oracle 的 ROWID 伪列。因此，如果 Oracle 迁移对象有 ROWID 伪列，则建议用 OID 伪列替代。

    KingbaseES 内部提供了大量的 Oracle 兼容特性，因此，在实际的迁移过程中，一般只需对导出脚本做很少的修改。

## 实践应用：KingbaseES 迁移实战指南

在 KingbaseES V9 中，你可以通过以下步骤完成从 Oracle 到金仓的平滑迁移。

**步骤一：准备迁移环境**

在完成迁移评估后，迁移工程师需要开始准备迁移环境，这些准备工作诸如：

**部署目的数据库服务器**，部署目的数据库服务器应遵循以下原则：

*   目的数据库服务器的 CPU、内存、网络环境等硬件应尽量采用较高的配置。
*   如果需要迁移的 Oracle 数据库系统规模较大，如超过 1GB，则建议把 Oracle 和 KingbaseES 部署在不同的物理机器上。
*   为确保迁移效率，应尽量把 KingbaseES 和 Oracle 服务器部署到同一局域网内。

**获取并安装必要的软件**，迁移前应获取并安装如下软件：Oracle 数据库系统、KingbaseES 数据库系统、常用数据库管理工具及驱动程序等。

如果迁移数据规模较大，建议对安装的 KingbaseES 数据库服务器进行适当的优化，如增大 `shared_buffer` 大小、预先创建较大的日志文件，预先申请足够的表空间数据库文件等。

完成上述准备工作后，迁移工程师便可开始 Oracle 数据库迁移工作了。

**步骤二：获取 Oracle 数据库的相关信息**

迁移前，应获取源数据库 Oracle 服务名及迁移的数据规模信息。其中，前者用于 PL/SQL Developer 工具的登录操作，后者用于估算数据迁移时间和设计迁移方案。

1.  **Oracle 数据库基本信息**

    获取源 Oracle 数据库的：

    > 1.  IP 地址
    > 2.  实例名
    > 3.  网络服务端口号
    > 4.  用户名/密码

    在目标 KingbaseES 上：

    > 1.  创建与源 Oracle 用户（如 scott）同名的用户（scott）。
    > 2.  创建与源 Oracle（如 ORCL）同名的数据库（ORCL），属主为 scott。
    > 3.  创建与源 Oracle（与用户名相同 t）同名的模式 scott，属主为 scott。

2.  **查询 Oracle 数据库编码方式**

    ```sql
    select userenv('language') from dual;
          USERENV('LANGUAGE')
      SIMPLIFIED CHINESE_CHINA.ZHS16GBK
    ```

3.  **查看表数据量大小**

    查看当前用户在 Oracle 中的表大小，按从大到小排序（单位 GB）。

    ```sql
    select segment_name,bytes/1024/1024/1024 from user_segments where segment_type='TABLE' order by bytes desc ;
    TABLE_A 16.04
    TABLE_B 7.77
    TABLE_C 7.43
    ```

4.  **检查数据库日期格式**

    时间的默认格式为：ISO, MDY

    在配置文件中添加：`datestyle ='ISO,YMD'`

    修改为年月日的格式（99 会改为 1999）

    在某项目中迁移数据时遇到：服务器报错，迁移工具中断，迁移停滞

    Oracle 数据库中有日期“0099-09-30 00:00:00”，迁移工具输出为“99-09-30 00:00:00”，KingbaseES 中将 99 识别为月份报错：`ERROR: date/time field value out of range`

    ```sql
    --即使没有报错也会出现错误
    set ora_date_sytle = true;
    CREATE TABLE T_DATE(COL DATE);
    INSERT INTO T_DATE VALUES('11-10-10 10:10:10');
    SELECT * FROM T_DATE;
        COL
    ---------------------
    2010-11-10 10:10:10
    (1 row)
    ```

**步骤三：配置 KingbaseES 的 Oracle 兼容开关**

根据实际情况，应对目的数据库 KingbaseES 进行适当的 Oracle 兼容配置。通常，应配置以下会话级兼容参数：

1） `nls_length_semantics`：设定 `char` 类型字段默认单位是 `byte` 还是 `char`。此外，标识符最大长度以此值为单位。如果它为 `char`，则标识符最大长度为 63 个 `char`，否则为 63 `byte`。

    在 KingbaseES 系统参数 `nls_length_semantics` 缺省值是 "CHAR"，需要与待迁移的 Oracle 相同。

    Oracle 字符类型的 `byte|char` 属性的默认值是由 Oracle 提供的数据库参数 `NLS_LENGTH_SEMANTICS` 决定的，可通过下方语句进行查询：

    ```sql
    select value from nls_database_parameters where parameter = 'NLS_LENGTH_SEMANTICS';
    VALUE
    BYTE
    ```

    如果未修改可能会出现：迁移 `char` 类型时，由于数据库存储的类型不同，导致迁移的数据存在多余空格的情况。

2） `search_path`：模式搜索路径。例如 `search_path` 为 `$USER,SCOTT,PUBLIC` 时，系统将首先搜索与登录用户同名的模式对象，然后搜索 SCOTT 模式对象，最后搜索 PUBLIC 模式对象。

3） `default_with_oids`：OID 伪列开关。KingbaseES 的 OID 伪列可兼容 Oracle 的 ROWID 伪列。因此，如果 Oracle 迁移对象有 ROWID 伪列，则建议用 OID 伪列替代。

**步骤四：配置目的库 KingbaseES 性能参数**

为了提高迁移速度，应对目的库 KingbaseES 进行性能优化配置。

例如：

1) 根据迁移数据规模的大小，迁移前可预先创建适当大小的数据和日志文件。

    > 开始迁移之前根据待迁移数据库的大小，保证 KingbaseES 数据目录所在位置有足够的空间。

2）根据 KingbaseES 服务器硬件配置的实际情况调整 `shared_buffers` 大小，默认是 128M，建议调整为内存的 1/4 大小。

**步骤五：数据库、用户和模式迁移**

数据库、用户迁移主要包括以下内容：

*   获取源 Oracle 数据库的 IP 地址、实例名、网络服务端口号、用户名/密码等信息。

*   在目标 KingbaseES 数据库上，使用 Ksql 或 KStudio 工具上执行如下操作：

    > 创建与源 Oracle 用户同名的用户，例如创建与 Oracle 同名的 scott 用户。
    >
    > 创建与源 Oracle 同名的数据库，例如创建与 Oracle 同名的 ORCL 数据库，它的属主为 scott。若同名数据库存在，可以使用其他的数据库名称，若使用了新的数据库名称，则需要修改应用程序的连接串中的数据库名称。

*   KingbaseES 支持通过配置参数开启 Oracle 兼容模式。

### 结语

用金仓替换 Oracle 并非简单的数据搬运，而是一场涉及内核兼容、工具链协同和业务验证的系统工程，关键在于严格遵循“数据库-用户-数据-应用”的迁移顺序，并充分利用 [KingbaseES 的深度兼容特性](https://www.kingbase.com.cn/solution/details_522_491.html)与 KES DTS、KFS 等工具链。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [Oracle 兼容与迁移](../README.md) · [金仓数据库工程实践](../../../../README.md)
