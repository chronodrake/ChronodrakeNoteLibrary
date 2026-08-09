---
topic: "自定义函数"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 自定义函数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

GLSL 支持自定义函数，方便代码复用（比如后面写光照计算时）：

```glsl
// 函数声明（必须在使用前）
vec3 calculateLight(vec3 normal, vec3 lightDir);

void main() {
    vec3 normal = vec3(0.0, 1.0, 0.0);
    vec3 lightDir = normalize(vec3(1.0, 1.0, 0.0));
    vec3 finalColor = calculateLight(normal, lightDir);
    FragColor = vec4(finalColor, 1.0);
}

// 函数定义
vec3 calculateLight(vec3 normal, vec3 lightDir) {
    float diff = max(dot(normal, lightDir), 0.0); // 漫反射计算
    return diff * vec3(1.0, 1.0, 1.0);
}
```
