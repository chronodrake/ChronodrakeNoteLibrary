---
topic: "3. 纹理和 Buffer 的绑定关系"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 3. 纹理和 Buffer 的绑定关系

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

例如：

```
_SmokeTex       → smokeTexture
_TemperatureTex → temperatureTexture
_FireGradient   → gradientTexture
```

C#：

```
material.SetTexture(
    "_SmokeTex",
    smokeTexture
);
```

这里 Material 通常保存的是 GPU 资源绑定关系，不是整张纹理数据的副本。
