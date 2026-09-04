---
topic: "MCP的功能（本体能力）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# MCP的功能（本体能力）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

##### Tools执行工具

- 智能体的本体能力，通过tools执行工具对外部的context产生影响
- 会**改变系统状态**（写文件、发邮件、创建数据库记录）
- 需要用户显式授权才能执行
- 可以**接受参数**并返回结果
- 支持**异步执行**和进度报告（任务的规约） 

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/index.js";

const server = new McpServer({
  name: "calculator",
  version: "1.0.0"
});

server.tool("add", "Add two numbers", {
  a: z.number().describe("First number"),
  b: z.number().describe("Second number")
}, async ({ a, b }) => {
  return {
    content: [{ type: "text", text: String(a + b) }]
  };
});
```

- 使用ts或者Python实现
- 一个MCP服务器，对外暴露改变全局状态的接口（可以通过函数装饰器实现）

```python
```
