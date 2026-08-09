---
topic: "矩阵类型"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 矩阵类型

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

GLSL 用 `matnxm` 表示 n 列 m 行的矩阵（**注意：列优先！**），图形学中最常用 `mat4`（4x4 变换矩阵）

```glsl
mat4 model = mat4(1.0); // 单位矩阵（对角线为1）
vec4 transformedPos = model * vec4(position, 1.0); // 矩阵 × 向量
```
