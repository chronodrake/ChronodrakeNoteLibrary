---
topic: "`glGenBuffers`+`glBindBuffer`：创建并绑定 VBO"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# `glGenBuffers`+`glBindBuffer`：创建并绑定 VBO

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

- **CPU / 驱动层**：`glGenBuffers`在系统内存中创建一个缓冲管理对象，记录缓冲类型、大小、显存地址、使用标记；`glBindBuffer`更新 OpenGL 上下文的状态，把当前`GL_ARRAY_BUFFER`目标绑定到这个 VBO，后续的操作都针对这个 VBO 生效，**无 GPU 操作**。

```cpp
    // 创建 VAO（顶点数组对象）和 VBO（顶点缓冲对象）
    unsigned int VBO, VAO;
    glGenVertexArrays(1, &VAO);
    glGenBuffers(1, &VBO);

	 // 绑定 VAO（后续操作都记录在 VAO 中）
    glBindVertexArray(VAO);

	 // 绑定 VBO 并上传顶点数据
    glBindBuffer(GL_ARRAY_BUFFER, VBO);
```
