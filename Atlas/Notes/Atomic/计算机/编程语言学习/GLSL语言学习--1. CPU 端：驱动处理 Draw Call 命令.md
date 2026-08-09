---
topic: "1. CPU 端：驱动处理 Draw Call 命令"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 1. CPU 端：驱动处理 Draw Call 命令

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

- 驱动首先做合法性校验：当前 OpenGL 上下文是否绑定了有效的 VAO、着色器程序？启用的顶点属性是否有对应的 VBO 绑定？校验失败会直接生成 GL 错误。
- 驱动把这个 Draw Call，翻译成 GPU 能理解的硬件指令包，添加到驱动的图形命令队列中，CPU 继续执行后续代码。
- 驱动会做「批处理」：不会每个 Draw Call 都提交一次命令，而是攒一批命令，等到队列满了、或者你调用`glFlush`/`glfwSwapBuffers`时，再一次性把整个命令包通过 PCIe 总线提交给 GPU。
