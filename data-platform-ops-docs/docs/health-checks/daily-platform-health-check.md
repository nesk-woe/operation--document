---
title: "数据平台每日健康检查"
category: ["健康检查", "巡检"]
risk_level: low
doc_type: checklist
environment: [prod, staging]
service: [kafka, hdfs, yarn, spark, flink]
version: "1.1"
last_updated: "2024-01-20"
author: "SRE Team"
---

# 数据平台每日健康检查

## 检查概览

| 检查项 | 频率 | 工具 | 阈值 |
|--------|------|------|------|
| HDFS 容量 | 每日 | HDFS UI / CLI | > 80% 告警 |
| Kafka 积压 | 每日 | Kafka Manager | Lag > 10000 告警 |
| YARN 资源 | 每日 | YARN UI | 队列使用率 > 90% 告警 |
| 作业失败率 | 每日 | Spark History Server | 失败率 > 5% 告警 |
| 节点存活 | 每日 | Prometheus Alert | 节点 Down > 5min 告警 |

## 检查清单

### 1. HDFS 健康检查

```bash
# 1.1 检查整体容量
hdfs dfsadmin -report | grep "DFS Used%"
# 阈值: < 80% 正常, 80-90% 警告, > 90% 紧急

# 1.2 检查 NameNode 状态
hdfs haadmin -getServiceState nn1
hdfs haadmin -getServiceState nn2

# 1.3 检查 DataNode 存活
hdfs dfsadmin -report | grep "Live datanodes"
# 预期: 与配置数量一致

# 1.4 检查坏块
hdfs fsck / | grep "Status:"
# 预期: HEALTHY
```

### 2. Kafka 健康检查

```bash
# 2.1 检查 Broker 存活
kafka-broker-api-versions.sh --bootstrap-server kafka1:9092 | grep "id:"

# 2.2 检查 Topic 分区状态
kafka-topics.sh --bootstrap-server kafka1:9092 --describe | grep -c "Leader: none"
# 预期: 0

# 2.3 检查消费者 Lag
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --all-groups --describe
# 关注: CURRENT-OFFSET 与 LOG-END-OFFSET 差值

# 2.4 检查磁盘使用
for host in kafka1 kafka2 kafka3; do
  ssh $host "df -h /data/kafka-logs"
done
```

### 3. YARN 资源检查

```bash
# 3.1 检查集群资源
yarn node -list | grep -c "RUNNING"

# 3.2 检查队列状态
yarn queue -status default

# 3.3 检查异常应用
yarn application -list -appStates FAILED | wc -l
# 阈值: < 10 正常
```

### 4. Spark 作业检查

```bash
# 4.1 检查昨日失败作业
# 访问 Spark History Server: http://spark-history:18080
# 筛选: Event Time = Yesterday, Status = Failed

# 4.2 检查长时间运行作业
yarn application -list | awk '$6 > 86400 {print}'
# 超过 24 小时的作业需要关注
```

### 5. Flink 作业检查

```bash
# 5.1 检查 JobManager 状态
curl http://flink-jobmanager:8081/overview

# 5.2 检查 Checkpoint 状态
curl http://flink-jobmanager:8081/jobs | jq '.jobs[] | select(.status != "RUNNING")'

# 5.3 检查 TaskManager 存活
curl http://flink-jobmanager:8081/taskmanagers | jq '.taskmanagers | length'
```

### 6. 基础设施检查

```bash
# 6.1 检查所有节点负载
for host in $(cat /etc/hosts.d/cluster-nodes); do
  ssh $host "uptime"
done

# 6.2 检查内存使用
for host in $(cat /etc/hosts.d/cluster-nodes); do
  ssh $host "free -h | grep Mem"
done

# 6.3 检查磁盘 I/O
iostat -x 1 5
```

## 检查结果记录

| 日期 | 检查人 | HDFS | Kafka | YARN | Spark | Flink | 异常说明 |
|------|--------|------|-------|------|-------|-------|---------|
| 2024-01-20 | 张三 | ✅ | ✅ | ✅ | ⚠️ | ✅ | Spark 2个作业失败，已处理 |

## 异常处理

发现异常时：
1. 记录到 [值班日志](../incident-response/duty-log-template.md)
2. 根据严重程度决定是否触发 [On-Call 流程](../incident-response/on-call-escalation.md)
3. 创建 JIRA 工单跟踪

## 自动化

本检查清单已部分自动化：
- Prometheus + Grafana 监控大盘: http://grafana:3000/d/platform-health
- 自动化巡检脚本: `/opt/sre/scripts/daily-health-check.sh`
- 告警通道: 飞书机器人 + PagerDuty
