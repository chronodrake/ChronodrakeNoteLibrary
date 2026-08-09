---
topic: "Shader 的目的"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Shader 的目的

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Shader 定义一套 GPU 程序：

```
输入数据
    ↓
GPU 并行计算
    ↓
输出到渲染目标
```

普通渲染 Shader 通常包含：

```
Vertex Shader
    ↓
Rasterization
    ↓
Fragment Shader
```

Shader 负责定义：

- 参数接口；
- 顶点如何变换；
- 片元颜色如何计算；
- 使用哪些纹理和 Buffer；
- 渲染 Pass；
- 混合、深度、剔除等渲染状态；
- Shader Variant。

Shader 本身通常不保存某个物体的具体颜色和纹理。它更接近一份程序模板。

例如：

```
Shader "Learning/FireVolume"
{
    Properties
    {
        _SmokeTex("Smoke", 2D) = "black" {}
        _FireColor("Fire Color", Color) = (1, 0.2, 0, 1)
        _Intensity("Intensity", Float) = 1
    }
}
```

这里定义了材质可以提供哪些参数。

------
