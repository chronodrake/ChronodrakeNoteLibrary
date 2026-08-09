---
topic: "配套的 Unity.Mathematics 类型"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 配套的 Unity.Mathematics 类型

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

示例中的 `int2`、`int4` 均来自 Unity.Mathematics 数学库，为内存对齐的值类型整型向量：
- `int2`：包含 x、y 两个整型分量，常用于二维网格坐标、纹理像素坐标、空间哈希键；
- `int4`：包含 x、y、z、w 四个整型分量，常用于三维网格索引+属性打包、颜色索引、区块分组标记。

这类类型内存布局紧凑，支持 SIMD 向量化，是空间哈希、体素、程序化网格系统的常用数据结构。
