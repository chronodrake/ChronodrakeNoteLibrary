---
topic: "典型用法2：多结果返回（高性能数学场景）"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 典型用法2：多结果返回（高性能数学场景）

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

当方法需要返回多个大体积值类型（矩阵、向量）时，用 `out` 可避免值拷贝，适配 Burst 编译优化，也就是你遇到的场景：
```csharp
// 对应 3x3 对称矩阵特征分解
public static void EigenSymmetric3X3(float3x3 symCov, out float3 lambda, out float3x3 V)
{
    // 内部计算特征值与特征向量
    lambda = ...;
    V = ...;
}

// 调用
float3x3 covariance = ...;
EigenSymmetric3X3(covariance, out float3 eigenValues, out float3x3 eigenVectors);
```
