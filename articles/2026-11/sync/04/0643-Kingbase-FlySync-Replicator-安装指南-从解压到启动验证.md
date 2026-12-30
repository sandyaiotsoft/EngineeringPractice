# Kingbase FlySync Replicator 安装指南：从解压到启动验证

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)中 Replicator 组件的安装与基础启动。适用环境为 Linux 操作系统，且目标节点已部署好源端 KFS 环境。Replicator 作为数据同步的核心组件，其安装过程相对独立但依赖源端配置，**必须与 Client 部署在同一台机器、同一系统账户下**，以确保通信效率并简化权限管理。

## 1. 环境准备与前置约束

在开始安装前，必须确认部署位置约束。Replicator 不需要也不建议单独部署在新机器上，**它必须与 Client 部署在同一台机器上，且使用同一个系统账户**。这种同机部署模式能显著降低网络延迟，避免跨机器的防火墙配置复杂性。

系统依赖方面，需确保目标服务器已安装 JDK 1.8 环境。虽然不同文档对具体依赖包的描述可能略有差异，但 JDK 1.8 是 KFS 运行的基础要求。此外，部分场景可能涉及 Ruby 环境，请根据实际组件需求确认。

⚠️ **关键前置配置**：在解压 Replicator 之前，必须先在源端 KFS 的 `flysync.ini` 配置文件中添加日志代理参数。这是 Replicator 能够正确连接源端并获取日志流的关键。

请检查源端 `flysync.ini` 是否包含以下参数：
- `proxyLogDir`：指定日志代理的目录路径。
- `proxyClientRmiPort`：指定 RMI 通信端口。

若缺少这些配置，Replicator 启动后可能无法建立与源端的连接，导致同步失败。

版本一致性是另一个硬性约束。**Replicator 的版本必须与源端 KFS 的版本严格一致**。建议下载 C4 版本的安装包，并确保其与源端的构建号或大版本匹配。版本不匹配会导致协议解析错误，进而引发同步中断。

## 2. 安装部署步骤

### 2.1 解压安装包

首先，将 Replicator 的压缩文件上传至目标服务器。建议使用具有读写权限的系统账户进行操作。

```bash
# 假设安装包为 flysync-replicator.tar.gz
tar -zxvf flysync-replicator.tar.gz
```

**预期结果**：当前目录下生成 `flysync-replicator` 目录。
**验证方法**：执行 `ls -ld flysync-replicator`，确认目录存在且当前用户拥有读写执行权限。

### 2.2 配置 JDBC 驱动

Replicator 需要连接数据库以解析日志，因此必须配置对应的 JDBC 驱动。以金仓数据库（KingbaseES）为例，需将驱动 JAR 包拷贝至 Replicator 的 `lib` 目录。

```bash
# 执行拷贝命令，确保驱动文件存在于 lib 目录下
cp extensions/jdbc/kingbase8-8.6.0.jar flysync-replicator/lib/
```

**预期结果**：`flysync-replicator/lib/` 目录下存在 `kingbase8-8.6.0.jar` 文件。
**验证方法**：执行 `ls flysync-replicator/lib/kingbase8-8.6.0.jar`，确认文件存在。

### 2.3 上传 License 文件

KFS 的同步服务需要合法的 License 才能启动。请将 License 文件（通常为 `license.dat` 或类似名称）上传至同步服务的安装目录。

⚠️ **警告**：License 缺失或过期将导致服务无法启动，或同步功能受限。请确保 License 文件权限正确，通常建议设置为仅安装用户可读。

**预期结果**：安装目录或指定配置目录下存在有效的 License 文件。
**验证方法**：检查文件是否存在且非空。

### 2.4 启动服务

完成上述配置后，即可启动 Replicator 服务。根据部署环境的不同，启动方式可能为执行启动脚本或通过 Systemd 管理。

```bash
# 进入安装目录
cd flysync-replicator

# 执行启动命令（具体脚本名称可能因版本而异，常见为 start.sh 或 replicator.sh）
./start.sh
```

**预期结果**：进程启动，无报错退出，后台进程正常运行。
**验证方法**：执行 `ps -ef | grep replicator`，确认进程存在。

## 3. 验证测试

启动完成后，必须通过多种方式验证 Replicator 是否成功运行。

### 3.1 命令行状态检查

使用 KFS 提供的命令行工具 `fsrepctl` 检查服务状态。

```bash
fsrepctl status
```

**预期结果**：输出信息中包含 `state: online`。
**验证方法**：确认状态字段为 `online`。若显示 `offline` 或 `error`，则启动失败。

### 3.2 Web 控制台验证

登录 KFS 的 Web 管理控制台，查看 Replicator 实例的详细状态。

**预期结果**：在控制台实例列表中，对应 Replicator 实例的状态显示为 `online` 或 `running`。
**验证方法**：刷新控制台页面，确认状态图标或文字显示正常。

### 3.3 日志检查

检查 Replicator 的运行日志，确认无严重错误。

**预期结果**：日志文件中无 `Fatal` 或 `Error` 级别的报错信息。
**验证方法**：查看 `logs/replicator.log` 或相关日志文件，搜索关键字 `ERROR` 或 `Exception`。

## 4. 常见问题

### Q: 启动后状态不是 online？
**A:** 请检查以下三点：1. License 是否有效；2. 源端 `flysync.ini` 中的日志代理参数（`proxyLogDir`, `proxyClientRmiPort`）是否配置正确；3. JDBC 驱动路径是否正确。

### Q: 版本不匹配报错？
**A:** 确保 Replicator 版本与源端 KFS 版本完全一致。建议重新下载与源端构建号匹配的 C4 版本安装包。

### Q: 找不到 JDBC 驱动？
**A:** 确认 `kingbase8-8.6.0.jar` 已正确拷贝至 `flysync-replicator/lib` 目录，且文件名与配置中指定的一致。

### Q: 权限拒绝？
**A:** 确认当前用户拥有安装目录的读写执行权限，且 Replicator 与 Client 为同一用户。

### Q: 日志代理连接失败？
**A:** 检查源端 `proxyClientRmiPort` 是否被防火墙拦截，确认 `proxyLogDir` 路径存在且当前用户有写入权限。

## 5. 最佳实践

💡 **建议**：始终维护源端与 Replicator 版本的一致性，避免升级时出现兼容性问题。

💡 **建议**：合理配置 `proxyLogDir`，避免日志文件过大影响磁盘空间，建议定期清理或配置日志轮转。

💡 **建议**：坚持“同机同账户”部署原则，简化权限管理和故障排查路径。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
