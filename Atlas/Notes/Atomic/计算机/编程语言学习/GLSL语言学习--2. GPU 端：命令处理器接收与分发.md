---
topic: "2. GPU 端：命令处理器接收与分发"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 2. GPU 端：命令处理器接收与分发

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

GPU 的**命令处理器（Command Processor，CP）** 是 GPU 的前端核心，它接收到 CPU 发来的命令包，解析后，把任务分发给 GPU 对应的硬件单元，首先是**顶点获取单元（Vertex Fetch Unit）**。
