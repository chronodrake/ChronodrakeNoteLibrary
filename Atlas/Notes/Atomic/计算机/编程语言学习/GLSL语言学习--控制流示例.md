---
topic: "控制流示例"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 控制流示例

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

```glsl
// if-else
float intensity = 0.8;
vec3 color;
if (intensity > 0.5) {
    color = vec3(1.0, 0.0, 0.0);
} else {
    color = vec3(0.0, 0.0, 1.0);
}

// for 循环（注意：循环次数最好是“常量”，否则 GPU 可能无法优化）
for (int i = 0; i < 10; i++) {
    // 做一些重复计算
}
```
