---
topic: "`sharedMaterial`"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# `sharedMaterial`

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

```
renderer.sharedMaterial
```

返回共享材质。

修改它会影响所有使用同一材质的 Renderer：

```
Renderer A ─┐
Renderer B ─┼→ Shared Material
Renderer C ─┘
```
