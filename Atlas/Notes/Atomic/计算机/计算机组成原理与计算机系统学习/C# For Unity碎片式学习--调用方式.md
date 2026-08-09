---
topic: "调用方式"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 调用方式

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

将比较器实例作为参数传入排序方法即可生效：
```csharp
// 原生数组排序：按 x 分量升序排列空间哈希键
int2[] hashKeys = ...;
Array.Sort(hashKeys, new Int2Comparer());

// Unity NativeArray 排序：按 w 分量升序排列网格块
NativeArray<int4> blocks = ...;
blocks.Sort(new BlockComparer());
```
