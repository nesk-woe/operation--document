---
title: "HDFS 数据恢复流程"
category: ["灾备", "HDFS", "数据恢复"]
risk_level: high
doc_type: playbook
environment: [prod]
service: [hdfs]
version: "1.0"
last_updated: "2024-01-05"
author: "SRE Team"
---

# HDFS 数据恢复流程

## 概述

本文档描述 HDFS 数据丢失或损坏后的恢复流程。包括误删除恢复、DataNode 故障恢复、NameNode 元数据损坏恢复等场景。

## 场景一: 误删除文件恢复

### 前提条件

- Trash 功能已启用 (fs.trash.interval > 0)
- 或 Snapshot 已创建

### 恢复步骤

```bash
# 1. 检查 Trash
hdfs dfs -ls /user/$(whoami)/.Trash/Current/

# 2. 从 Trash 恢复
hdfs dfs -mv /user/$(whoami)/.Trash/Current/path/to/file /original/path/

# 3. 如果 Trash 已过期，检查 Snapshot
hdfs snapshotDiff /data /data/.snapshot/snap-20240101

# 4. 从 Snapshot 恢复
hdfs dfs -cp /data/.snapshot/snap-20240101/file /data/file
```

## 场景二: DataNode 磁盘故障

### 症状

- DataNode 进程消失
- HDFS UI 显示 Live Nodes 减少
- 出现 Under-Replicated Blocks

### 恢复步骤

```bash
# 1. 确认 DataNode 状态
hdfs dfsadmin -report | grep -A 5 "Hostname: $(hostname)"

# 2. 检查磁盘健康
smartctl -a /dev/sdb
fsck -n /dev/sdb1

# 3. 如果磁盘损坏，更换磁盘
# 3.1 标记磁盘为 failed (如果 RAID)
mdadm --manage /dev/md0 --fail /dev/sdb1

# 3.2 热插拔更换磁盘

# 3.3 重新格式化并挂载
mkfs.ext4 /dev/sdb1
mount /dev/sdb1 /data/dn1

# 4. 重新启动 DataNode
systemctl start hadoop-datanode

# 5. 等待数据平衡
hdfs dfsadmin -setBalancerBandwidth 104857600
start-balancer.sh -threshold 5
```

## 场景三: NameNode 元数据损坏

### 症状

- NameNode 无法启动
- 日志出现 `FSImage format error` 或 `EditLog corruption`
- SecondaryNameNode/Checkpoint 节点异常

### 恢复步骤

```bash
# ⚠️ 高风险操作，请在维护窗口执行

# 1. 停止所有 NameNode
systemctl stop hadoop-namenode

# 2. 备份当前元数据
cp -r /dfs/nn/current /backup/nn-$(date +%Y%m%d-%H%M%S)

# 3. 检查 fsimage 完整性
hdfs oiv -p XML -i /dfs/nn/current/fsimage_xxx -o /tmp/fsimage_check.xml

# 4. 如果 fsimage 损坏，从 JournalNode 恢复
# 4.1 选择一个健康的 JournalNode
scp journalnode1:/var/lib/hadoop-hdfs/journal/mycluster/* /tmp/jn-backup/

# 4.2 重新格式化 NameNode (仅元数据，不删除数据)
hdfs namenode -format -force

# 4.3 从 JournalNode 恢复 editlog
hdfs namenode -initializeSharedEdits

# 5. 启动 NameNode
systemctl start hadoop-namenode

# 6. 进入 Safe Mode 并检查
hdfs dfsadmin -safemode enter
hdfs fsck / -files -blocks -locations
hdfs dfsadmin -safemode leave
```

## 场景四: 整集群数据恢复 (极端情况)

### 触发条件

- 多机架同时故障
- 勒索软件加密
- 人为误操作删除大量数据

### 恢复流程

```bash
# 1. 激活灾备站点
# 1.1 切换 DNS 到灾备集群
curl -X POST "https://dns-api/records" -d '{"name":"hdfs","value":"dr-namenode"}'

# 1.2 激活灾备 NameNode
hdfs haadmin -transitionToActive dr-nn1

# 2. 从异地备份恢复
# 2.1 列出可用备份
aws s3 ls s3://backup-bucket/hdfs/daily/

# 2.2 下载最新备份
aws s3 sync s3://backup-bucket/hdfs/daily/20240101/ /restore/

# 2.3 导入数据
hdfs distcp /restore/data /data

# 3. 验证数据完整性
hdfs fsck / -files -blocks -locations

# 4. 恢复业务流量
# 4.1 逐步切回主集群
# 4.2 监控业务指标
```

## RTO / RPO

| 场景 | RTO | RPO |
|------|-----|-----|
| 误删除 | < 1 小时 | 0 (Trash/Snapshot) |
| DataNode 故障 | < 30 分钟 | 0 (3副本) |
| NameNode 损坏 | < 2 小时 | < 1 小时 (HA) |
| 整集群故障 | < 4 小时 | 24 小时 (异地备份) |

## 相关文档

- [HDFS NameNode HA 故障转移](../troubleshooting/hdfs-namenode-ha-failover.md)
- [数据备份策略](../change-management/backup-policy.md)
