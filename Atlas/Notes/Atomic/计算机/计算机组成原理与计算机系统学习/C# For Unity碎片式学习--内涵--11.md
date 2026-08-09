---
topic: "内涵"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 内涵

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

`IComparer<T>` 是 .NET 基类库中定义排序规则的标准泛型接口，用于为指定类型自定义大小比较逻辑，可直接对接 `Array.Sort`、`List.Sort`、Unity `NativeArray.Sort` 等所有标准排序 API。在 Unity 高性能开发中，通常以 `struct` 值类型形式实现，零 GC 分配，广泛用于空间哈希排序、网格块排序等高频计算场景。
