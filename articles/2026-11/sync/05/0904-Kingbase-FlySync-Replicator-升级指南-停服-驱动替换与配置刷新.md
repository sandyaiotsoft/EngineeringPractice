# Kingbase FlySync Replicator 升级指南：停服、驱动替换与配置刷新

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b3f0332a-cc11-4968-a419-2d11f75675cf.webp)


本文档旨在指导运维工程师和数据库管理员完成**[电科金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）**中 Replicator 组件的版本升级。KFS 作为企业级异构数据同步平台，其 Replicator 组件负责核心的数据抽取与推送任务。升级操作涉及服务停启、驱动替换及配置刷新，**操作过程中必须严格遵循“先停服、后替换、再更新、最后启动”的顺序**，以避免因驱动不匹配或配置未刷新导致同步链路中断。本指南适用于已部署 KFS 并需进行版本迭代或兼容性修复的场景。

## 操作目标与适用环境

本次升级操作针对 KFS 的 Replicator 组件。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，广泛应用于在线迁移和实时同步场景。升级的主要目标是确保 Replicator 能够正确加载新版 JDBC 驱动，以适配新的数据库兼容模式（如 SQL Server、Oracle、MySQL 等），并通过 `fspm update` 命令同步最新的配置参数。

**适用环境**：
- **操作系统**：Linux（CentOS/RedHat 等）或 Windows Server。
- **运行环境**：必须预先安装 JDK 1.8 和 Ruby 环境。注意，部分 Linux 发行版默认的 OpenJDK 可能导致兼容性问题，建议使用 Oracle JDK 1.8。
- **权限要求**：执行升级的用户需拥有 KFS 安装目录的读写权限，以及操作系统层面的服务管理权限（如 systemctl）。

## 环境准备与前置检查

在开始升级前，必须确保运行环境满足 KFS 的基础依赖要求，并备份现有配置以防升级失败。

1. **检查 JDK 版本**
   执行以下命令确认 JDK 版本：
   ```bash
   java -version
   ```
   预期结果：输出应包含 `version "1.8.x"`。若版本不符，请先安装 JDK 1.8 并配置 `JAVA_HOME` 环境变量。

2. **备份现有配置与数据**
   **⚠️ 警告：以下操作涉及文件复制，若操作失误可能导致同步服务无法启动。**
   备份 Replicator 的安装目录及配置文件：
   ```bash
   cp -r /opt/kfs/install/flysync-replicator /opt/kfs/install/flysync-replicator.bak
   cp /opt/kfs/install/flysync.ini /opt/kfs/install/flysync.ini.bak
   ```

3. **获取新版本安装包**
   从官方渠道获取最新版本的 KFS 安装包，并确认其 MD5 校验值与官方发布一致。

## 安装部署步骤

### 3.1 停止服务与注销系统服务

升级前必须完全停止 Replicator 服务。如果服务已注册为操作系统服务（如 Linux 的 systemd 服务），需先注销。

1. **停止 Replicator 服务**
   使用 `fsrepctl` 命令停止服务：
   ```bash
   fsrepctl stop
   ```
   预期结果：命令无报错输出，或提示服务已停止。

2. **注销系统服务（若适用）**
   若之前注册了系统服务，需执行注销命令（以 Linux systemd 为例）：
   ```bash
   systemctl stop flysync-replicator
   systemctl disable flysync-replicator
   rm /etc/systemd/system/flysync-replicator.service
   systemctl daemon-reload
   ```
   预期结果：服务状态变为 inactive，且不再随系统启动自启。

### 3.2 解压新版本包与驱动替换

1. **解压新版本包**
   将新的安装包解压到临时目录：
   ```bash
   tar -zxvf KFS_Replicator_Latest.tar.gz -C /tmp/kfs_new
   ```

2. **替换 JDBC 驱动包**
   KFS 的 Replicator 需要根据目标数据库的兼容模式加载对应的 JDBC 驱动。驱动包位于新版本包的 `extension/jdbc` 目录下。

   **关键步骤**：根据目标数据库类型，从 `/tmp/kfs_new/extension/jdbc` 目录中拷贝对应的 JAR 包到 Replicator 的 `lib` 目录。

   例如，若目标端为 SQL Server 兼容模式，需拷贝相应的 SQL Server JDBC 驱动：
   ```bash
   cp /tmp/kfs_new/extension/jdbc/sqlserver-jdbc-driver.jar /opt/kfs/install/flysync-replicator/lib/
   ```
   **注意**：若目标端为 Oracle、MySQL 或其他数据库，请对应拷贝其专用的 JDBC 驱动 JAR 包。**严禁**混用不同数据库类型的驱动，否则会导致连接失败。

### 3.3 执行 `fspm update` 配置同步

替换驱动后，必须执行 `fspm update` 命令以更新内部配置缓存，确保 Replicator 加载新的驱动和配置项。

```bash
fspm update
```
预期结果：命令执行完毕，无 ERROR 级别日志输出。该命令会读取 `flysync.ini` 及新的驱动配置并写入内部状态。

### 3.4 启动服务与验证

1. **启动 Replicator 服务**
   ```bash
   fsrepctl start
   ```
   预期结果：服务启动成功，无报错。

2. **验证服务状态**
   使用以下命令检查服务状态：
   ```bash
   fsrepctl status
   ```
   预期结果：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 配置步骤：关键驱动路径与兼容性说明

在 `flysync.ini` 中，无需手动修改驱动路径，KFS 的 `fspm update` 机制会自动识别 `lib` 目录下的驱动。但需确保 `flysync.ini` 中的 `datasource-type` 与实际加载的驱动类型一致。

```ini
[mysql_master]
role=master
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 其他配置项...

[kes_slave]
role=slave
datasource-type=kingbase
# 其他配置项...
```
**验证方法**：启动后，查看 `replicator-user.log`，确认无 `ClassNotFoundException` 或 `Driver not found` 相关错误。

## 验证测试

升级完成后，需进行连通性验证，确保同步链路正常。

1. **检查同步任务状态**
   登录管控平台或通过命令行检查同步任务状态：
   ```bash
   fsrepctl task-status
   ```
   预期结果：任务状态应为 `RUNNING`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。

2. **数据一致性校验**
   在源端和目标端执行少量测试数据的插入与更新，观察是否实时同步。
   **💡 建议**：升级后首次全量同步或增量同步前，建议先进行小规模数据验证，确认驱动兼容性无误后再恢复全量业务流量。

## 常见问题

### Q：升级 Replicator 前是否需要完全停止所有同步任务？
A：是的。必须完全停止 Replicator 服务，否则正在运行的进程可能锁定旧版 JAR 包，导致替换失败或启动时报错。

### Q：如果 Replicator 已注册为系统服务，升级前必须执行什么特殊操作？
A：必须先执行 `systemctl stop` 停止服务，并执行 `systemctl disable` 及删除服务文件注销系统服务。升级完成并验证无误后，再重新注册系统服务。

### Q：使用 SQL Server 兼容模式时，应该拷贝哪个具体的 JDBC JAR 包到 lib 目录？
A：应拷贝新版本包中 `extension/jdbc` 目录下与 SQL Server 兼容的 JDBC 驱动 JAR 包（通常为 `mssql-jdbc-*.jar`）。具体文件名随版本变化，请以实际目录内容为准。

### Q：执行 `fspm update` 命令失败通常是什么原因？
A：常见原因包括：1. 当前用户无安装目录写权限；2. `flysync.ini` 格式错误；3. 依赖的 JDK 环境未正确配置。请检查日志 `fsrepsvc.log` 获取详细错误信息。

### Q：升级后如何快速验证 Replicator 是否已加载新版驱动并正常运行？
A：执行 `fsrepctl status` 查看状态是否为 `ONLINE`，并检查 `replicator-user.log` 中是否有驱动加载成功的日志，同时观察同步延迟指标是否正常。

## 最佳实践

1. **灰度升级**：在生产环境大规模升级前，建议在测试环境或单节点环境中先进行升级验证，确认驱动兼容性和配置无误。
2. **保留旧版备份**：升级前务必完整备份 `flysync-replicator/lib` 目录和 `flysync.ini` 文件，以便在升级失败时快速回退。
3. **监控同步延迟**：升级启动后，密切监控 `appliedLatency` 指标，确保数据同步延迟在可接受范围内。若延迟异常升高，需检查网络及数据库负载。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
