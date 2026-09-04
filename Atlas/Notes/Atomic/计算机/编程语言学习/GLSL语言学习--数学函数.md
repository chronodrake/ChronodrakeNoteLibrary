---
topic: "数学函数"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 数学函数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

```glsl
float x = 0.5;
float y = sin(x); // 正弦（还有 cos, tan, asin, acos）
float z = pow(x, 2.0); // 幂次
float w = clamp(x, 0.0, 1.0); // 限制在 [min, max] 范围内
float absVal = abs(-1.0); // 绝对值
```
