---
topic: "Material 是什么"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Material 是什么

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

`Material` 是渲染 Shader 的参数和状态实例。

可以近似理解为：

```
Shader：
    定义“怎样渲染”

Material：
    定义“使用哪些具体参数渲染”
```

例如同一个火焰 Shader 可以对应多个 Material：

```
FireVolume.shader
 ├─ OrangeFire.mat
 │   ├─ _FireColor = 橙色
 │   └─ _Intensity = 5
 │
 └─ BlueFire.mat
     ├─ _FireColor = 蓝色
     └─ _Intensity = 8
```

两份 Material 使用同一个 Shader 程序，但参数不同。

------
