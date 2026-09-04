---
topic: "HTTP/SSE"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# HTTP/SSE

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- MCP 服务器作为独立的 HTTP 服务运行，客户端通过 POST 请求发送指令，服务器通过 SSE 流返回响应

```
Host 客户端                    MCP 服务器
  │                              │
  │  POST /sse (建立连接)        │
  │ ──────────────────────────→ │
  │                              │
  │  POST /call (调用工具)       │
  │ ──────────────────────────→ │
  │                              │
  │  SSE 流 (返回结果)           │
  │ ←────────────────────────── │
```
