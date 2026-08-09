---
topic: "结果处理与展示"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 结果处理与展示

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- MCP 客户端将响应返回给 Host

- Host 将工具调用结果添加到对话上下文中

-  Host 再次调用 Claude LLM，让它基于查询结果生成自然语言回答

- Claude 生成最终回答并展示给用户
