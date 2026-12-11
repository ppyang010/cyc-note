---
dsh_workbench_id: 99482600-19db-801f-bab4-5acc585ff39a
title: 用 Coding Agent 写代码做视频
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-1470623d-b920-42f2-9b4e-495852a8a096
created: 2026-12-08T08:08:20.162Z
updated: 2026-12-08T08:08:20.162Z
---
用 Coding Agent 写代码做视频的四个工具，按场景选：

- onetake：用产品截图做一镜到底的发布片或功能演示。免费版限非商业用途。官方 Skill：https://github.com/feitangyuan/onetake/blob/main/SKILL.md
- Garden Skills · motion-showreel：先确认风格样帧，再做定制动效短片或旁白解说，交付 MP4 和可编辑源码。安装：`npx skills add ConardLi/garden-skills -s motion-showreel`。官方 Skill：https://github.com/ConardLi/garden-skills/blob/main/skills/motion-showreel/SKILL.md
- code2video-templates：已有明确样式，想快速套用对话动画、手机展示、动态 Logo 等模板。每个模板有自己的 SKILL.md，标注为本地免费的模板无需 API Key。模板索引：https://github.com/vargHQ/code2video-templates/blob/master/AGENTS.md
- Remotion：用 React 自定义画面和时间轴，复用组件，按不同数据批量生成视频。官方入口 Skill 为 `remotion-best-practices`。新项目用 `npx create-video@latest --skills`，已有项目用 `npx remotion skills add`。官方文档：https://www.remotion.dev/docs/agents/skills