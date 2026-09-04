# Agent Coding 软件开发碎片式学习

- 目的性：学习当下效率最高的软件开发流，并借此机会学习软件开发的**项目管理，测试运维，部署**的相关技能

## 基础概念

### Agent

- Agent就是有机系统
- 具有感知、状态记忆、根据记忆执行操作的能力
- 我们的大模型具备语言的能力，语言具备建模能力，但是缺少感知周围系统，记忆状态（上下文窗口有限），执行操作的能力
- 所以我们给ai提供向外界调用工具的能力（MCP）其可以向外界调用工具

### MCP（ [Model Context Protocol ](https://modelcontextprotocol.io/introduction)）

#### MCP的结构（本体形态）

- MCP（模型上下文协议）是模型和工具的中间层，是一个规约和接口

> MCP 是一种开放的、标准化的通信协议，用于规范大语言模型（LLMs）访问和与外部数据源及工具交互的方式。它定义了一套通用接口，使 AI 系统能够安全、一致地连接到各种外部资源，而无需为每个资源编写定制集成代码。

- MCP采用主机--服务端--客户端模式去实现对工具的远程连接
- 相交于`Function Calling`这种范式，MCP具有状态记忆的特点

```
┌─────────────────────────────────────────────────┐
│                   Host 主机                     │
│  (Claude Desktop、VS Code插件、Cursor、Cline)    │
│  负责：用户交互、LLM调用、安全策略、任务编排        │
└───────────┬───────────────────┬─────────────────┘
            │                   │
┌───────────▼───────┐ ┌─────────▼──────────┐
│  MCP Client 1     │ │  MCP Client 2      │
│  (与服务器1:1连接) │ │  (与服务器1:1连接)   │
└───────────┬───────┘ └─────────┬──────────┘
            │                   │
┌───────────▼───────┐ ┌─────────▼──────────┐
│  MCP Server 1     │ │  MCP Server 2      │
│  (文件系统)        │ │  (PostgreSQL数据库) │
└───────────────────┘ └────────────────────┘
```

- Host可以编排MCP客户端，MCP客户端可以和MCP服务器实现端到端通信

#### MCP主机

目的：

- 提供用户界面和对话体验

- 调用大语言模型进行推理和决策

- 创建和管理多个 MCP 客户端实例

- 执行安全策略和用户授权检查

- 聚合来自多个 MCP 服务器的上下文信息

- 处理工具调用的结果并展示给用户

#### MCP客户端

- 由 Host 创建，每个客户端只与一个 MCP 服务器建立 1:1 的隔离连接
- **端到端**的服务器连接，持久交互

目的：

- 为每个服务器建立独立的有状态会话
- 处理协议版本协商和能力交换
- 双向路由 JSON-RPC 消息
- 管理订阅和实时通知
- 维护服务器之间的安全边界（防止跨服务器攻击）

#### MCP服务器

- 实现了 MCP 协议的轻量级程序，负责封装特定的外部资源或功能
- 本质上是对外部系统实现的功能的一个封账和规约
- 具有隔离和状态记录的好处

目的：

- 通过 MCP 原语公开自己的能力（工具、资源、提示）
- 执行客户端发来的请求
- 维护与外部系统的连接（如数据库连接、API 会话）
  - **提供一个与真正的外部系统的中间层**
- 返回标准化格式的响应

#### MCP的实现

MCP范式的**规约**有两种实现方式

##### 标准输入输出流(进程间通信)实现

- 即把MCP服务器变为MCP host的一个子进程（Host-fork）
- 子进程与Host的客户端之间实现标准输入输出流管道的进程间通信
- 通过进程的 stdin/stdout 管道交换 JSON-RPC 消息

原理：

```
Host 进程
  │
  ├── fork() 子进程
  ├── stdin 管道 → 发送请求到服务器
  └── stdout 管道 ← 接收服务器响应
```

**优点**

- 零网络开销，速度最快
- 无需配置端口和防火墙
- 通信完全在本地，安全性最高
- 生命周期与 Host 绑定，自动清理

**缺点**

- 只能运行在同一台机器上
- 每个客户端需要一个独立的服务器进程
- 无法在多个 Host 之间共享

配置方式：

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
    }
  }
}
```

##### HTTP/SSE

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



#### MCP的功能（本体能力）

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



##### Resources获取资源能力

- 对应智能体的**感知能力**
- 模型可以列出和读取的只读数据源，提供上下文信息。
- 纯只读操作，不会改变系统状态

#####  Prompts（提示模板）：复用指令

- 对应智能体的**状态记忆能力**
- 预定义的提示词模板，帮助用户完成特定任务
- 封装了复杂的指令和工作流
- 可以接受参数进行定制可以引用工具和资源
- 由用户触发使用



#### MCP工作流

##### 初始化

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

##### 用户请求与LLM决策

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

##### 工具调用与授权

- Host 拦截工具调用请求，检查权限策略

- 如果需要用户授权，显示确认对话框："Claude 想要执行 SQL 查询，是否允许？"

- 用户点击 "允许"

- Host 将工具调用请求转发给对应的 MCP 客户端

##### 服务器执行与响应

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

##### 结果处理与展示

- MCP 客户端将响应返回给 Host

- Host 将工具调用结果添加到对话上下文中

-  Host 再次调用 Claude LLM，让它基于查询结果生成自然语言回答

- Claude 生成最终回答并展示给用户

