---
topic: "3. `RenderTexture`"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 3. `RenderTexture`

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

`RenderTexture` 是 GPU 可写的动态纹理，适合保存计算结果和渲染中间结果。

常见用途：

- Compute Shader 输出；
- 流体速度场；
- 压力场；
- 温度、燃料、烟雾场；
- Camera 输出；
- 后处理结果；
- 二维和三维体积场。

创建可供 Compute Shader 写入的纹理：

```
RenderTexture texture =
    new RenderTexture(descriptor);

texture.enableRandomWrite = true;
texture.Create();
```

Compute Shader 中：

```
RWTexture2D<float2> _VelocityWrite;
```

绑定：

```
computeShader.SetTexture(
    kernel,
    "_VelocityWrite",
    velocityTexture
);
```

它代表的不是普通图片，而是一个离散数值场：

$ \mathbf u_{i,j} = \begin{bmatrix} u_{i,j}\\ v_{i,j} \end{bmatrix} $

例如：

```
RG 通道 → 二维速度
R 通道  → 压力
R 通道  → 温度
R 通道  → 烟雾密度
RGBA    → 调试颜色或多个联合标量
```

------
