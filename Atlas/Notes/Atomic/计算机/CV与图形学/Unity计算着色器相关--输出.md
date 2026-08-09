---
topic: "输出"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 输出

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Material 本身不直接产生颜色。

它参与构造一次 Draw Call：

```
Mesh
+ Transform
+ Material
+ Camera
+ Lighting
+ Shader Pass
        ↓
Draw Call
        ↓
GPU 执行 Shader
        ↓
写入 Render Target
```

因此 Material 更接近“绘制配置实例”，而不是执行器。

------
