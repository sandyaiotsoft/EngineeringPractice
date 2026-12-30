# Kingbase FlySync异地实时同步：环境部署与参数配置实操

本文档旨在为运维工程师和DBA提供一份**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**的实操部署指南。KFS是一款基于物理日志解析技术的异构数据同步工具，支持MySQL、PostgreSQL、Oracle等源数据库向KingbaseES（KES）的实时增量同步。本文聚焦于Linux环境下的安装、关键参数配置及服务验证，确保读者能“跟着做就能跑通”异地容灾或数据迁移链路。

## 1. 操作目标与环境准备

### 1.1 本文档适用场景与目标
本指南适用于**同城/异地容灾**、**数据库平滑升级替换**以及**数据集中共享**场景。核心目标是完成KFS组件（Manager、Console、Replicator）的安装，并配置源端（如MySQL）与目标端（如KES）的连接参数，实现数据从源库到目标库的实时同步。

### 1.2 系统环境与前置依赖检查清单
在开始部署前，请确认服务器满足以下基础条件：
- **操作系统**：主流Linux发行版（如CentOS 7+、Ubuntu 18.04+）。
- **网络连通性**：KFS服务器需能访问源数据库和目标数据库的网络端口。
- **数据库前置要求**：
  - 若源端为MySQL，**必须开启binlog**且格式为ROW模式。
  - 若源端为Oracle，需开启归档日志并配置 supplemental log。
  - 目标端KES需创建好用于接收同步数据的数据库实例。

> **注意**：具体硬件配置（CPU/内存）及操作系统兼容性矩阵建议向厂商确认，不同版本可能有差异。

## 2. 安装部署实操

### 2.1 安装介质准备与解压
从官方渠道获取KFS安装包（通常为tar.gz或rpm格式）。以tar.gz为例，执行以下操作：

```bash
# 创建安装目录
mkdir -p /opt/kfs
cd /opt/kfs

# 解压安装包（假设文件名为 kfs-installer.tar.gz）
tar -zxvf kfs-installer.tar.gz
```

**预期结果**：目录下出现`install.sh`脚本及相关依赖文件。

### 2.2 执行安装
KFS提供图形化安装程序。若服务器无桌面环境，需通过X11转发或VNC连接执行图形安装，或寻找静默安装参数文件（具体静默参数需参考对应版本的安装手册）。

```bash
# 赋予执行权限
chmod +x install.sh

# 启动图形化安装向导
./install.sh
```

**预期结果**：弹出安装向导界面，引导选择安装路径、组件（Manager, Console, Replicator）及端口配置。

### 2.3 安装后目录结构确认
安装完成后，检查关键目录是否存在，确保组件完整：

```bash
ls -l /opt/kfs/bin/
ls -l /opt/kfs/conf/
```

**预期结果**：`bin`目录下包含`manager`、`console`、`replicator`等可执行文件；`conf`目录下包含配置文件。

## 3. 关键配置步骤（源端与目标端）

KFS的核心在于配置文件中的连接参数。配置文件通常位于`/opt/kfs/conf/`目录下，不同角色（Master/Slave）对应不同文件。

### 3.1 源端配置示例（以 MySQL 为例）
在源端KFS服务的配置文件中，需指定源数据库的连接信息及同步范围。

```ini
# 源端配置片段 (replicator-master.conf)
[replicator]
role=master
members=DB_HOST

# 源数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=kfs_sync_user
replication-password=REDACTED
datasource-type=mysql
datasource-version=5.7

# 同步范围控制
property=replicator.filter.replicate.do=flysync.*

# 避免MySQL字符串乱码
enable-heterogeneous-master=true

# RMI与KUFL端口
rmi-port=11000
kufl-port=3112
```

**预期结果**：配置文件中IP、端口、用户名密码准确无误，`datasource-type`正确标识为mysql。

### 3.2 目标端配置示例（以 KingbaseES 为例）
在目标端KFS服务的配置文件中，需指定KES的连接信息及角色。

