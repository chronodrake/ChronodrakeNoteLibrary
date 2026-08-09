---
topic: "`glUseProgram`：绑定着色器程序"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# `glUseProgram`：绑定着色器程序

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

这个函数应用于核心的while循环里面，实现逐帧绘制

这是这个阶段**第一次真正和 GPU 交互**：

- **CPU / 驱动层**：更新 OpenGL 上下文的当前状态，标记「接下来的绘制都使用这个着色器程序」；同时驱动把链接好的 GPU 程序二进制文件，通过 PCIe 总线，**DMA 传输到 GPU 的显存中**，加载到 GPU 的指令缓存（Instruction Cache）里，让 GPU 的着色器核心可以直接读取执行。
- **性能点**：频繁调用`glUseProgram`会导致 GPU 指令缓存刷新，造成性能损耗，这也是渲染优化中「合批」的核心原因之一 —— 尽量减少着色器切换。```

```cpp
glUseProgram(shaderProgram);
```
