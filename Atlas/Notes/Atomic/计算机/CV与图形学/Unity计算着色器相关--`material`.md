---
topic: "`material`"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# `material`

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

```
renderer.material
```

Unity 通常会为该 Renderer 创建一份材质实例，使修改不影响其他对象。

优点：

- 可以独立修改。

缺点：

- 会增加材质实例；
- 可能破坏批处理；
- 需要注意生命周期。

------
