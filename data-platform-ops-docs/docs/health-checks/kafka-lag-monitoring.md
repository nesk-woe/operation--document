---
title: "Kafka 消费者 Lag 监控"
category: ["健康检查", "Kafka", "监控"]
risk_level: low
doc_type: checklist
environment: [prod, staging]
service: [kafka]
version: "1.0"
last_updated: "2024-01-16"
author: "SRE Team"
---

# Kafka 消费者 Lag 监控

## Lag 定义

Lag = LOG-END-OFFSET - CURRENT-OFFSET

表示消费者落后生产者的消息数量。

## 告警阈值

| 等级 | Lag 阈值 | 响应时间 |
|------|---------|---------|
| Warning | > 10,000 | 30 min |
| Critical | > 100,000 | 10 min |
| Emergency | > 1,000,000 | 5 min |

## 检查方法

```bash
# 查看所有消费者组的 Lag
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 \
  --all-groups --describe

# 输出示例:
# GROUP    TOPIC    PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# my-group orders   0          1000000         1000500         500
```

## 常见原因

| 原因 | 特征 | 解决 |
|------|------|------|
| 消费者处理慢 | Lag 持续增长 | 扩容消费者 |
| 消费者宕机 | Lag 突增 | 重启消费者 |
| 分区不均 | 某些分区 Lag 高 | 重平衡分区 |
| 消息过大 | 处理单条耗时久 | 优化处理逻辑 |

## 自动化监控

```bash
# 定时检查脚本
#!/bin/bash
THRESHOLD=10000

kafka-consumer-groups.sh --bootstrap-server kafka1:9092 \
  --all-groups --describe | awk -v t=$THRESHOLD '
  NR>1 && $5 > t {print "ALERT: Group=" $1 " Topic=" $2 " Lag=" $5}'
```

## 相关文档

- [Kafka 性能调优](../playbooks/kafka-performance-tuning.md)
