---
topic: "5. Render Target"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 5. Render Target

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Render Target 是渲染管线当前要写入的目标。

常见目标包括：

```
Camera Color
Camera Depth
Shadow Map
中间 RenderTexture
```

片元 Shader 的输出：

```
float4 Frag(...) : SV_Target
{
    return color;
}
```

并不必然直接写入显示器，而是写入当前绑定的 Color Render Target。

因此更准确的说法是：

```
Vertex Shader：
    输出裁剪空间顶点和供光栅化插值的数据

Fragment Shader：
    输出当前片元对 Color/Depth Render Target 的贡献

最终 Render Target：
    经过 URP 后续 Pass 和显示系统，呈现在屏幕上
```

------
