---
title: "生产环境变更管理流程"
category: ["变更管理", "流程"]
risk_level: medium
doc_type: runbook
environment: [prod]
service: [kafka, hdfs, yarn, spark, flink]
version: "1.0"
last_updated: "2024-01-18"
author: "SRE Team"
---

# 生产环境变更管理流程

## 变更分级

| 级别 | 定义 | 审批 | 窗口 |
|------|------|------|------|
| Standard | 低风险、标准化变更 | 自动化 | 任意时间 |
| Normal | 中等风险变更 | Team Lead | 维护窗口 |
| Major | 高风险、影响面广 | 架构评审会 | 发布日 |
| Emergency | 紧急修复 | 事后补审批 | 立即 |

## 变更流程

### 1. 变更申请

```yaml
# 变更单模板
change_id: CHG-2024-0118-001
requester: 张三
team: 数据平台
service: Kafka
type: 配置变更
risk_level: normal
impact: "调整 Kafka retention 从 7 天到 14 天"
rollback_plan: "恢复配置文件，重启 Broker"
testing: "已在 staging 验证"
window: "2024-01-20 02:00-04:00"
```

### 2. 变更审批

```bash
# 提交变更单
jira create --project CHG --summary "调整 Kafka retention" \
  --description "$(cat change_request.md)"

# 审批流程
# Normal: Team Lead 审批
# Major: 架构评审会审批 (周三下午)
```

### 3. 变更执行

```bash
# 1. 变更前检查
/opt/sre/scripts/pre-change-check.sh

# 2. 备份当前配置
cp /etc/kafka/server.properties /backup/server.properties.$(date +%Y%m%d)

# 3. 执行变更
# (根据变更类型执行具体操作)

# 4. 变更后验证
/opt/sre/scripts/post-change-verify.sh

# 5. 观察期 (至少 30 分钟)
# 监控核心指标
```

### 4. 变更关闭

```bash
# 更新变更单状态
jira transition CHG-2024-0118-001 "Done"

# 记录变更结果
# - 是否成功
# - 是否有异常
# - 是否按预期工作
```

## 禁止事项

- ❌ 未经审批直接修改生产配置
- ❌ 在业务高峰期执行变更
- ❌ 单人执行高风险变更
- ❌ 变更后不做验证直接离开
- ❌ 变更失败不执行回滚

## 相关文档

- [变更审批权限矩阵](approval-matrix.md)
- [变更窗口日历](change-calendar.md)
- [回滚操作手册](../runbooks/rollback-procedures.md)
