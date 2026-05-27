---
title: "YARN 资源耗尽排查"
category: ["故障排查", "YARN"]
risk_level: medium
doc_type: troubleshoot
environment: [prod, staging]
service: [yarn]
version: "1.0"
last_updated: "2024-01-14"
author: "SRE Team"
---

# YARN 资源耗尽排查

## 症状

- 新作业提交失败：`No available resources`
- 作业排队时间异常增长
- 集群 CPU/内存使用率接近 100%

## 诊断步骤

### 1. 查看集群资源概览

```bash
# 查看 NodeManager 状态
yarn node -list -all

# 查看队列资源
yarn queue -status default

# 查看正在运行的应用
yarn application -list -appStates RUNNING
```

### 2. 识别资源占用大户

```bash
# 按内存排序
yarn application -list | sort -k7 -nr | head -20

# 查看特定应用的资源请求
yarn application -status application_xxx
```

### 3. 检查资源泄漏

```bash
# 查找已结束但未释放容器的应用
for app in $(yarn application -list -appStates FINISHED | awk '{print $1}'); do
  yarn application -status $app | grep "Running Containers"
done
```

## 解决方案

### 方案 A: 杀掉异常作业

```bash
# 杀掉资源占用异常的作业
yarn application -kill application_xxx
```

### 方案 B: 调整队列容量

```xml
<!-- capacity-scheduler.xml -->
<property>
  <name>yarn.scheduler.capacity.root.default.capacity</name>
  <value>80</value>
</property>
```

### 方案 C: 扩容 NodeManager

```bash
# 启动新的 NodeManager
systemctl start hadoop-nodemanager
```

## 预防措施

- 设置单作业资源上限
- 启用资源抢占
- 设置队列最大容量

## 相关文档

- [YARN 队列配置](../change-management/yarn-queue-config.md)
