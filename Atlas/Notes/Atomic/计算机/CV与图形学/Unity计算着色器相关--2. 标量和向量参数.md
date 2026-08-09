---
topic: "2. 标量和向量参数"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 2. 标量和向量参数

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

例如：

```
_Intensity
_DensityScale
_SmokeAbsorption
_FireColor
```

C# 设置：

```
material.SetFloat("_Intensity", 5.0f);
material.SetColor("_FireColor", Color.red);
```
