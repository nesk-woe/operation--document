# 数据平台运维知识库

> 生产级运维文档，服务于 Agent Ops 和人工运维团队

## 目录结构

```
docs/
├── runbooks/           # 运维工作流 (标准化操作手册)
├── playbooks/          # 场景化剧本 (特定场景完整流程)
├── troubleshooting/    # 故障排查指南
├── health-checks/      # 健康检查清单
├── disaster-recovery/  # 灾备恢复流程
├── incident-response/  # 救火手册 (Incident Response)
└── change-management/  # 变更管理
```

## 文档规范

- 所有文档使用 Markdown 格式
- 必须包含 YAML frontmatter 元数据
- 高风险操作必须标注 `risk_level: high`
- 命令必须包裹在代码块中，注明执行环境

## 元数据标准

```yaml
---
title: "文档标题"
category: ["灾备", "Kafka"]
risk_level: high/medium/low
doc_type: runbook/playbook/checklist/troubleshoot
environment: [prod, staging]
service: [kafka, hdfs, yarn, spark, flink]
version: "1.0"
last_updated: "2024-01-15"
author: "SRE Team"
---
```

## Agent Ops 使用说明

本文档库通过 Dify 工作流自动同步到知识库，经过 Agent 处理和质量验证后入库。
