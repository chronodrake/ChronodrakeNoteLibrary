---
topic: "Material 和 Compute Shader 的关系"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Material 和 Compute Shader 的关系

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Compute Shader 不通过 Material 调度。

这是两个不同的参数绑定系统：

```
ComputeShader.SetFloat/SetTexture
    → 设置计算 kernel 的资源

Material.SetFloat/SetTexture
    → 设置渲染 Shader 的资源
```

例如同一个烟雾纹理：

```
computeShader.SetTexture(
    updateSmokeKernel,
    "_SmokeWrite",
    smokeTexture
);

material.SetTexture(
    "_SmokeTex",
    smokeTexture
);
```

Compute Shader：

```
RWTexture2D<float> _SmokeWrite;
```

渲染 Shader：

```
TEXTURE2D(_SmokeTex);
SAMPLER(sampler_SmokeTex);
```

两边的变量名可以不同，因为 C# 分别完成绑定。

真正建立联系的是同一个 `RenderTexture` 对象：

```
Compute Shader
    ↓ 写入 _SmokeWrite
RenderTexture smokeTexture
    ↓ 绑定到 _SmokeTex
Rendering Shader
```

------
