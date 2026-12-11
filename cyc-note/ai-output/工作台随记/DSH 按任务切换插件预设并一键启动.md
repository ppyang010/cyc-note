---
dsh_workbench_id: 0103fb85-88ba-8184-961c-c913530301ea
title: DSH 按任务切换插件预设并一键启动
kind: spark
tags: []
folder_ids: []
session_ids:
  - session-e149437c-0bff-4aa6-942a-2572873eb116
created: 2026-11-25T09:12:20.463Z
updated: 2026-11-25T09:12:20.463Z
---
把 DSH 的 profile、插件开关、patch 列表、Web 端口和是否打开浏览器组合成可复用的启动预设。比如「轻量对话」只开常用插件，「日常开发」加载开发工具，「插件调试」用独立端口启动。界面里勾选插件，保存为 DSH 原生 patch，启动时用 `--patch` 叠加到基础 profile。预设可以并行运行，遇到配置冲突可切回上一次能启动的预设。

原帖提供了一个 Windows Python/tkinter 启动器。可进一步探索启动前预览插件的最终启用状态和配置来源，检查端口占用，并用同一任务对照轻量预设与常用预设的输入 token，验证实际节省，避免把插件开关当成已测得的节省。

原帖：https://www.52pojie.cn/thread-2139493-1-1.html
源码：https://github.com/etkane/gsh-Launcher-Multi-configuration