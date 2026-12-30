# Oracle源端Kingbase FlySync安装与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9fa9e678-0c95-46dc-9eb9-c6c402dfdbd7.webp)

本文档面向已采购 **电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）** 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。操作目标是在 Oracle 作为源端的环境下，完成 KFS 的安装、基础配置及链路验证，确保数据同步链路打通。

适用环境包括 Oracle 10g/11g/12c/19c 版本，架构涵盖 RAC、DataGuard、Active DataGuard 及 RAC OneNode。KFS 在 Oracle 源端采用 Redo 日志解析方式进行变更数据捕获（CDC），无需侵入数据库内部结构。

## 1. 环境准备

在开始安装前，需确认 Oracle 源端处于归档模式并开启补充日志，这是 Redo 解析的基础。同时，确保 KFS 服务器与 Oracle 监听器之间的网络连通性，并准备好 JDBC 驱动及 KFS 安装包。

**验证方法**：在 Oracle 端执行 `archive log list` 确认归档模式为 `Archived Log Mode`。

## 2. 安装部署

### 2.1 KFS 服务安装

1.  **解压安装包**
    将安装包解压至目标目录。
    ```bash
    tar -zxvf kingbaseflysync.tar.gz -C /opt/kfs/
    ```

2.  **配置 flysync.ini**
    在安装用户 `$HOME` 目录下创建 `flysync.ini`。对于 Oracle 源端，需配置 `datasource-type` 为 `oracle`，并填写 JDBC 连接信息。

    ⚠️ **警告**：严禁将 HA 部署示例中的端口（如 8081）误认为默认端口。KFS 实例 RMI 端口默认为 **11000**，服务 `kufl` 端口默认为 **3112**。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=false

    [oracle_source]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=1521
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=oracle
    datasource-oracle-conf=/etc/oracle_jdbc.conf
    enable-heterogeneous-master=true
    ```

3.  **校验与安装**
    执行校验命令，确保配置无误后安装。
    ```bash
    fspm validate
    fspm install
    ```

4.  **部署 License**
    将 `license.dat` 复制到安装目录。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

5.  **启动服务**
    ```bash
    replicator start
    ```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置步骤

### 3.1 关键配置文件解析

KFS 通过 `flysync.ini` 中的 `[defaults]` 和源端/目标端配置段进行定义。

-   **RMI 端口**：默认为 **11000**，用于服务间通信。
-   **KUFL 端口**：默认为 **3112**，用于日志捕获传输。
-   **HA 端口注意**：若涉及 HA 部署，`config.properties` 中的 `nodeId` 示例端口为 8081，但这仅是示例，**严禁**将其作为全局默认端口配置。

### 3.2 同步范围与过滤配置

默认情况下，KFS 会解析所有表对象的 DML 语句。若需指定同步范围，需在配置文件中添加过滤参数。

```ini
[oracle_source]
# ... 其他配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**验证方法**：在 Oracle 源端执行 DML 操作后，检查目标端数据是否同步。若未同步，检查 `property` 参数格式是否正确。

## 4. 验证测试

### 4.1 服务启动与连通性验证

1.  **检查端口监听**
    确保 RMI (11000) 和 kufl (3112) 端口处于监听状态。
    ```bash
    netstat -tlnp | grep -E '11000|3112'
    ```

2.  **检查日志文件**
    查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无报错信息。

### 4.2 同步链路验证

1.  **源端插入测试数据**
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');
    COMMIT;
    ```

2.  **目标端核对**
    查询目标端表，确认数据已同步。

3.  **查看 CDC 捕获记录**
    在 KFS 日志中搜索 `Redo` 或 `Extract` 相关关键字，确认日志解析成功。

**验证方法**：执行后应看到目标端数据与源端一致，且日志中无 `ERROR` 级别记录。

## 5. 常见问题

### Q：KFS 支持哪些 Oracle 版本和集群架构？
A：KFS 支持 Oracle 10g, 11g, 12c, 19c。支持架构包括 RAC, Oracle DataGuard (主备), Oracle Active DataGuard, 以及 Oracle RAC OneNode。

### Q：KFS 在 Oracle 源端是如何捕获数据的？
A：KFS 在 Oracle 源端采用 Redo 日志解析方式进行变更数据捕获 (CDC)。这意味着它通过解析 Oracle 的重做日志来识别数据变更，而非直接查询业务表。

### Q：如何指定 KFS 只同步特定的几张表，而不是所有表？
A：默认情况下，KFS 会解析所有表对象的 DML 语句。您可以通过配置参数 `property=replicator.filter.replicate.do` 来指定需要同步的表对象，从而实现过滤特定表的功能。

### Q：KFS 的默认端口是多少？文档里看到的 8081 端口需要配置吗？
A：KFS 实例的 RMI 端口默认为 **11000**，服务 `kufl` 端口默认为 **3112**。文档中出现的 **8081** 端口仅是 HA 部署配置示例中的 `nodeId` 格式示例，**不是** KFS 的默认监听端口，请勿将其作为全局默认值配置。

### Q：安装 KFS 后，如何验证它已经成功连接 Oracle 源端？
A：验证步骤包括：1. 确认 KFS 进程运行正常；2. 检查 11000 (RMI) 和 3112 (kufl) 端口是否处于监听状态；3. 在 Oracle 源端插入测试数据，观察 KFS 日志中是否有对应的 Redo 解析记录，并检查目标端是否有对应数据同步。

## 6. 最佳实践

💡 **建议**：定期清理 KFS 本地日志与状态文件，避免磁盘空间不足影响同步性能。同时，建议对同步表进行命名规范，并在 `flysync.ini` 中通过 `property=replicator.filter.replicate.do` 精确控制同步范围，减少不必要的资源消耗。

💡 **建议**：在 Oracle 源端，确保归档日志模式开启且补充日志配置完整，这是保证 KFS 能够准确捕获数据变更的前提。具体 ASM 实例连接细节建议参考 [Oracle 官方 JDBC 连接文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/install/01-install-intr)或联系技术支持。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
