---
topic: "目的性"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 目的性

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

如果多个对象共享一个 Material，但每个对象只有少量参数不同，不一定要创建多个材质实例。

可以使用 `MaterialPropertyBlock`：

```
MaterialPropertyBlock propertyBlock =
    new MaterialPropertyBlock();

renderer.GetPropertyBlock(propertyBlock);

propertyBlock.SetFloat(
    "_Intensity",
    intensity
);

propertyBlock.SetTexture(
    "_SmokeTex",
    smokeTexture
);

renderer.SetPropertyBlock(propertyBlock);
```

关系为：

```
共享 Material
    +
单个 Renderer 的 PropertyBlock 覆盖
    =
本次 Draw Call 使用的最终参数
```

例如：

```
Dragon A:
    _SmokeTex = SmokeA

Dragon B:
    _SmokeTex = SmokeB
```

------
