# Kingbase FlySync 向 Kafka 同步性能调优指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师针对电科金仓异构数据同步软件 [Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）同步至 Apache Kafka 目标端的场景进行性能调优。通过调整传输缓冲区、入库确认机制及压缩算法，优化高吞吐场景下的延迟与资源占用。

**适用环境**：KFS 作为数据同步工具，将源端数据实时同步至 Kafka 集群。
**适用版本**：KFS 企业版（支持 Kafka 2.1.0/2.4.0 及以上版本）。

## 1. 操作目标与环境准备

### 1.1 优化目标
KFS 向 Kafka 同步时，默认配置侧重于数据安全性与兼容性，但在高并发或大数据量场景下可能成为瓶颈。本次调优的核心目标是：
1. **降低网络 I/O 开销**：通过压缩算法优化传输体积。
2. **提升入库吞吐量**：通过调整确认机制（Ack）和发送延迟（Linger），减少等待时间。
3. **优化内存与缓冲区**：根据数据块大小调整 Kufl 缓冲区，防止内存溢出或传输阻塞。

### 1.2 适用环境与版本限制
KFS 支持将多种主流关系型数据库、开源数据库及云数据库的数据同步至 Kafka。
- **Kafka 版本支持**：需确保目标 Kafka 集群版本在 KFS 支持矩阵范围内（如 2.1.0/2.4.0 等）。
- **功能版本限制**：部分高级特性（如心跳 Kufl 过滤）有特定版本要求，操作前请确认当前 KFS 版本。

## 2. 传输参数调优：解决数据阻塞与内存溢出

KFS 内部使用 Kufl 作为数据交换格式。针对不同的数据量级，需差异化调整缓冲区参数。

### 2.1 大 Kufl 数据场景：缓冲区与协议调整
当同步的数据块（Kufl）体积较大时，默认缓冲区可能导致频繁的网络交互或内存压力。

**操作步骤**：
1. 编辑 `flysync.ini` 配置文件。
2. 调整 `replicator.store.kufl.bufferSize`：
   - 默认值：131072
   - **建议值：1310720**（增大 10 倍，减少碎片化传输）
3. 调整 `replicator.kufl.protocol.buffer_size`：
   - 默认值：10
   - **建议值：1**（降低协议层缓冲，适配大数据块传输）

```ini
# flysync.ini 配置示例
[replicator]
replicator.store.kufl.bufferSize=1310720
replicator.kufl.protocol.buffer_size=1
```

**预期结果**：大体积数据同步时，网络包数量减少，单次传输效率提升。

### 2.2 小 Kufl 数据场景：全局缓冲适配
若同步的数据多为小碎片（小 Kufl），过大的缓冲区会占用不必要的内存。

**操作步骤**：
1. 根据服务器可用内存大小，调整全局缓冲参数。
2. 修改 `replicator.global.buffer.size`：
   - **示例值：100**（请根据实际内存资源灵活调整，非固定值）

```ini
# flysync.ini 配置示例
[replicator]
replicator.global.buffer.size=100
```

**预期结果**：内存占用更合理，避免小数据场景下的资源浪费。

## 3. 入库参数调优：降低延迟与网络开销

此部分涉及数据写入 Kafka 时的确认机制与压缩策略，对延迟影响显著。

### 3.1 确认机制（Ack）优化
KFS 默认要求所有副本确认（`all`），这在 Kafka 集群负载高或网络抖动时会导致同步延迟激增。

**操作步骤**：
1. 修改 `replicator.applier.dbms.requireacks`。
2. **建议值**：
   - **`1`**：仅等待主机确认（推荐，平衡性能与可靠性）。
   - **`0`**：不等待确认，立即发送（最高性能，但存在数据丢失风险，仅限高容错场景）。

```ini
# flysync.ini 配置示例
[replicator]
replicator.applier.dbms.requireacks=1
```

### 3.2 发送延迟（Linger）与压缩算法优化
默认配置下，KFS 会等待短暂时间以凑满一批数据发送，且默认无压缩。

**操作步骤**：
1. 修改 `replicator.applier.dbms.lingerMs`：
   - 默认值：1
   - **建议值：0**（立即发送，消除批次等待延迟）
2. 修改 `replicator.applier.dbms.compressionType`：
   - 默认值：none
   - **建议值：lz4**（LZ4 压缩算法 CPU 开销极低，能显著降低网络带宽占用）

```ini
# flysync.ini 配置示例
[replicator]
replicator.applier.dbms.lingerMs=0
replicator.applier.dbms.compressionType=lz4
```

**预期结果**：同步延迟显著降低，网络带宽使用率下降。

