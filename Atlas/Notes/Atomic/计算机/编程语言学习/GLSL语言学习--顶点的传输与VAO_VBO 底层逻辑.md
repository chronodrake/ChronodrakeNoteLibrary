---
topic: "顶点的传输与VAO/VBO 底层逻辑"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 顶点的传输与VAO/VBO 底层逻辑

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

`glGenBuffers`→`glBindBuffer`→`glBufferData`→`glGenVertexArrays`→`glBindVertexArray`→`glVertexAttribPointer`

**VAO 不存储顶点数据**，顶点数据只存在 VBO 里，并且最终会传到 GPU 显存中。VAO 的本质是「顶点属性的状态描述符集合」，只记录「GPU 该怎么从 VBO 里读取数据」
