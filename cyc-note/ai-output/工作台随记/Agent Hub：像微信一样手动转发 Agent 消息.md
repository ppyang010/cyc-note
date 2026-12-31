---
dsh_workbench_id: 3d3ac8d9-7bc5-8a1e-96d2-3228c17650eb
title: Agent Hub：像微信一样手动转发 Agent 消息
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-84b5a8eb-b5f0-4999-8782-a7d1bf4d3607
created: 2026-12-31T08:50:08.256Z
updated: 2026-12-31T08:50:08.256Z
---
怎么比较方便地手动在 Agent 之间传递消息？

想做一个 Agent Hub，优先考虑做成 DSH 插件，连接 DSH、Codex、Claude Code 等客户端里已经存在的独立会话。由我决定转发什么、发给谁、什么时候发送。每个会话保留自己的上下文。

核心交互像微信转发。鼠标移到一条回复上，点击「转发给 Agent」，按项目、名称或运行状态找到具体会话。输入框自动带上原消息和来源，可以编辑、加附言、选择是否携带更多上下文，确认后再发送。支持把结果回复到原会话。

三个入口：消息旁的转发按钮、全局 Agent 通讯录、支持引用和回复的消息收件箱。

例如把 Claude 的需求分析转给已有的 Codex 开发会话，附言「按这个方案实现，先给我看计划」，再把实现结果转给另一个 Agent 审查，最后把审查意见转回原开发会话。

重点参考 CCMessage 的网页转发交互 https://github.com/helefee/CCMessage 。另可参考 hcom 的终端管理面板 https://github.com/aannoo/hcom 、ACC 的独立会话通信 https://github.com/automatis-tools/agents-can-communicate 和 agmsg 的本地消息机制 https://github.com/fujibee/agmsg 。

待验证：DSH 与各客户端能否向指定的已有会话写入消息、唤醒空闲会话并将回复送回来源会话。CCMessage 对 DSH 的直接支持尚未确认。