### 3.3 Static 参数修改注意事项
**注意**：`replicator.applier.dbms.requireacks` 属于 **Static 参数**。
- **禁止**：直接修改 `flysync.ini` 中的该参数通常**不会生效**，甚至可能导致服务启动报错或配置被忽略。
- **正确做法**：请遵循官方文档指引，通过动态配置方式或重启服务来应用此参数。若需修改，请确认当前版本支持的热更新方式，或执行完整重启。

## 4. 高级特性配置：减少无效数据同步

KFS 支持过滤心跳 Kufl，避免无业务意义的心跳数据涌入 Kafka Topic，减轻集群存储与网络压力。

### 4.1 心跳 Kufl 过滤配置
**适用版本**：V2R2C4 0509 之后的版本。

**操作步骤**：
1. 在 `flysync.ini` 中启用心跳过滤。
2. 设置 `replicator.applier.dbms.enableCataLog=false`。

```ini
# flysync.ini 配置示例
[replicator]
replicator.applier.dbms.enableCataLog=false
```

**预期结果**：Kafka Topic 中不再接收心跳类 Kufl，无效数据量减少，存储成本降低。

## 5. 验证测试：确认调优效果

调优后需通过状态监控验证配置是否生效及性能是否改善。

### 5.1 配置生效验证
1. 重启 KFS 服务（若涉及 Static 参数修改，必须重启）。
2. 使用 `fsrepctl` 命令检查服务状态。

```bash
# 检查服务状态
fsrepctl services
```

**预期结果**：
- 看到 `state: ONLINE`。
- 若使用 `fsrepctl -service <服务名> status`，同样应看到 `state: ONLINE`。
- 检查日志 `fsrepsvc.log` 或 `replicator-user.log` 无配置报错。

### 5.2 性能指标观察
1. 监控 Kafka 集群的 **网络流入带宽**：启用 LZ4 后，带宽占用应低于未压缩状态。
2. 监控 KFS 的 **同步延迟**：观察 `appliedLatency` 指标，调优后延迟波动应减小。
3. 观察 **吞吐量**：在相同源端数据生成速率下，KFS 的 `appliedLastSeqno` 增长应更平稳，无长时间停滞。

**注意**：具体吞吐量提升幅度取决于网络环境与 Kafka 集群负载，建议结合版本/组件确认实际效果，不承诺固定百分比提升。

## 6. 常见问题与最佳实践

### 6.1 高频问题解答

**Q：`replicator.applier.dbms.requireacks` 参数可以直接在 `flysync.ini` 中修改吗？**
A：**不可以**。该参数属于 Static 类型，**不能在 ini 配置文件中直接修改**。请遵循官方指引通过正确的动态配置方式或重启服务生效，直接修改 ini 可能导致配置不生效或启动报错。

**Q：我的数据 Kufl 非常大，应该优先调整哪个参数？**
A：应优先调整 `replicator.store.kufl.bufferSize`，将其从默认的 131072 调整为 1310720，同时调整 `replicator.kufl.protocol.buffer_size` 从 10 调整为 1，以匹配大数据量的传输需求。

**Q：开启 LZ4 压缩会影响 CPU 性能吗？**
A：LZ4 以极低的 CPU 开销提供高压缩率。在 KFS 配置中建议将 `replicator.applier.dbms.compressionType` 设为 `lz4`，主要目的是降低网络 I/O 开销，通常对整体同步延迟有正面影响。

**Q：我想过滤掉心跳 Kufl，我的 KFS 版本需要满足什么条件？**
A：该功能 (`replicator.applier.dbms.enableCataLog=false`) 仅适用于 **V2R2C4 0509 之后** 的版本。请检查您的版本信息，若版本过低则不支持此特性。

**Q：将 `requireacks` 改为 `0` 会导致数据丢失吗？**
A：改为 `0` 意味着“不等待确认，立即发送”，这会最大化吞吐量，但会牺牲部分可靠性。如果网络不稳定或 Kafka 集群负载高，建议先测试改为 `1`（仅主机确认）作为平衡点。

### 6.2 调优最佳实践

💡 **建议**：在生产环境执行调优前，务必在测试环境进行验证。
1. **渐进式调整**：不要一次性将所有参数改为极限值。建议先调整 `lingerMs` 和 `compressionType`，观察效果后再调整缓冲区大小。
2. **监控先行**：调优前记录当前的 `appliedLatency` 和 `appliedLastSeqno` 基线，以便对比调优效果。
3. **关注 Static 参数**：涉及 `requireacks` 等 Static 参数时，务必确认修改方式（重启 vs 热更新），避免服务中断时间超出预期。
4. **版本兼容性**：不同版本的 KFS 对 Kafka 的支持细节可能不同，具体兼容性建议向厂商确认。

---

[本组目录](./README.md) · [数据同步与异构集成](../README.md) · [金仓数据库工程实践](../../../../README.md)