```ini
# 目标端配置片段 (replicator-slave.conf)
[replicator]
role=slave
members=DB_HOST

# 目标数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sysdba
replication-password=REDACTED
datasource-type=kingbase
kingbase-dbname=target_db

# KUFL端口（需与源端配置一致或按实际规划）
kufl-port=3112
```

**预期结果**：`kingbase-dbname`指向KES中已存在的数据库，`replication-user`拥有该库的写入权限。

### 3.3 全局参数与角色分配注意事项
- **端口冲突**：KFS默认HTTP端口为8089（Console），HTTPS为8088，Manager HTTP为8090。若端口被占用，需在安装或配置阶段修改。
- **ServerId唯一性**：若源端为MySQL集群，需确保`property=replicator.extractor.dbms.serverId`在各节点唯一。
- **⚠️警告**：修改`repl_auto_recovery_max_attempts`等参数需谨慎，错误配置可能导致同步中断后无法自动恢复。

## 4. 服务启动与验证测试

### 4.1 启动 KFS 核心服务
依次启动Manager、Console和Replicator服务。

```bash
# 启动Manager（服务中心）
/opt/kfs/bin/manager start

# 启动Console（管控平台）
/opt/kfs/bin/console start

# 启动Replicator（同步程序）
/opt/kfs/bin/replicator start
```

**预期结果**：各服务启动无报错，进程列表中可见对应进程。

### 4.2 验证数据库连接状态
通过管控平台或命令行工具验证KFS与源/目标数据库的连接。

```bash
# 检查服务状态
/opt/kfs/bin/manager status

# 或通过Console Web界面登录
# 访问 http://<KFS_IP>:8089
```

**预期结果**：在Console界面中，源端和目标端的状态显示为“已连接”或“正常”，无认证失败报错。

### 4.3 端到端实时同步链路验证
1. 在Console中创建同步任务，选择源表和目标表。
2. 启动任务，观察初始数据搬迁进度。
3. 在源端MySQL插入一条测试数据。
4. 在目标端KES查询该表，确认数据是否同步到达。

**预期结果**：测试数据在**亚秒级**内出现在目标库中，且事务完整性得到保证。

## 5. 常见问题排查 (FAQ)

### Q：KFS 对源端数据库有什么前置要求？
A：源端必须开启物理日志（MySQL binlog，Oracle Archive Log），且日志格式需支持行级变更捕获（如MySQL binlog_format=ROW）。具体兼容性建议联系厂商确认。

### Q：安装 KFS 的服务器最低 CPU 和内存配置要求是多少？
A：知识库未提供统一的最低硬件标准，具体配置需根据同步数据量和并发数评估。一般建议参考厂商提供的最佳实践配置。

### Q：配置文件中 `datasource-type` 对于 MySQL 和 KingbaseES 分别填什么值？
A：根据配置规范，MySQL通常标识为`mysql`，KingbaseES标识为`kingbase`。具体枚举值请以实际版本文档为准。

### Q：如何验证 KFS 服务是否已经成功启动并监听端口？
A：使用`netstat -tlnp | grep <端口号>`或`ss -tlnp | grep <端口号>`检查默认端口（如8089, 8090, 3112）是否处于LISTEN状态。

### Q：如果在同步过程中发生网络中断，KFS 支持断点续传吗？如何配置？
A：KFS支持断点续传和节点故障自动恢复。通常无需额外配置，只需确保`repl_auto_recovery_max_attempts`参数设置合理（默认或0表示关闭手动重试，依赖自动恢复机制）。

## 6. 最佳实践与建议

💡 **建议**：在生产环境中，**务必启用数据一致性比对服务（Compare Service）**。KFS支持数据一致性比对和修复，建议在同步初期或定期运行比对任务，确保源端与目标端数据完全一致，避免因网络抖动或解析错误导致的数据偏差。

💡 **建议**：对于大数据量场景，**合理配置同步拓扑**。一对一同步适合简单容灾，一对多或多对一适合数据分发。避免在单节点上承载过多同步任务，以保障**亚秒级**同步性能的稳定。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
