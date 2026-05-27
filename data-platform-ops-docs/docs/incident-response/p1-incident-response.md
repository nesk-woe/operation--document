---
title: "P1 故障响应流程"
category: ["救火", "Incident Response", "P1"]
risk_level: high
doc_type: playbook
environment: [prod]
service: [kafka, hdfs, yarn, spark, flink]
version: "1.0"
last_updated: "2024-01-12"
author: "SRE Team"
---

# P1 故障响应流程

## 定义

P1 故障：核心数据平台服务完全不可用，影响所有业务线。

## 响应时间要求

| 阶段 | 时间要求 | 负责人 |
|------|---------|--------|
| 发现告警 | 0 min | 监控系统 |
| On-Call 响应 | 5 min | 值班 SRE |
| 初步诊断 | 15 min | 值班 SRE |
| 止损完成 | 30 min | 值班 SRE + 相关团队 |
| 根因定位 | 2 hour | 故障处理小组 |
| 完全恢复 | 4 hour | 故障处理小组 |

## 响应流程

### 阶段 1: 发现与通知 (0-5 min)

```bash
# 1. 确认告警真实性
# 查看告警详情，确认不是误报

# 2. 创建 War Room
# 飞书群: "P1-故障-{日期}-{服务}"
# 视频会议立即开启

# 3. 通知相关方
# - 值班 SRE (立即)
# - 服务 Owner (5 min 内)
# - 业务方负责人 (10 min 内)
# - 总监 (15 min 内，如果 30 min 未恢复)
```

### 阶段 2: 止损 (5-30 min)

**目标：先恢复服务，再查根因**

```bash
# 常见止损操作速查

# 场景 A: 服务完全挂掉
# 1. 检查是否有发布变更
kubectl rollout history deployment/{service}

# 2. 如有变更，立即回滚
kubectl rollout undo deployment/{service}

# 3. 如无变更，重启服务
kubectl rollout restart deployment/{service}

# 场景 B: 数据库连接打满
# 1. 杀掉长连接
mysql -e "SHOW PROCESSLIST;" | grep Sleep | awk '{print $1}' | xargs -I {} mysql -e "KILL {}"

# 2. 扩容连接池
kubectl scale deployment/{service} --replicas=10

# 场景 C: 流量突增
# 1. 启用限流
# 2. 扩容实例
kubectl autoscale deployment/{service} --min=5 --max=50 --cpu-percent=70

# 场景 D: 磁盘打满
# 1. 清理日志
find /var/log -name "*.log" -mtime +7 -delete

# 2. 扩容磁盘
# AWS: 修改 EBS 卷大小
aws ec2 modify-volume --volume-id vol-xxx --size 500
```

### 阶段 3: 诊断与修复 (30 min-2 hour)

```bash
# 1. 收集日志
tail -n 10000 /var/log/{service}/*.log > /tmp/incident-logs.txt

# 2. 收集指标
# 导出 Prometheus 数据
curl "http://prometheus:9090/api/v1/query_range?query=up&start=$(date -d '1 hour ago' +%s)&end=$(date +%s)&step=60" > /tmp/metrics.json

# 3. 分析堆栈
jstack $(pgrep -f {service}) > /tmp/thread-dump.txt

# 4. 分析 GC
jstat -gcutil $(pgrep -f {service}) 1000 10
```

### 阶段 4: 验证恢复 (2-4 hour)

```bash
# 1. 核心功能验证
# - 数据写入测试
# - 数据读取测试
# - 作业提交测试

# 2. 性能基线对比
# - 对比故障前后的 QPS/Latency
# - 确认无性能退化

# 3. 监控观察
# - 持续观察 30 分钟
# - 确认无新的告警
```

## 沟通模板

### 首次通知 (5 min)

```
【P1 故障通知】
服务: {service}
时间: {timestamp}
影响: {scope}
状态: 正在处理
值班: {oncall_sre}
War Room: {meeting_link}
```

### 进度更新 (每 30 min)

```
【P1 故障更新】
服务: {service}
持续时间: {duration}
当前状态: {status}
已采取措施: {actions}
预计恢复: {eta}
```

### 恢复通知

```
【P1 故障恢复】
服务: {service}
故障时长: {duration}
根因: {root_cause}
恢复措施: {recovery_action}
后续跟进: {postmortem_link}
```

## 升级路径

```
5 min 未响应  → 通知 backup on-call
15 min 未定位 → 升级至 Team Lead
30 min 未恢复 → 升级至 总监
1 hour 未恢复 → 启动灾备切换
```

## 相关文档

- [值班排班表](duty-roster.md)
- [On-Call 升级流程](on-call-escalation.md)
- [灾备切换流程](../disaster-recovery/dr-switchover.md)
- [故障复盘模板](postmortem-template.md)
