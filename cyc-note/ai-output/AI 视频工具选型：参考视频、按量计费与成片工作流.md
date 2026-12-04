---
title: "AI 视频工具选型：参考视频、按量计费与成片工作流"
date: 2026-12-04
summary_model: codex/gpt-6.2-sol
author:
  - 沐言Agent
  - AI芋道源码
tags:
  - AI视频
  - 工具选型
  - 工作流
---

# AI 视频工具选型：参考视频、按量计费与成片工作流

整理自本次工具调研和灰猫参考视频实测。总结模型为 `codex/gpt-6.2-sol`。文章作者为沐言Agent、AI芋道源码，项目功能另与仓库或官方文档核对。价格是本次调研的公开报价，实际以渠道、地区和账号为准。 [沐言Agent 原文](https://www.cnblogs.com/xiaoguochang/articles/23039068) · [AI芋道源码原文](https://zhuanlan.zhihu.com/p/2105964745941689663)

## 目录

- [[#怎么选]]
- [[#BeefTV 主体替换多少钱]]
- [[#各工具支持的模型、付费和自带 API]]
- [[#可视化创作工具]]
- [[#按量模型与渠道]]
- [[#成片流水线与素材分析]]
- [[#本次实测记录]]
- [[#首轮试用验收]]

## 怎么选

- **灰猫替换原片主体，尽量保留动作与镜头**。优先试 **BeefTV 的官方单主体替换模板**。需要更多可控节点时用 **ComfyUI Desktop + Seedance 2.0 Reference to Video**。只想快速看动作迁移效果时，用 **fal 可灵 Motion Control 网页**。
- **从课文或故事做成多镜头视频**。优先看 **infinite-creation** 的章节、分镜审查与导出。更喜欢用 Codex 指挥 Agent 并用看板追踪任务与成本时，看 **OpenMontage**。
- **分析旧视频的动作、镜头和字幕**。用 **claude-video** 提取带时间戳的素材分析，再交给生成或剪辑工具。

## 可视化创作工具

| 工具 | 适用场景 | 素材与费用 |
| --- | --- | --- |
| **BeefTV** | Mac 桌面无限画布，有素材引用、版本历史、可复用工作流、时间线、自动字幕和 FCPXML 导出。调研时查到 v2.8.1 标签。 | 官方模板以动作视频和角色图为输入，先处理帧率，再用 Seedance 2.0 Fast。源码有参考素材上传流程，仍需实测选定渠道的上传和单次价格。支持自带 Key 或 BeefAPI。当前仓库为分范围源码可用许可。 [发行版](https://github.com/glanderness/BeefTV/releases) · [工作流](https://github.com/glanderness/BeefTV) · [许可](https://github.com/glanderness/BeefTV/blob/main/docs/content/docs/overview/licensing.mdx) |
| **ComfyUI Desktop** | 用节点编排角色图、视频、提示词和后处理，方便长期复用。 | 官方 Seedance 2.0 多模态参考模板可上传视频片段。官方合作节点调用云端模型消耗 Comfy Credits，按 Comfy 公布的价格结算。 [模板](https://blog.comfy.org/p/seedance-20-is-now-available-in-comfyui) · [节点定价](https://docs.comfy.org/tutorials/partner-nodes/pricing) |
| **fal Playground** | 网页直接试模型，适合先验证单条视频和动作迁移。 | 可灵 Motion Control 接角色图和参考视频。API 使用 `image_url` 与 `video_url`。猫和前景人手同框的效果待实测。 [模型页](https://fal.ai/models/fal-ai/kling-video/v2.6/standard/motion-control) · [输入指南](https://fal.ai/learn/devs/kling-video-2-6-motion-control-prompt-guide) |
| **Open Generative AI** | 有 Mac 安装包，集成生图、视频、运镜和口型同步。 | 云端接 Muapi。所选模型能否一次填本地角色图和 MP4，以及当前单次价格，仍待验证。 [仓库](https://github.com/Anil-matcha/Open-Generative-AI) |
| **Open Storyboard Canvas v0.2.2** | 已安装的画布与生成工作台。 | 已实测自定义图片上传与 H3 提交，参考视频槽位的 `+` 只打开文件选择器。H3 预设要求视频是 HTTP(S) 地址。因此这版日常复用本地 MP4 有操作障碍。 [工作台源码](https://github.com/ganbo-gab/open-storyboard-canvas/blob/v0.2.2/src/features/workbench/ui/WorkbenchComposer.tsx#L305-L342) |

## 按量模型与渠道

| 渠道或模型 | 适合的任务 | 计费与素材要求 |
| --- | --- | --- |
| **阿里云百炼 · 万相 2.7 视频编辑** | 给原视频加参考图，做主体、风格或动作等编辑。 | 北京区 720P 为 **¥0.60／秒**，输入与输出均计费。各 4 秒估算 **¥4.80**。官方 CLI 可接本地 MP4 和参考图。完整可视化入口未验证。 [计费](https://help.aliyun.com/zh/model-studio/model-pricing) · [CLI](https://help.aliyun.com/zh/model-studio/cli/video) · [编辑指南](https://help.aliyun.com/zh/model-studio/wan-video-editing-guide) |
| **火山方舟 · Seedance 2.0** | 多模态参考生成，用图定角色、用视频定动作和镜头。 | 按 Token 计费。输入视频、输出时长和分辨率影响价格，有最低用量规则。走方舟官方价与走 Comfy Credits 是两种渠道。 [创建任务](https://docs.volcengine.com/docs/ark/create-video-generation-task-api?lang=zh) · [定价计算](https://docs.volcengine.com/docs/ark/model-pricing?lang=zh) |
| **fal · 可灵 Motion Control** | 把参考视频中的动作迁移到角色图。 | v2.6 Standard 为 **US$0.07／输出秒**，8 秒约 **US$0.56**。V3 Standard 为 US$0.126／秒，V3 Pro 为 US$0.168／秒。 [官方报价](https://fal.ai/kling-motion-control) |
| **MiniMax H3 官方 API** | 文生、图生、首尾帧、多模态参考。 | 官方 V2 允许 `video_url.url` 使用可访问的链接、`mm_file://{file_id}` 或 MP4 Base64 Data URI。开源画布 v0.2.2 当前预设只走 URL。实测用的第三方渠道限制为 768P，该限制以该渠道为准。 [国内 API](https://platform.minimax.cn/docs/api-reference/video-generation-v2-create) · [国际 API](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) |
| **Runway Dev** | 可接平台临时文件的云端生成。 | 官方 `/v1/uploads` 接受文件，返回可用于生成的 `runway://` 引用。所选模型要另外确认参考视频能力和价格。 [临时上传文档](https://docs.dev.runwayml.com/assets/uploads/) |
| **Agnes AI** | 通用云端 AI 平台，有聊天、生图与视频 API。 | 公开的 `agnes-video-v2.0` 支持文生视频、图生视频、多图和关键帧。未查到同时输入角色图和参考 MP4 的公开用法，也未核实单次按量价。 [官方目录](https://github.com/AgnesAI-Labs/AgnesAI-Models/blob/main/MODEL_CATALOG.md) |

## 成片流水线与素材分析

| 工具 | 用途 | 验证边界 |
| --- | --- | --- |
| **infinite-creation** | 小说或剧本到长视频，有章节、人物设定与素材库、分镜审核、单镜重做、断点续跑、配音字幕和合片。 | 源码已有 RunningHub 上传、提交、轮询、下载和内置 H3 工作流。单镜能否同时接本地角色图和 MP4、实际费用及充值门槛待验证。项目为 PolyForm Noncommercial，商业用途需另行授权。 [仓库](https://github.com/SwotAtmk/infinite-creation) · [RunningHub 实现](https://github.com/SwotAtmk/infinite-creation/blob/main/lib/core/runninghub.js) |
| **OpenMontage** | 用 Codex 等 Agent 驱动脚本、分镜、素材、旁白、字幕及合成。Backlot 显示素材、进度和费用。 | 可以从本地参考视频开始分析，也可以使用自有 fal Key。仓库中的 US$1.33 是一条 60 秒样片的成本记录。 [仓库](https://github.com/calesthio/OpenMontage) · [Backlot](https://github.com/calesthio/OpenMontage/tree/main/backlot) |
| **claude-video（Watch）** | 给 Codex 等 Agent 分析本地 MP4 或视频链接，提取时间戳、字幕、关键帧和动作。 | 用于拆动作和镜头。生成与剪辑交给其他工具。不同分析后端的数据处理位置有差异。 [仓库](https://github.com/bradautomates/claude-video) |

## 本次实测记录

1. 从开源画布资产库确认了「哈基米统治世界」MP4，上传到 Cloudflare Worker + KV。图片与视频直链均验证过。视频完整下载与原件逐字节一致，分段读取返回 HTTP 206。
2. 把直链写进 Canvas 草稿。第一次 H3 请求因第三方渠道拒绝 480P 而失败。后续任务拿到上游任务 ID，查询请求返回 HTTP 200，但任务最终状态仍为 `failed`，错误为 `1000 internal error`。上游未提供足够信息判断是素材读取问题还是生成内部故障。
3. 按要求停掉了 Mac 本地上传桥，并关闭 Cloudflare Worker 公网入口。旧直链已不可访问，KV 存储已保留。
4. 其他工具的结论来自文章、仓库与官方文档。BeefTV、ComfyUI 模板和万相等尚未用这组素材做付费试跑。

## 首轮试用验收

- [ ] 用 BeefTV 官方替换模板，确认同一任务能同时选本地灰猫图和本地 MP4，素材能完成上传。
- [ ] 提交前看费用预估、计费渠道、是否需要预充值，以及失败时的扣费规则。
- [ ] 用 4～8 秒片段测试，重点看猫爪动作、前景人手、原机位和人物一致性。
- [ ] 多镜头项目分别验证角色图复用、单镜重做、字幕和导出。以后批量做课本动画时，再比较两套成片流水线。
