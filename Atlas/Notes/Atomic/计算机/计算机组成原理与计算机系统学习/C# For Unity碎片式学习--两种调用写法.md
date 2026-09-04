---
topic: "两种调用写法"
source: "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
source_path: "计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]"
---
# 两种调用写法

> [!source] 原始来源：[[迁移/原始笔记/计算机/计算机组成原理与计算机系统学习/C# For Unity碎片式学习]]

1. **C# 7.0+ 内联声明（推荐，Unity 2018+ 支持）**
调用时直接在参数位置声明变量，代码紧凑，是当前主流写法：
```csharp
GetResult(out int num);
Debug.Log(num); // 输出 100
```

2. **传统写法：先声明，再传入**
C# 7.0 之前的标准写法，兼容所有 Unity 版本：
```csharp
int num;
GetResult(out num);
Debug.Log(num); // 输出 100
```
