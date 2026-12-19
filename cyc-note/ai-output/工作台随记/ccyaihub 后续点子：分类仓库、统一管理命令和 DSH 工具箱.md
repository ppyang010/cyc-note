---
dsh_workbench_id: 3a28821e-34ea-8780-bcf4-ae1240aec2f5
title: ccyaihub 后续点子：分类仓库、统一管理命令和 DSH 工具箱
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-5a46fe45-65c8-4dde-8b86-7bf0522bf3f3
created: 2026-12-19T12:42:11.954Z
updated: 2026-12-19T12:42:11.954Z
---
ccyaihub 先做总入口与现有资产盘点，其他的先记点子：
1. 后续按用途、权限和发布需求整理仓库。轻量公开 Skill 放入已有 ccy-skill-group，私人 Skill 另建私有集合。小型 DSH 插件可用 pnpm workspace 集中管理、独立版本发布，小型 MCP 按需建集合。独立产品保留自己的仓库及配套 Skill。公司内部工具遵循公司授权范围，第三方工具记录来源。搬迁前检查依赖、历史和未提交改动。
2. 统一安装、更新、版本与文档规范。以后可做 cyc CLI，支持 list、install、update、doctor、outdated、按 personal/work/video/development 场景安装，以及新电脑 bootstrap 和备份恢复。
3. 开发 DSH「我的 AI 工具箱」，可视化搜索、筛选自研和第三方工具，查看 GitHub、源码、安装版本、更新、未提交或未推送、未备份、依赖和技能加载情况。与 Magpie 已有的 Skill 和 MCP 资源管理配合，避免重复建设。