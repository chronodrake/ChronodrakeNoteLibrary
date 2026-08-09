---
topic: "表达式体简写（C# 6.0+）"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 表达式体简写（C# 6.0+）

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

对于仅含单行返回语句的方法，可使用 `=>` 表达式体成员语法，省略大括号与 `return` 关键字，编译效果完全等价，也就是示例中的精简写法：
```csharp
/// <summary>
/// 用于空间哈希排序的比较器，按哈希值升序排序
/// </summary>
public struct Int2Comparer : IComparer<int2>
{
    public int Compare(int2 lhs, int2 rhs) => lhs.x - rhs.x;
}

/// <summary>
/// 用于网格块排序的比较器，按颜色索引排序
/// </summary>
public struct BlockComparer : IComparer<int4>
{
    public int Compare(int4 lhs, int4 rhs) => lhs.w - rhs.w;
}
```
