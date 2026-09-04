---
topic: "用户请求与LLM决策"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 用户请求与LLM决策

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

- 用户输入："帮我查询数据库中用户表的前 10 条记录"

- Host 将用户请求发送给 Claude LLM

- LLM 分析请求，决定需要使用`query_database`工具

- LLM 生成工具调用请求：

```json
{
  "name": "query_database",
  "parameters": { "sql": "SELECT * FROM users LIMIT 10;" }
}
```
