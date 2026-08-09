---
topic: "1. Constant Buffer"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 1. Constant Buffer

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

用于小型数值：

```
float
Vector
Color
Matrix
```

例如：

```
CBUFFER_START(UnityPerMaterial)
    float4 _FireColor;
    float _Intensity;
    float _SmokeAbsorption;
CBUFFER_END
```

数据流：

```
C# / Material 数值
       ↓
Constant Buffer
       ↓
GPU Shader
```

------
