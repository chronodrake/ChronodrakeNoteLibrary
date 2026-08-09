---
topic: "在 GLSL 中声明 Uniform"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 在 GLSL 中声明 Uniform

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

在顶点或片段着色器中添加 `uniform` 关键字：

```glsl
// 顶点着色器
#version 330 core
layout (location = 0) in vec3 aPos;
uniform mat4 transform; // 新增：变换矩阵（CPU 传来的）
void main() {
    gl_Position = transform * vec4(aPos, 1.0); // 用矩阵变换顶点！
}

// 片段着色器
#version 330 core
out vec4 FragColor;
uniform vec3 ourColor; // 新增：颜色（CPU 传来的）
void main() {
    FragColor = vec4(ourColor, 1.0);
}
```
