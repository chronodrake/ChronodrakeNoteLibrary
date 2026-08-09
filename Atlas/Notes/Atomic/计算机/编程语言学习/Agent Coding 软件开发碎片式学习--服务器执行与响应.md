---
topic: "服务器执行与响应"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 服务器执行与响应

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- MCP 客户端通过 stdin 将 JSON-RPC 请求发送给服务器：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "query_database",
    "arguments": { "sql": "SELECT * FROM users LIMIT 10;" }
  }
}
```

- PostgreSQL 服务器连接数据库，执行 SQL 查询
- 服务器将结果格式化为 JSON-RPC 响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [{
      "type": "text",
      "text": "| id | name | email |\n|----|------|-------|\n| 1 | Alice | alice@example.com |\n..."
    }]
  }
}
```
