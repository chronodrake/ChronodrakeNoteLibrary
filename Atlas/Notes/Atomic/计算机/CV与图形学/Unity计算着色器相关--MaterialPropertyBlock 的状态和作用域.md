---
topic: "MaterialPropertyBlock 的状态和作用域"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# MaterialPropertyBlock 的状态和作用域

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

它的作用域通常是单个 Renderer，或者 Renderer 的某个材质槽。

它适合：

- 单个对象的颜色；
- 单个对象的强度；
- 每条龙各自的模拟纹理；
- 少量对象差异参数。

它不适合：

- 保存完整流体场；
- 代替 RenderTexture；
- 在大量对象中无条件保证最佳批处理性能。

------
