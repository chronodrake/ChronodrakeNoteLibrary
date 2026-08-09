---
topic: "工具调用与授权"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 工具调用与授权

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- Host 拦截工具调用请求，检查权限策略

- 如果需要用户授权，显示确认对话框："Claude 想要执行 SQL 查询，是否允许？"

- 用户点击 "允许"

- Host 将工具调用请求转发给对应的 MCP 客户端
