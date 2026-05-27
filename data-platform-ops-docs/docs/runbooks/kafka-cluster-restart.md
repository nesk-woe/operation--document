---
title: "Kafka 集群滚动重启"
category: ["运维工作流", "Kafka"]
risk_level: high
doc_type: runbook
environment: [prod, staging]
service: [kafka]
version: "1.2"
last_updated: "2024-01-15"
author: "SRE Team"
---

# Kafka 集群滚动重启

## 概述

本手册描述如何在不影响业务的情况下，对 Kafka 集群进行滚动重启。适用于版本升级、配置变更、OS 补丁等场景。

## 前置条件

- [ ] 确认当前集群健康状态正常
- [ ] 备份当前配置文件
- [ ] 通知相关业务方（至少提前 2 小时）
- [ ] 确认 ISR 列表完整

## 风险等级

🔴 **高风险** — 操作不当可能导致数据丢失或服务中断

## 执行步骤

### 1. 重启前检查

```bash
# 检查集群健康状态
kafka-broker-api-versions.sh --bootstrap-server kafka1:9092

# 检查 ISR 列表
kafka-topics.sh --bootstrap-server kafka1:9092 --describe | grep -E "Leader:|Replicas:|Isr:"

# 检查 Under-Replicated Partitions
kafka-topics.sh --bootstrap-server kafka1:9092 --under-replicated-partitions
```

### 2. 逐 Broker 重启

**⚠️ 每次只重启一个 Broker，确认恢复后再进行下一个**

```bash
# 1. 优雅停止 Broker
systemctl stop kafka

# 2. 等待完全停止 (最多 60 秒)
timeout 60 systemctl status kafka | grep "inactive"

# 3. 执行维护操作（升级/改配置等）
# ...

# 4. 启动 Broker
systemctl start kafka

# 5. 等待加入集群
sleep 30
kafka-broker-api-versions.sh --bootstrap-server localhost:9092
```

### 3. 重启后验证

```bash
# 确认该 Broker 已重新加入集群
kafka-metadata-quorum.sh --bootstrap-server kafka1:9092 describe --status

# 确认 ISR 已恢复
kafka-topics.sh --bootstrap-server kafka1:9092 --describe | grep -c "Isr:.*$(hostname)"
```

## 回滚方案

如果重启后 Broker 无法恢复：

1. 停止该 Broker：`systemctl stop kafka`
2. 恢复备份配置：`cp /backup/server.properties.bak /etc/kafka/server.properties`
3. 重新启动：`systemctl start kafka`
4. 如仍失败，从其他 Broker 复制数据目录

## 影响范围

- 重启期间该 Broker 上的 Leader Partition 会迁移
- 消费者可能出现短暂重平衡（< 30 秒）
- 生产者发送延迟可能增加

## 相关文档

- [Kafka 磁盘扩容](../troubleshooting/kafka-disk-full.md)
- [Kafka 性能调优](../playbooks/kafka-performance-tuning.md)
