---
topic: "初始化"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 初始化

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- 用户启动 VS Code Claude 插件（Host）

- Host 读取配置文件，发现已配置的 PostgreSQL MCP 服务器

- Host 创建一个 MCP 客户端，启动 PostgreSQL 服务器子进程（stdio 传输）

- 客户端发送`initialize`请求进行握手

- 服务器返回自己的能力列表

```json
{
  "tools": [
    {
      "name": "query_database",
      "description": "Execute a SQL query on the database",
      "inputSchema": { "type": "object", "properties": { "sql": { "type": "string" } } }
    }
  ]
}
```
