---
topic: "3. Buffer Resource Binding"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 3. Buffer Resource Binding

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

用于结构化数据：

```
GraphicsBuffer
ComputeBuffer
Vertex Buffer
Index Buffer
```

数据流：

```
C# Buffer
   ↓ SetBuffer
GPU Buffer 绑定
   ↓
StructuredBuffer / RWStructuredBuffer
```

------
