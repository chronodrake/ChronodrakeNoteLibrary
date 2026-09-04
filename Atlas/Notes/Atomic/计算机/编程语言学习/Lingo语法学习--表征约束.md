---
topic: "表征约束"
source: "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
source_path: "计算机/编程语言学习/Lingo语法学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
---
# 表征约束

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]

使用**表达式**表征约束，建议对齐方便阅读

``` Lingo
2*x1 + x2 <= 10;
       x2 >= 3 ;
@gin(x1) ## @gin(x1)方法约束变量x1为整数
```

约束方法：

```Lingo
@gin(x)     !约束x为整数
@bin(x)     !约束x为0或1（布尔型）
@free(x)    !约束变量x为实数（浮点型）
@bnd(s,x,e) !约束变量x在区间(s,e)
```

**这些方法可以混用**

<img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008175758784.png" alt="示例" style="zoom:25%;" /> [^展示]

[^展示]:求解一个简单的整型线性规划

注意：<mark>不声明Lingo默认所有数据都是正数</mark>
