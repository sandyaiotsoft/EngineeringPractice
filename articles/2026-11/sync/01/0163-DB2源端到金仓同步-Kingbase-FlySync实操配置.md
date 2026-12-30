# DB2源端到金仓同步：Kingbase FlySync实操配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>针对DB2源端的CDC实时同步配置指南。通过本文，您将掌握从DB2表级CDC属性开启到KFS软件参数配置的全链路操作，解决权限差异导致的初始化脚本执行问题，并明确`flysync.tables`的高效配置技巧。

## 1. 操作目标与环境准备

### 1.1 本文目标
明确DB2源端到KFS的CDC同步配置流程，涵盖从DB2表属性开启到KFS参数配置的全链路操作。

### 1.2 适用环境与版本
*   **源端数据库**：DB2（需确认具体小版本兼容性，具体版本兼容性建议向厂商确认）
*   **同步软件**：Kingbase FlySync (KFS)
*   **操作系统**：Linux（CentOS/RedHat/Ubuntu等，需与KFS安装包一致）

### 1.3 前置检查清单
*   [ ] DB2数据库服务正常运行。
*   [ ] 拥有DB2源端数据库的访问权限（区分DBA与非DBA权限）。
*   [ ] KFS软件已解压至服务器指定目录（假设路径为 `{KFS解压目录}`）。
*   [ ] **注意**：DB2数据库级别的CDC参数（如日志模式、缓冲池等）需提前根据DB2官方文档调整，本文仅聚焦KFS侧及表级属性配置。

## 2. 安装部署与目录结构

### 2.1 KFS软件解压与基础部署
*   **操作**：解压KFS安装包至目标目录。
*   **预期结果**：目录下生成`flysync-replicator`及相关脚本目录。
*   **验证**：执行 `ls -l {KFS解压目录}/flysync-replicator/extractors/db2-cdc/` 确认存在 `setupCDC.sh` 等脚本。

## 3. 配置步骤（核心实操）

### 3.1 DB2源端CDC属性开启（表级）
*   **操作**：登录DB2，对需同步的表执行 `ALTER TABLE ... DATA CAPTURE CHANGES;`。
*   **警告**：⚠️ 此操作可能涉及锁表，建议在业务低峰期执行，并确保业务数据暂停写入或处于一致性状态。
*   **验证**：查询系统目录视图确认 `DATA_CAPTURE` 状态为 `Y`。

### 3.2 KFS源端配置文件编写

#### 3.2.1 配置 `setupCDC.conf`
*   **操作**：编辑 `{KFS解压目录}/flysync-replicator/extractors/db2-cdc/setupCDC.conf`。
*   **关键差异**：根据用户权限调整 `auto_setup` 参数。**DBA权限与非DBA权限下该配置不一致**，需查阅具体权限文档。

#### 3.2.2 配置 `flysync.tables`
*   **操作**：在 `{KFS解压目录}/flysync-replicator/extractors/db2-cdc/flysync.tables` 中定义同步表。
*   **格式要求**：`schemaName\ttableName`（TAB分隔）。
*   **技巧**：若同步整个Schema，**仅填写模式名（schemaName）**，KFS自动识别该模式下所有表。

### 3.3 执行CDC初始化脚本
*   **操作**：进入 `db2-cdc` 目录，执行 `./setupCDC.sh`。
*   **分支操作**：
    *   **DBA权限**：直接执行脚本生成的 `.sql` 文件。
    *   **非DBA权限**：执行生成的SQL后，还需执行 `asnccmd` 命令（具体参数参照官方文档）。

### 3.4 配置 `flysync.ini`
*   **操作**：在 `flysync.ini` 中配置DB2源端连接信息。
*   **注意**：由于知识库召回不足，具体 `datasource-db2-conf` 等参数需参照KFS官方DB2配置章节。此处仅列出通用结构：
    ```ini
    [source]
    datasource-type = db2
    # 具体DB2连接参数需根据官方文档填写
    ```

## 4. 验证测试

### 4.1 启动与状态检查
*   **操作**：执行 `fspm update` 更新配置，重启KFS服务。
*   **验证**：检查KFS日志，确认无CDC连接错误，Extract进程状态为Running。

### 4.2 数据同步验证
*   **操作**：在DB2源端插入/更新测试数据。
*   **验证**：在目标端数据库查询，确认数据实时到达。

## 5. 常见问题 (FAQ)

### Q：非DBA权限用户执行`setupCDC.sh`后，还需要做什么？
A：需额外执行 `asnccmd` 命令，具体用法请参考KFS官方非DBA配置指南。

### Q：`flysync.tables`中如果我想同步整个模式，该怎么写？
A：仅填写 `schemaName`（如 `db2admin`），无需逐行列出表名。

### Q：配置`setupCDC.conf`时，DBA和非DBA权限的区别在哪里？
A：主要在于 `auto_setup` 参数的值及后续SQL执行权限，非DBA权限受限较多，需遵循特定权限流程。

### Q：DB2数据库本身的日志模式需要开启吗？
A：是的，DB2源端需开启追加日志（Supplemental Logging）等数据库级参数，具体请参考DB2官方文档，KFS不负责DB2底层日志配置。

### Q：执行`ALTER TABLE ... DATA CAPTURE CHANGES`失败怎么办？
A：检查用户是否有 `ALTER` 权限，或表是否处于特殊状态（如只读）。

## 6. 最佳实践

*   **权限最小化**：尽量使用具备DBA权限的用户进行CDC初始化，以减少 `asnccmd` 等复杂操作。
*   **批量配置技巧**：利用 `flysync.tables` 的模式级配置功能，减少配置文件行数。
*   **变更管理**：新增同步表时，记得同步更新 `flysync.tables` 并重启KFS或执行更新命令。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
