---
title: "HDFS NameNode HA 故障转移"
category: ["故障排查", "HDFS", "HA"]
risk_level: high
doc_type: troubleshoot
environment: [prod]
service: [hdfs]
version: "1.0"
last_updated: "2024-01-10"
author: "SRE Team"
---

# HDFS NameNode HA 故障转移

## 症状

- HDFS 服务不可用或响应缓慢
- NameNode Web UI 显示 Standby 状态异常
- 客户端报错 `java.net.ConnectException: Connection refused`
- ZKFC 日志出现 `HA state transition failed`

## 快速诊断

### 1. 检查 NameNode 状态

```bash
# 检查两个 NameNode 的状态
hdfs haadmin -getServiceState nn1
hdfs haadmin -getServiceState nn2

# 预期输出: active / standby
```

### 2. 检查 ZKFC 状态

```bash
# 检查 ZKFC 进程
jps | grep DFSZKFailoverController

# 检查 ZKFC 日志
tail -f /var/log/hadoop-hdfs/hdfs-zkfc-*.log
```

### 3. 检查 JournalNode

```bash
# 确认 JournalNode 集群健康
hdfs journalnode -getJournalEdits
```

## 处理流程

### 场景 A: Active NameNode 宕机

```bash
# 1. 确认 Active 确实不可用
hdfs haadmin -getServiceState nn1
# 输出: Error: ... Connection refused

# 2. 手动触发故障转移
hdfs haadmin -failover --forceactive nn1 nn2

# 3. 确认转移成功
hdfs haadmin -getServiceState nn2
# 预期: active
```

### 场景 B: 脑裂 (Split Brain)

两个 NameNode 都认为自己 Active：

```bash
# 1. 强制将错误的 NameNode 置为 Standby
hdfs haadmin -transitionToStandby --forcemanual nn1

# 2. 确认只有一个 Active
hdfs haadmin -getServiceState nn1  # standby
hdfs haadmin -getServiceState nn2  # active
```

### 场景 C: ZKFC 无法启动

```bash
# 1. 检查 ZooKeeper 连接
zkCli.sh -server zk1:2181 ls /hadoop-ha/mycluster

# 2. 清理 ZK 中的旧状态（谨慎操作）
zkCli.sh -server zk1:2181 rmr /hadoop-ha/mycluster

# 3. 重新初始化 HA 状态
hdfs zkfc -formatZK

# 4. 重启 ZKFC
systemctl restart hadoop-zkfc
```

## 验证

```bash
# 1. HDFS 基本操作测试
hdfs dfs -ls /

# 2. 写入测试
hdfs dfs -put /tmp/test.txt /tmp/

# 3. 读取测试
hdfs dfs -cat /tmp/test.txt

# 4. 检查 fsimage 和 editlog
hdfs oiv -p XML -i /dfs/nn/current/fsimage_xxx -o /tmp/fsimage.xml
```

## 根因分析

| 现象 | 可能原因 | 预防措施 |
|------|---------|---------|
| ZKFC 频繁切换 | ZK 会话超时 | 调整 ha.zookeeper.session-timeout.ms |
| JournalNode 数据不一致 | 网络分区 | 部署奇数个 JournalNode (3/5) |
| NameNode 启动慢 | fsimage 过大 | 启用 Checkpoint 定时合并 |

## 相关文档

- [HDFS 数据恢复](../disaster-recovery/hdfs-data-recovery.md)
- [ZooKeeper 运维](../runbooks/zookeeper-maintenance.md)
