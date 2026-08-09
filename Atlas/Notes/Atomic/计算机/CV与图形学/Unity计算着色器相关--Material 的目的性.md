---
topic: "Material 的目的性"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Material 的目的性

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Material 解决的问题是：

> 同一个 Shader 程序怎样在不同物体、不同资源和不同视觉参数下复用。

如果没有 Material，就需要为每个颜色和纹理组合编写不同 Shader。Material 将“程序”和“参数”分离：

$ \text{最终渲染行为} = \text{Shader 程序} + \text{Material 参数} $

------
