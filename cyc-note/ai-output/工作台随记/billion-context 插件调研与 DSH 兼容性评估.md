---
dsh_workbench_id: 53267205-cb5a-41a4-838d-e53120e60689
title: billion-context 插件调研与 DSH 兼容性评估
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-20c2d26a-6e79-4dcc-9d1e-8eb0e07c1403
created: 2026-12-26T14:32:20.726Z
updated: 2026-12-26T14:32:20.726Z
---
## 核心结论

- 插件正确名称为 [billion-context](https://github.com/ranxianglei/billion-context)，调研时 npm 最新版本为 `0.1.216`，支持 DSH Desktop 和 Web 插件界面。
- **值得试用，建议先在独立 DSH 配置中验证，暂不接入日常 `desktop` 配置。**
- 适合大量读取文件、执行命令和持续开发的长会话。短会话、订阅额度充足或频繁需要精确引用历史原文的场景，收益有限。
- 当前仅完成公开资料和本机源码核对，未安装插件或修改配置。

## 工作原理

通过本地代理接管客户端与模型 API 之间的请求，在会话变长后压缩历史上下文。

- 将较早的会话历史压缩为摘要。
- 使用 `search_context` 检索历史线索，使用 `decompress` 恢复原文。
- DSH 本地仍保留完整聊天记录，减少的是实际发送给模型的上下文。
- “十亿 token”指长会话累计处理能力，模型本身的上下文窗口没有扩大。

## 评测表现

[项目收录的 1,500 项评测](https://github.com/ranxianglei/billion-context/tree/master/benchmarks/third-party-1500)基于 `0.1.202`，编程场景使用 Pi，尚不能直接代表 DSH 的实际表现。

| 场景 | 评测结果 |
|---|---|
| 多轮代码定位 | F1 从 0.2928 升至 0.3097，费用降低 58.3% |
| 长对话记忆 | 平均输入从 106k 降至 30.5k，准确率从 83.2% 降至 79.2% |
| 长文本精确检索 | 精确匹配率从 69% 降至 27% |

长对话记忆场景在独立会话、无跨会话缓存复用的条件下，费用降低 71.1%。当前缀缓存高度复用时，全量历史反而更便宜。

**压缩存在信息损失，成本收益也受缓存复用情况影响。**

## 当前 DSH 环境的兼容性风险

### 原生压缩冲突

启用插件后会关闭 DSH 原生自动压缩，Web 配置还会停用原生 `/compact`。如果模型请求绕过插件代理，可能导致两套压缩机制均未生效。

### Codex 订阅链路

本机已安装 `dsh-plugin-subscriptions@0.9.13`。

- Codex 请求通过 `proxiedFetch` 发出。
- 自定义代理生效时，订阅插件使用独立导入的 `undici.fetch`，可能绕过 billion-context 的全局请求拦截。
- 该风险来自源码分析，尚未进行带账号的实际验证。

### 与 dsh-context 共存

本机已有 `dsh-context@0.77.0`，无需提前卸载。

- 两个插件的上下文统计口径不同，显示数字存在差异属于可能的正常情况。
- billion-context 展示代理压缩后实际发送的上下文量。
- 可将其页签改名为「压缩账本」，方便区分。

### 数据与安全

- 本地会话持久化默认开启，涉及公司代码或敏感材料时需确认数据保留策略。
- 避免将管理面板暴露到局域网。
- 如用于 Claude Code Auto Mode，需单独审查默认开启的本地替代安全判定功能。

## 后续验证事项

- [ ] 创建独立 DSH 配置，使用非敏感长任务试用。
- [ ] 先验证 DeepSeek 请求链路。
- [ ] 再验证日常使用的 Codex 订阅链路。
- [ ] 使用 `/acp` 确认请求确实进入代理，并发生实际压缩。
- [ ] 指定一段早期会话原文，验证检索与解压恢复能力。
- [ ] 两条链路均通过验证后，再考虑迁入日常 `desktop` 配置。

## 参考资料

- [GitHub 项目仓库](https://github.com/ranxianglei/billion-context)
- [npm 最新版本](https://registry.npmjs.org/billion-context/latest)
- [DSH 接入文档](https://github.com/ranxianglei/billion-context/blob/master/docs/clients.md#dsh-deepseek-harness)
- [DSH 补丁文件](https://github.com/ranxianglei/billion-context/blob/6a641f378537e06e7430ec90c9abf035ffa12377/dsh.bundle.patch.yml)
- [插件配置文档](https://github.com/ranxianglei/billion-context/blob/master/docs/configuration.md)