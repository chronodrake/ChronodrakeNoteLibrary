---
topic: "向量操作"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 向量操作

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

```glsl
vec3 a = vec3(1.0, 2.0, 3.0);
vec3 b = vec3(4.0, 5.0, 6.0);

float len = length(a); // 向量长度
vec3 norm = normalize(a); // 单位化向量
float dotProd = dot(a, b); // 点积
vec3 crossProd = cross(a, b); // 叉积（仅 vec3）
vec3 mixed = mix(a, b, 0.5); // 线性插值：a*(1-t) + b*t
```
