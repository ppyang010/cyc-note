---
dsh_workbench_id: 5e0ec551-d9ce-8dc6-92d1-834691bb4091
title: 多 Agent 调度时，如何复用原有会话和 Skill
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-bb6d0b3b-80af-4b88-a419-5eff3cc77c38
created: 2026-12-21T15:35:50.538Z
updated: 2026-12-21T15:35:50.538Z
---
对比 Happier 和 TaroBird，想确认能否在手机和电脑上统一调度 DSH、Codex、Claude Code、WorkBuddy，同时在原来的 Agent 里看到并继续同一段会话。

重点想验证：调度者会传 Skill 吗？目标 Agent 自己的 Skill 会触发吗？直接指定已配置好的 Bot 和让幕僚长自动派单，能否复用同一套 Skill、MCP、项目规则和权限？

https://github.com/happier-dev/happier/tree/dev
https://github.com/cloveric/tarobird/blob/main/README.zh-CN.md