---
title: "值班日志模板"
category: ["值班", "日志"]
risk_level: low
doc_type: checklist
environment: [prod, staging]
service: [kafka, hdfs, yarn, spark, flink]
version: "1.0"
last_updated: "2024-01-20"
author: "SRE Team"
---

# 值班日志模板

## 基本信息

| 项目 | 内容 |
|------|------|
| 日期 | 2024-01-20 |
| 值班人 | 张三 |
| 交接人 | 李四 |

## 事件记录

### 事件 1

| 项目 | 内容 |
|------|------|
| 时间 | 09:30 |
| 类型 | 告警 |
| 服务 | Kafka |
| 描述 | Broker-2 磁盘使用率超过 85% |
| 处理 | 清理过期日志，释放 200GB |
| 状态 | 已解决 |

### 事件 2

| 项目 | 内容 |
|------|------|
| 时间 | 14:00 |
| 类型 | 变更 |
| 服务 | YARN |
| 描述 | 调整队列容量配置 |
| 处理 | 已按变更流程执行，验证通过 |
| 状态 | 已完成 |

## 待办事项

- [ ] 跟进 Kafka 磁盘扩容申请
- [ ] 更新 HDFS 备份策略文档

## 交接说明

- 无异常，系统运行平稳
- 明日有 scheduled 变更：Spark 版本升级
