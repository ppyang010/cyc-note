---
dsh_workbench_id: a5ec2eb5-23ac-42b1-81dc-7d8d6ab99314
title: Humanizer-zh 选型、安装与触发方式
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-34466710-4597-4eb7-bbd0-9db9d88d76b8
created: 2026-12-29T14:04:43.445Z
updated: 2026-12-29T14:04:43.445Z
---
## 选型结论

建议只安装 [Humanizer-zh](https://github.com/op7418/Humanizer-zh)，更适合日常中文写作需求。以后经常写英文文章时，再补装原版 [Humanizer](https://github.com/blader/humanizer)。

| 对比项 | Humanizer | Humanizer-zh |
|---|---|---|
| 主要语言 | 英文 | 中文 |
| 去 AI 味 | 针对英文写作习惯 | 针对中文表达习惯 |
| 中文套话处理 | 缺少专项优化 | 专门处理“赋能”“闭环”等表达 |
| 保留原意 | 支持 | 明确约束事实、语气和确定程度 |
| 适用场景 | 英文文章、邮件 | 中文文章、小红书、工作文档、日常表达 |

中文版还强调保留作者自身的表达习惯，避免凭空添加个人经历或修改事实。

## 安装位置

建议作为个人全局 Skill 安装到 `~/.agents/skills/humanizer-zh/`。

- 与 Agent Reach、ego-browser 等现有技能统一管理，方便跨项目复用。
- 无需安装到 Magpie。当前 Magpie 主要用于管理和分发 MCP 服务，Humanizer-zh 属于纯提示词类 Skill，不依赖 MCP。

## 触发方式

建议按需启用，日常聊天和代码开发无需强制加载。

**自动触发**

AI 根据用户意图判断是否加载，例如：

- 帮我把这篇文章去掉 AI 味。
- 润色一下这段话，让它更像真人写的。
- 这篇小红书文案太机械了，帮我改自然一点。

**手动触发（更可靠）**

- 用 humanizer-zh 润色这篇文章。
- 用 humanizer-zh 检查一下这段文案。

**注意事项**

- 主要针对已有文本的润色，直接要求从零创作文案时，不一定会自动触发。
- 安装后不会默认对每次 AI 回复进行去 AI 味处理。

## 后续事项

- [ ] 将 Humanizer-zh 安装到个人全局 Skills 目录。
- [ ] 后续如有高频英文写作需求，再考虑补装 Humanizer 原版。

目前已确定推荐方案，尚未确认实际安装完成。