---
topic: "流体项目中的数据设计"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 流体项目中的数据设计

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

你的二维火焰流体可以采用：

| 状态     | 存储对象                       | 格式         |
| -------- | ------------------------------ | ------------ |
| 速度     | `RenderTexture`                | `RG32F`      |
| 压力     | 两张 `RenderTexture`           | `R32F`       |
| 散度     | `RenderTexture`                | `R32F`       |
| 温度     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 燃料     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 烟雾     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 障碍物   | `Texture2D` 或 `RenderTexture` | `R8`         |
| 火焰渐变 | `Texture2D`                    | RGBA         |
| 美术参数 | `Material`                     | float/color  |
| 龙嘴输入 | C# → Compute 常量              | vector/float |
