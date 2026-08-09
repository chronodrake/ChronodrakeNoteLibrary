---
topic: "典型用法1：Try 模式（.NET 经典范式）"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 典型用法1：Try 模式（.NET 经典范式）

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

方法返回 `bool` 表示操作是否成功，用 `out` 返回实际结果，是 .NET 基类库和 Unity API 最广泛的用法。
```csharp
// 系统原生示例：字符串转整数
if (int.TryParse("123", out int result))
{
    Debug.Log($"转换成功：{result}");
}

// Unity 原生示例：射线检测
if (Physics.Raycast(ray, out RaycastHit hitInfo))
{
    Debug.Log($"击中物体：{hitInfo.collider.gameObject.name}");
}
```
