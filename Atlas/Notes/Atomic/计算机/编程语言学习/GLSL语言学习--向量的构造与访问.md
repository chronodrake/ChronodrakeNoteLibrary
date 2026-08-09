---
topic: "向量的构造与访问"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 向量的构造与访问

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

```glsl
// 构造
vec3 position = vec3(1.0, 2.0, 3.0);
vec4 color = vec4(position, 1.0); // 用 vec3 拼 vec4

// 访问（支持 .x/.y/.z/.w 或 .r/.g/.b/.a 或 .s/.t/.p/.q）
float x = position.x;
float red = color.r;
vec2 xy = position.xy; // 支持“混合”访问（swizzling）
vec3 yzx = position.yzx; // 甚至可以打乱顺序！
```
