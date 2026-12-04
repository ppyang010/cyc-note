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

## BeefTV 主体替换多少钱

**模板使用 Seedance 2.0 Fast，费用由实际选中的模型渠道结算。** 源码明确识别 BeefAPI 的 `seedance-2.0-fast` 和火山方舟的 `doubao-seedance-2-0-fast-*`，也识别 `dreamina-seedance-2-0-fast-*` 这类模型 ID。其他渠道需声明多模态参考、视频和图片输入、分辨率与时长能力。BeefAPI 虽然提供 H3、可灵、万相和 Seedance 2.5，但这些属于整个平台的模型目录，当前主体替换实现还显式排除了 Seedance 2.5。 [模板兼容源码](https://github.com/glanderness/BeefTV/blob/main/backend/internal/canvasworkflow/replacement.go) · [BeefAPI 视频模型](https://docs.beeftv.cn/docs/api/videos)

| 渠道 | 怎么付 | 这条片子大概多少钱 |
| --- | --- | --- |
| **BeefAPI** | 桌面端账号钱包预充值，官方文档列出微信、支付宝和国际银行卡。任务按预估上限预扣，成功按实际用量结算，失败自动退回预扣。 | **账号实际报价未核实**。匿名价格接口没有返回 `seedance-2.0-fast` 的报价行，仓库中的测试价格不能当成钱包价格。选中模型并填入视频后，看桌面费用预估，或用账号授权调用 `/v1/pricing/estimate`。 [账号钱包](https://docs.beeftv.cn/docs/backend/desktop-account) · [预估接口](https://docs.beeftv.cn/docs/api/reference/estimate-pricing) · [结算](https://docs.beeftv.cn/docs/api/videos) |
| **自有火山方舟 API** | 在 BeefTV 选兼容的方舟渠道，使用自己的账号 Key，由方舟按量结算。含视频输入的 Seedance 2.0 Fast，480p/720p 官方单价 **¥22／百万 Token**（无视频输入为 ¥37）。 | 按 720p、1280×720、24 fps、单片段估算。**4 秒输入 + 4 秒输出约 ¥3.80**，**8 秒输入 + 8 秒输出约 ¥7.60**。模板分段或补帧、方舟最低用量规则和实际用量可能改变金额。 [火山方舟定价](https://docs.volcengine.com/docs/ark/model-pricing?lang=zh) |

## 各工具支持的模型、付费和自带 API

这张表记录与本次视频需求相关的模型和渠道。自带 API 分两种：用自己的平台账号 Key，或者接自己的网关地址和协议。接入前还要核对视频参考和本地上传是否在该渠道开放。

| 工具 | 相关模型 | 怎么付费 | 自带 API 能力 |
| --- | --- | --- | --- |
| **BeefTV** | BeefAPI 有 Seedance 2.5、2.0、2.0 Fast、2.0 Mini、MiniMax H3/H3 BeefTV、可灵 v3、万相 3.0。主体替换模板优先用 2.0 Fast。 | 桌面软件和模型费用分开。BeefAPI 预充值按量结算，方舟等外部渠道由各自账号结算。此次确证的单价和估算见上节。 | **支持自有 Key 和兼容渠道**，可配置 Base URL 与协议。对主体替换还需校验模型能力和素材上传。 [功能](https://docs.beeftv.cn/docs/overview/features) · [视频模型](https://docs.beeftv.cn/docs/api/videos) |
| **ComfyUI Desktop** | 示例有 Seedance 2.x、可灵、Vidu、HappyHorse 等合作节点，也能跑 Wan、LTX 等本地工作流。 | 本地推理使用自己的硬件。合作节点用 Comfy Credits。Seedance 2.0 Fast 含视频输入 **0.996 积分／千 Token**，720p 输入输出各 4 秒约 **172.1 积分**，各 8 秒约 **344.2 积分**，未计最低用量调整。 | 官方合作节点按 Comfy 账户结算。用自己的厂商 Key，需要该厂商或第三方的专用节点，或自行接 HTTP。 [合作节点](https://docs.comfy.org/tutorials/partner-nodes/overview) · [官方定价](https://docs.comfy.org/tutorials/partner-nodes/pricing) · [Muapi 节点示例](https://muapi.ai/docs/comfyui) |
| **fal Playground** | 可灵 2.6/3.0 Motion Control，以及其他视频模型。 | fal 按量。可灵 v2.6 Standard **US$0.07／输出秒**，V3 Standard **US$0.126／秒**，V3 Pro **US$0.168／秒**。 | API 用自己的 **fal Key**，Playground 使用 fal 账号。 [官方价格](https://fal.ai/kling-motion-control) |
| **Open Generative AI** | 云端走 Muapi 的可灵、Veo、Seedance、Wan、海螺等，桌面可接本地或远端 Wan2GP。 | Muapi 官方是 Stripe 预充 Credits、按次扣除、API 无月费，积分不失效。视频价格随模型、时长、清晰度变动，精确金额看模型页或 `estimate-cost`。 | **支持自己的 Muapi Key**。桌面可配置 Wan2GP，任意其他视频网关的直接接入未确认。 [仓库](https://github.com/Anil-matcha/Open-Generative-AI) · [Muapi 计价](https://muapi.ai/docs/pricing) |
| **Open Storyboard Canvas** | 已核对 H3/H3 Max、海螺 2.3/02、Seedance 预设，也有自定义渠道。 | 用所配上游账号或中转渠道的价格。此次 Packy 渠道的真实扣费未查询。 | **支持自带 Key、自定义渠道**。v0.2.2 的 H3 本地参考视频入口有限。 [模型预设](https://github.com/ganbo-gab/open-storyboard-canvas/blob/v0.2.2/src/features/channels/presets/videoModels.ts) |
| **infinite-creation** | RunningHub 随附 MiniMax H3 视频工作流，也可自接 ComfyUI 工作流。 | 非商业使用的软件许可免费，实际费用看本机算力或 RunningHub 工作流，模板单镜价格和账号门槛未核实。 | **支持自己的 RunningHub Key、ComfyUI 服务和文本模型服务配置**。 [配置示例](https://github.com/SwotAtmk/infinite-creation/blob/main/config.example.json) · [RunningHub API](https://www.runninghub.cn/runninghub-api-doc-cn/) |
| **OpenMontage** | 官方示例用 fal 的 Kling v3 做视频片段，另有旁白、素材和渲染工具。 | 各提供方分别结算。仓库给出的 US$1.33 是 60 秒样片成本，不作为统一单价。 | **支持自有 fal Key 等服务凭据**，其他供应商看生产管线所用适配器。 [项目和样片](https://github.com/calesthio/OpenMontage) |
| **claude-video（Watch）** | 使用 Codex、Claude、Gemini 等分析视频，可用本地 WhisperX 转录。 | 本地 WhisperX 不收转录 API 费用，Agent 和云端分析用量按对应服务结算。视频生成无适用报价。 | 可用自己的 Agent 登录和受支持的分析后端，Gemini 文件分析与本地转录是不同路线。 [仓库](https://github.com/bradautomates/claude-video) |
| **阿里云百炼 CLI** | 万相 2.7 视频编辑、万相 2.6/2.7 参考生视频、万相 3.0 等。 | 北京区万相 2.7 视频编辑 720p **¥0.60／秒**，输入输出均计费。万相 2.6 R2V Flash 另有更低单价，具体模式见价格表。 | **自己的百炼 Key**，可从命令行传本地文件。 [CLI](https://help.aliyun.com/zh/model-studio/cli/video) · [计费](https://help.aliyun.com/zh/model-studio/model-pricing) |
| **火山方舟** | Seedance 2.0、Fast、Mini，定价表也列 Seedance 2.5 系列。 | Seedance 2.0 / Fast / Mini 含视频输入的 480p/720p 档分别为 **¥28／¥22／¥14 每百万 Token**。官方说明成功出片计费。 | **自己的方舟 Key**，可给兼容的 BeefTV 或其他客户端使用。 [官方定价](https://docs.volcengine.com/docs/ark/model-pricing?lang=zh) |
| **MiniMax 官方 API** | H3、H3 Max、Highspeed、Lite 等，地区模型清单有差异。 | 官方 H3 文档把 API 指向按量购买。这里没有核实官方现行单次价格，第三方渠道与官方账单分开。 | **自己的 MiniMax Key**，可在支持 V2 协议的工具接入。 [国内 API](https://platform.minimax.cn/docs/api-reference/video-generation-v2-create) · [官方价格](https://platform.minimax.io/docs/pricing/overview#models/video) |
| **Runway Dev** | 例：Gen-4.5、Gen-4 Turbo、Act-Two、Veo 系列。参考能力随端点变化。 | 开发者积分 **US$0.01／积分**。Gen-4.5 12 积分／秒，Gen-4 Turbo 5 积分／秒，即 **US$0.12／秒** 和 **US$0.05／秒**。 | **自己的 Runway API Key**，支持官方临时上传。 [官方定价](https://docs.dev.runwayml.com/guides/pricing/) · [上传](https://docs.dev.runwayml.com/assets/uploads/) |
| **Agnes AI** | 公开目录含 `agnes-video-v2.0`、`agnes-image-2.1-flash`、`agnes-2.5-flash` 等。 | 官方 GitHub 快照列 Token Plan Starter / Plus / Pro 为 **US$4／10／50**，有视频配额。现行订阅周期、是否提供独立按量价及最新额度需看控制台。 | **自己的 Agnes API Key**。文本接口兼容 OpenAI，视频需客户端实现 Agnes 提交和轮询协议。 [模型、额度和价格快照](https://github.com/AgnesAI-Labs/AgnesAI-Models/blob/main/MODEL_CATALOG.md) |
| **Cloudflare Worker + KV、Clash** | 先前用于提供素材链接，现已停用。 | 当时使用 Workers/KV 免费额度，未开通 R2。二者不产生模型调用费用。 | Worker 的上传密钥与模型 API Key 各自独立，Clash 负责转发。 [KV 限制](https://developers.cloudflare.com/kv/platform/limits/) |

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
