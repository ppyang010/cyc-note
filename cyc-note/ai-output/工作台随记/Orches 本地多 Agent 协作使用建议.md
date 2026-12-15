---
dsh_workbench_id: 19d5bc11-af37-8f1b-8966-f9ce805122ee
title: Orches 本地多 Agent 协作使用建议
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-d5df6898-0a2c-45a4-8d2d-a1382487a164
created: 2026-12-15T06:36:53.893Z
updated: 2026-12-15T06:36:53.893Z
---
先开启 Claude Code 和 Codex，体验不同模型协作、代码审查和原生 Codex CLI 的执行能力。OpenCode 根据已有模型配置按需开启，Antigravity 后续体验，Cursor 暂不开启。先试本地协调，暂不为此开启远程访问。使用前确认各工具的登录方式、订阅额度或 API 计费方式。

开发「我的任务工作台」时可以尝试以下分工：
- DSH 主智能体负责需求分析、架构设计和任务拆分。
- Claude Code 负责会话大纲和前端交互。
- Codex 负责收藏存储及导出逻辑。
- DSH 原生子智能体负责独立代码审查。
- DSH 主智能体统一集成、测试和验收。