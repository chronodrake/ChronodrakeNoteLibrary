---
topic: "1. 普通 C# 数据"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 1. 普通 C# 数据

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

例如：

```
float deltaTime;
Vector3 mouthPosition;
Vector3 mouthDirection;
bool isBreathingFire;
```

它们存在于 CPU 内存中，适合保存少量控制信息。

C# 可以把它们传给 Shader：

```
computeShader.SetFloat("_DeltaTime", deltaTime);
computeShader.SetVector("_MouthPosition", mouthPosition);
computeShader.SetVector("_MouthDirection", mouthDirection);
```

GPU 侧声明：

```
float _DeltaTime;
float3 _MouthPosition;
float3 _MouthDirection;
```

这类数据通常通过常量缓冲区传入 GPU。

------
