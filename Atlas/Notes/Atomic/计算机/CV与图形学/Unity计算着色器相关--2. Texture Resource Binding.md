---
topic: "2. Texture Resource Binding"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 2. Texture Resource Binding

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

用于纹理资源：

```
Texture2D
RenderTexture
Texture3D
```

数据流：

```
Material.SetTexture
       ↓
GPU 资源描述符/绑定槽
       ↓
Shader Texture 参数
```

传递的是资源关联，而不是把完整纹理复制到 Material。

------
