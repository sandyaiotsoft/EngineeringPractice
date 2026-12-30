# 电科金仓异构数据同步软件Kingbase FlySync（简称KFS）SSL加密配置指南

本文旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的SSL加密配置，确保异构数据源与KFS实例间的数据传输安全。操作环境需满足JDK 1.8基础要求，涉及RMI端口（默认11000）与KUFL端口（默认3112）的网络连通性检查。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是**在KFS环境中启用SSL加密传输**，通过配置JKS密钥库和信任库文件，防止敏感数据在同步链路中被窃听或篡改。配置完成后，KFS实例将使用加密通道与源端及目标端数据库进行通信。

### 1.2 环境要求与前置检查
在执行证书生成前，请确认以下前置条件：
- **JDK环境**：服务器需安装JDK 1.8，确保`keytool`命令可用。
- **端口检查**：确认KFS实例的RMI端口（默认11000）和KUFL端口（默认3112）未被其他进程占用。
- **权限要求**：操作用户需具备对KFS安装目录的读写权限，以及生成证书文件的目录权限。

## 2. 证书生成与安装实操

### 2.1 生成JKS密钥库 (Keystore)
密钥库用于存储KFS实例的私钥和证书。请在服务器终端执行生成命令，创建名为`flysync_keystore.jks`的文件。
- **预期结果**：当前目录下生成`flysync_keystore.jks`文件。

```bash
# 生成密钥库命令示例
keytool -genkeypair -alias flysync -keyalg RSA -keystore flysync_keystore.jks -keysize 2048
```
⚠️ **警告**：生成过程中会提示输入密钥库密码和姓名信息，请妥善记录密码，后续配置需使用相同密码。

### 2.2 导出服务器证书 (Server Certificate)
从密钥库中导出公钥证书，以便后续构建信任库。
- **预期结果**：生成`server.cer`文件。

```bash
# 导出证书命令示例
keytool -export -alias flysync -keystore flysync_keystore.jks -file server.cer
```

### 2.3 生成信任库 (Truststore)
信任库用于存放受信任的证书。需将导出的服务器证书导入到新的信任库文件中。
- **预期结果**：生成`flysync_truststore.ts`文件。

```bash
# 生成信任库并导入证书命令示例
keytool -import -alias flysync -file server.cer -keystore flysync_truststore.ts
```

### 2.4 证书文件部署验证
将生成的`flysync_keystore.jks`和`flysync_truststore.ts`文件复制到KFS实例的配置目录或指定路径。
- **验证方法**：执行`ls -l flysync_keystore.jks flysync_truststore.ts`，确认文件存在且属主正确。

## 3. KFS SSL配置应用

### 3.1 配置文件定位
KFS的HA集群配置主要涉及`config.properties`文件，该文件位于HA包的`conf`目录下。
- **关键路径**：`<install-directory>/ha/conf/config.properties`

### 3.2 SSL参数配置框架（通用）
由于具体SSL启用参数可能随版本迭代调整，**建议在`config.properties`中查找SSL相关配置项**。通常需配置密钥库路径、信任库路径及对应密码。
- **配置示例框架**：
```properties
# 示例：配置密钥库与信任库路径（具体参数名请参照官方文档）
ssl.keystore.path=/path/to/flysync_keystore.jks
ssl.truststore.path=/path/to/flysync_truststore.ts
ssl.keystore.password=<密钥库密码>
ssl.truststore.password=<信任库密码>
```
⚠️ **警告**：严禁在配置文件中明文硬编码高权限密码，建议通过环境变量或加密配置文件管理敏感信息。

### 3.3 配置生效检查
修改配置后，需重启KFS同步服务以加载新证书。
- **验证方法**：执行`fsrepctl services`，确认服务状态为`state: ONLINE`。

## 4. 验证测试

### 4.1 服务启动验证
启动KFS服务后，检查日志文件`fsrepsvc.log`。
- **预期结果**：日志中无SSL握手失败的错误记录，且能看到服务正常启动的提示。

### 4.2 加密连接测试
通过源端或目标端数据库发起同步任务，观察数据同步状态。
- **验证方法**：执行`fsrepctl -service <服务名> status`，确认`appliedLastSeqno`持续增长且`appliedLatency`在正常范围内，表明加密通道传输正常。

## 5. 常见问题与最佳实践

### 5.1 常见问题排查

### Q：KFS SSL加密配置是否依赖特定版本的JDK？
A：是的，证据指出需要JDK 1.8环境。请确保服务器JDK版本兼容，否则证书生成或加载可能失败。

### Q：生成JKS密钥库时，密码设置有哪些安全建议？
A：建议使用强密码，避免使用默认或简单密码，并在配置文件中妥善保护密码文件权限，防止未授权访问。

### Q：如果KFS实例默认RMI端口（11000）被占用，如何修改？
A：在`config.properties`中修改`rmi-port`参数为可用端口，并重启服务。同时需确保防火墙允许新端口通信。

### Q：SSL证书过期后，KFS连接会如何表现？
A：连接将失败或报错。需重新生成并部署新证书，更新配置后重启服务以恢复加密连接。

### Q：如何确认KFS当前使用的是SSL加密连接？
A：通过查看KFS服务启动日志，寻找SSL握手成功的相关日志信息，或使用网络抓包工具验证端口通信内容是否加密。

### 5.2 运维最佳实践

💡 **建议**：定期监控SSL证书的有效期，在证书过期前完成轮换，避免业务同步中断。同时，**确保密钥库和信任库文件的访问权限严格限制**，仅允许KFS运行用户读取，提升整体安全性。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
