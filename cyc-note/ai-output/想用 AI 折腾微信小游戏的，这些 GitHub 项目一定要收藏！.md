---
title: "想用 AI 折腾微信小游戏的，这些 GitHub 项目一定要收藏！"
author: "老杨AI搞生活"
source: "https://mp.weixin.qq.com/s/MrTJ7XmW4zWdUKcCKl5w-Q"
site: "微信公众号"
published: 2026-12-02
created: 2026-12-08
summary_model: "gpt-6.2-sol"
tags:
  - 阅读笔记
  - 微信小游戏
  - 游戏开发
  - AI编程
---

# 想用 AI 折腾微信小游戏的，这些 GitHub 项目一定要收藏！

原文由老杨AI搞生活于 2026 年 12 月 2 日发布。总结模型为 `gpt-6.2-sol`。[公众号原文](https://mp.weixin.qq.com/s/MrTJ7XmW4zWdUKcCKl5w-Q)

## 目录

- [[#从当前开发任务选 Skill]]
  - [[#六个项目入口]]
  - [[#从原型到发布]]
- [[#原文剪藏]]
  - [[#为什么 Skills 比普通提示词更值得用？]]
  - [[#最适合谁？]]

## 从当前开发任务选 Skill

作者建议先确定目标平台和引擎，再按原型当前的需求选 Skill。Skill 把目录约定、工具调用和检查步骤整理成可复用的流程，适合独立开发者验证玩法，或小团队在 Game Jam 中做出原型。

### 六个项目入口

| 开发环节 | Skill | GitHub |
| --- | --- | --- |
| 玩法生成 | `higgsfield-game-generation` | [Higgsfield Skills](https://github.com/higgsfield-ai/skills) |
| 多人联机 | `multiplayer-game` | [Rivet 的联机 Skill](https://github.com/rivet-dev/skills/tree/ba5d3db3d7489cfc6190fd0de45b96e3787e1ea3/multiplayer-game) |
| 操作手感 | `game-feel` | [Game Feel](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/disciplines/game-feel) |
| 界面交互 | `game-ui-ux` | [Game UI/UX](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/disciplines/game-ui-ux) |
| 网页游戏 | `develop-web-game` | [OpenAI 的网页游戏 Skill](https://github.com/openai/skills/tree/30444aed500c00c85294d12074f6e3ee794f808a/skills/.curated/develop-web-game) |
| 3D 界面 | `threejs-game-ui-designer` | [Three.js Game Skills](https://github.com/majidmanzarpour/threejs-game-skills) |

### 从原型到发布

作者还建议参考可运行的开源小游戏源码，先理解玩法，再决定原型需要实现哪些系统。原文提到 `open-source-games` 这类合集，只给出了名称。做微信小游戏时，引擎调试、平台适配和发布检查仍需结合实际项目完成。

## 原文剪藏

别再从头啃引擎了。AI 做游戏真正的入口，不是“帮我写个游戏”的提示词，而是一套能被 Codex、Claude Code、Cursor 直接调用的 Game Dev Skills。

### 为什么 Skills 比普通提示词更值得用？

普通提示词每次都要从零解释引擎、目录、系统边界。Skills 把流程、工具和检查项固化下来，任务来了直接调用，少掉大量来回。

真正落地时，不必一口气全装。按环节拆：

玩法生成：higgsfield-game-generation
<https://github.com/higgsfield-ai/skills>

多人联机：multiplayer-game
<https://github.com/rivet-dev/skills/tree/ba5d3db3d7489cfc6190fd0de45b96e3787e1ea3/multiplayer-game>

操作手感：game-feel
<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/disciplines/game-feel>

界面交互：game-ui-ux
<https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills/disciplines/game-ui-ux>

网页游戏：develop-web-game
<https://github.com/openai/skills/tree/30444aed500c00c85294d12074f6e3ee794f808a/skills/.curated/develop-web-game>

3D 界面：threejs-game-ui-designer
<https://github.com/majidmanzarpour/threejs-game-skills>

做微信小游戏、网页游戏，也能按“引擎—玩法—联机—UI—手感”拆开用。

还有一条更省力的路径：open-source-games 这类项目整理了可运行的开源游戏和源码入口，解谜、塔防、RPG、模拟经营都有。站在已验证的玩法上改，比从 0 搭框架快得多。

但别误会：Skills 不是一键出成品。它解决的是“知道该调用什么、少走弯路”，引擎基础、调试、审美判断仍然要你兜底。

### 最适合谁？

独立开发者做原型、小团队赶 Game Jam、想验证玩法的人。先选一个引擎 Skill，再补玩法、系统、发布检查，链路就清楚了。

AI 不是替你“想创意”。它把引擎、系统、发布这些脏活变成可调用技能。你负责判断：什么值得做，什么先不做。

先收藏。下一步，你缺的是引擎能力，还是玩法验证？
