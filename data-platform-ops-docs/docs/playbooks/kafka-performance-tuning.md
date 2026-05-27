---
title: "Kafka 性能调优指南"
category: ["性能调优", "Kafka"]
risk_level: medium
doc_type: playbook
environment: [prod, staging]
service: [kafka]
version: "1.0"
last_updated: "2024-01-08"
author: "SRE Team"
---

# Kafka 性能调优指南

## 常见性能问题

| 症状 | 可能原因 | 解决方案 |
|------|---------|---------|
| 生产者延迟高 | batch.size 太小 | 增大 batch.size |
| 消费者消费慢 | fetch.min.bytes 太小 | 调整 fetch 参数 |
| Broker CPU 高 | 压缩/解压开销 | 换压缩算法 |
| 磁盘 I/O 高 | 刷盘太频繁 | 调整 flush 参数 |

## 调优参数

### 生产者调优

```properties
# batch.size: 批次大小，默认 16KB，建议 32-128KB
batch.size=65536

# linger.ms: 等待时间，默认 0，建议 5-100ms
linger.ms=10

# compression.type: 压缩算法，none/gzip/snappy/lz4/zstd
compression.type=lz4

# acks: 确认级别，0/1/all
acks=1

# buffer.memory: 缓冲区大小，默认 32MB
buffer.memory=67108864
```

### Broker 调优

```properties
# num.network.threads: 网络线程数，默认 3
num.network.threads=8

# num.io.threads: IO 线程数，默认 8
num.io.threads=16

# log.flush.interval.messages: 刷盘消息数
log.flush.interval.messages=10000

# log.flush.interval.ms: 刷盘间隔
log.flush.interval.ms=1000

# log.retention.hours: 保留时间
log.retention.hours=168
```

### 消费者调优

```properties
# fetch.min.bytes: 最小获取字节数
fetch.min.bytes=50000

# fetch.max.wait.ms: 最大等待时间
fetch.max.wait.ms=500

# max.poll.records: 单次 poll 记录数
max.poll.records=500
```

## 监控指标

```bash
# 查看 Broker 指标
kafka-metrics.sh --bootstrap-server kafka1:9092

# 查看 Topic 吞吐量
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 \
  --describe --group my-group

# 查看延迟
kafka-run-class.sh kafka.tools.GetOffsetShell \
  --broker-list kafka1:9092 --topic my-topic --time -1
```

## 测试验证

```bash
# 性能测试
kafka-producer-perf-test.sh \
  --topic test-topic \
  --num-records 1000000 \
  --record-size 1024 \
  --throughput -1 \
  --producer-props bootstrap.servers=kafka1:9092

kafka-consumer-perf-test.sh \
  --topic test-topic \
  --messages 1000000 \
  --bootstrap-server kafka1:9092
```
