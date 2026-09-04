---
topic: "4. `GraphicsBuffer` / `ComputeBuffer`"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 4. `GraphicsBuffer` / `ComputeBuffer`

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Buffer 用于保存线性或结构化数据。

适合：

- 粒子数组；
- 网格顶点；
- 间接绘制参数；
- 稀疏活动单元；
- 任意自定义结构；
- 统计和归约结果。

C# 结构：

```
struct Particle
{
    public Vector3 position;
    public Vector3 velocity;
}
```

HLSL 对应：

```
struct Particle
{
    float3 position;
    float3 velocity;
};

RWStructuredBuffer<Particle> _Particles;
```

规则二维流体优先使用纹理；粒子、稀疏数据和不规则结构优先使用 Buffer。

------
