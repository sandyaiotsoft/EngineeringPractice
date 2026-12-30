# 数据集成部署评估：电科金仓异构数据同步软件Kingbase FlySync实操指南

本文档旨在为DBA和运维工程师提供**[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）**管控平台的标准化部署指南。通过本指南，读者将掌握从环境准备、安装部署到核心参数配置的全链路实操方法，解决“如何快速搭建并验证同步链路”的核心问题。

**适用环境**：已采购KFS的DBA及运维工程师；操作系统为Linux环境；目标数据库为KingbaseES（KES）或MySQL。

## 1. 操作目标

### 1.1 本文档适用范围
本指南覆盖KFS管控平台的安装与初始化配置。KFS支持通过图形化界面或手动命令两种方式部署管控平台，元信息数据库可选用KES或MySQL。本文重点阐述手动命令部署流程，适用于需要自动化集成或无图形界面服务器的场景。

### 1.2 预期达成的效果
完成部署后，您将能够：
1.  **成功启动管控平台**：确保KFS管理服务在默认端口（HTTP 8089/HTTPS 8088）正常运行。
2.  **建立同步链路**：正确配置源端与目标端的连接参数，实现数据从源库到目标库的连通。
3.  **实现精准同步**：通过过滤规则配置，实现特定库表的数据同步，并处理异构数据库间的字符集兼容问题。

## 2. 环境准备与前置检查

### 2.1 系统资源与依赖要求
官方提供的《部署前评估指南》中列出了相关技术资源，包括业务需求调研表、生命周期管理手册和安装部署手册。建议在执行前检查以下基础项：
*   **Java环境**：确保服务器已安装兼容版本的JDK。
*   **网络连通性**：管控节点需能访问源库和目标库的网络端口。
*   **磁盘空间**：预留足够空间存放安装文件及同步日志。

### 2.2 元信息数据库选型
KFS管控平台需要存储元数据，支持**KES**和**MySQL**作为元信息数据库。
*   若企业已部署KES，建议复用KES作为元数据库，减少组件依赖。
*   若基础设施以MySQL为主，可选用MySQL作为元数据库。

### 2.3 部署前评估清单
在启动安装前，请确认：
*   源端数据库版本是否在支持范围内。
*   目标端KES实例已创建，并具备相应的读写权限。
*   防火墙已开放管控平台端口及数据库端口。

## 3. 安装部署实操

### 3.1 管控平台安装
KFS管控平台可通过图形化界面或手动命令部署。以下以Linux环境下手动部署为例。

**步骤1：解压安装包**
将下载的安装包解压至指定目录。
```bash
# 假设安装包为 kfs_install.tar.gz
tar -zxvf kfs_install.tar.gz -C /opt/kfs/
```
*预期结果*：`/opt/kfs/` 目录下出现完整的KFS程序文件。

**步骤2：配置环境变量**
修改环境变量文件，确保KFS命令全局可用。
```bash
# 编辑 profile-script
export KFS_HOME=/opt/kfs
export PATH=$KFS_HOME/bin:$PATH
```
*预期结果*：执行 `kfs --version` 能返回版本号。

**步骤3：初始化元信息数据库**
根据选型，执行初始化脚本连接KES或MySQL。
```bash
# 示例：连接MySQL作为元数据库
kfs init-meta --db-type mysql --host DB_HOST --port 3306 --user admin --password ****
```
*预期结果*：控制台输出“Meta database initialized successfully”。

### 3.2 同步服务实例初始化
安装管控平台后，需初始化具体的同步服务实例。

**步骤4：创建同步实例**
指定安装目录、RMI端口及服务角色。
```bash
kfs create-instance --name sync_instance_01 \
--install-directory /opt/kfs/data/sync \
--rmi-port 11000 \
--role master
```
*预期结果*：生成实例配置文件，RMI服务在11000端口监听。

### 3.3 安装结果验证
启动服务并检查状态。
```bash
kfs start --name sync_instance_01
kfs status --name sync_instance_01
```
*预期结果*：状态显示为 `RUNNING`，且无报错日志。

## 4. 核心配置步骤

### 4.1 基础网络与服务配置
KFS实例间通信依赖RMI和KUFL端口。
*   **RMI端口**：默认11000，用于管控指令下发。
*   **KUFL端口**：默认3112，用于数据同步传输。

**⚠️警告**：若服务器存在多个KFS实例，必须确保每个实例的 `rmi-port` 和 `kufl-port` 唯一，避免端口冲突导致服务启动失败。

### 4.2 源端配置详解（以 MySQL 为例）
源端配置需指定数据库连接信息及同步角色。

**步骤5：配置源端连接参数**
```bash
kfs config set --name sync_instance_01 \
--key replication-host --value DB_HOST \
--key replication-port --value 3306 \
--key replication-user --value kfs_reader \
--key replication-password --value **** \
--key datasource-type --value mysql \
--key datasource-version --value 8.0 \
--key datasource-mysql-conf --value /etc/my.cnf
```
*预期结果*：配置写入成功，KFS能解析MySQL配置路径。

**关键注意**：源端MySQL节点的 `serverId` 必须唯一。若未显式配置，需确保MySQL全局 `server-id` 唯一，否则会导致主从复制冲突。

### 4.3 目标端配置详解
目标端通常为KES，需指定KES连接信息及角色为 `slave`。

**步骤6：配置目标端连接参数**
```bash
kfs config set --name sync_instance_01 \
--key role --value slave \
--key replication-host --value DB_HOST \
--key replication-port --value 54321 \
--key replication-user --value kfs_writer \
--key replication-password --value **** \
--key datasource-type --value kingbasees \
--key kingbase-dbname --value target_db
```
*预期结果*：目标端连接信息配置完成。

### 4.4 数据过滤与转换策略配置
为避免全量同步带来的性能压力，需配置同步范围及异构兼容参数。

**步骤7：配置同步范围**
指定仅同步特定数据库或表。
```bash
kfs config set --name sync_instance_01 \
--key property=replicator.filter.dbselector.db --value flysync \
--key property=replicator.filter.replicate.do --value flysync.*
```
*预期结果*：KFS仅监听 `flysync` 库下的表变更。

**步骤8：配置异构兼容与过滤**
MySQL到KES同步时，建议开启异构主库支持以避免乱码，并配置大小写转换。
```bash
kfs config set --name sync_instance_01 \
--key enable-heterogeneous-master --value true \
--key svc-remote-filters --value casetransform:true
```
*预期结果*：字符串乱码风险降低，大小写转换过滤器生效。

## 5. 验证测试

### 5.1 链路连通性验证
**步骤9：测试数据库连接**
```bash
kfs test-connection --name sync_instance_01 --type source
kfs test-connection --name sync_instance_01 --type target
```
*预期结果*：两端均返回 `Connection Successful`。

### 5.2 数据同步功能验证
**步骤10：启动同步并监控**
```bash
kfs start-sync --name sync_instance_01
```
在源库 `flysync` 表中插入一条测试数据，观察目标库是否实时出现。同时，通过KFS管控平台的全链路监控界面，查看同步延迟及吞吐量指标。

*预期结果*：目标库数据与源库保持一致，监控面板显示同步任务状态为 `Active`。

## 6. 常见问题 (FAQ)

### Q：KFS 管控平台支持哪些元信息数据库？安装时如何选择？
A：支持 KES 和 MySQL。根据现有数据库基础设施选择，若已有 KES 可复用，否则可选用 MySQL。

### Q：源端为 MySQL 时，`serverId` 配置有何特殊要求？
A：源端 MySQL 节点的 `serverId` 必须唯一，需在配置中显式指定或确保 MySQL 全局唯一，避免冲突导致同步异常。

### Q：如何配置 KFS 仅同步特定数据库或表？
A：使用 `property=replicator.filter.dbselector.db` 指定数据库名，使用 `property=replicator.filter.replicate.do` 指定具体表（如 `flysync.*`）。

### Q：MySQL 同步到 KES 出现乱码怎么办？
A：异构同步时，建议开启 `enable-heterogeneous-master=true` 以避免 MySQL 解析字符串乱码问题，并检查 `svc-remote-filters` 中的大小写转换配置。

### Q：同步链路断开后，KFS 会自动重连吗？如何配置？
A：默认可能开启重连，若需关闭可设置 `repl_auto_recovery_max_attempts=0`。通常建议保留默认以增强高可用性。

## 7. 最佳实践

💡 **建议**：在生产环境中，务必启用KFS的**全链路监控**功能。通过监控面板实时观察同步延迟和吞吐量，一旦超过阈值（如延迟>1秒），及时介入排查，避免数据不一致问题扩大。

💡 **建议**：对于大规模数据同步，建议先进行小范围表结构的同步验证，确认过滤规则（`replicate.do`）无误后，再全量开启，以降低配置错误导致的数据污染风险。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
