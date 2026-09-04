---
topic: "标准输入输出流(进程间通信)实现"
source: "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
source_path: "计算机/编程语言学习/Agent Coding 软件开发碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]"
---
# 标准输入输出流(进程间通信)实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Agent Coding 软件开发碎片式学习]]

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
