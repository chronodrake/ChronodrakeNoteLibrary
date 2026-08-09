---
topic: "标准完整写法"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 标准完整写法

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

```csharp
/// <summary>
/// 用于空间哈希排序的比较器，按哈希值升序排序
/// </summary>
public struct Int2Comparer : IComparer<int2>
{
    public int Compare(int2 lhs, int2 rhs)
    {
        return lhs.x - rhs.x;
    }
}
```
- `lhs` = left hand side（左操作数），`rhs` = right hand side（右操作数），是算法领域通用命名。
