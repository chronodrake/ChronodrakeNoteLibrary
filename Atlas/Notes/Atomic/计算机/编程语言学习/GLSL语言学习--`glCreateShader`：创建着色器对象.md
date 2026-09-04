---
topic: "`glCreateShader`：创建着色器对象"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# `glCreateShader`：创建着色器对象

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

```cpp
unsigned int vertexShader = glCreateShader(GL_VERTEX_SHADER);
```

  - **CPU / 驱动层**：驱动在系统内存中创建一个着色器管理对象，记录着色器类型（顶点 / 片段 / 计算）、源码指针、编译状态、编译后的中间代码，**完全不涉及 GPU 操作**，只是驱动的 CPU 端资源管理。
  - **本质**：相当于在 C++ 里创建了一个源码文件的容器，还没有做任何编译。
