---
topic: "向量类型"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 向量类型

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

GLSL 用 `vecn` 表示 n 维浮点数向量，`ivecn` 表示整数向量，`bvecn` 表示布尔向量。

**常用场景**：

- `vec2`：纹理坐标 (u, v)
- `vec3`：位置 (x, y, z)、颜色 (r, g, b)
- `vec4`：齐次坐标 (x, y, z, w)、带透明度的颜色 (r, g, b, a)
