---
topic: "输出方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
source_path: "计算机/编程语言学习/Lingo语法学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
---
# 输出方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]

`@write(内容1, 内容2, ...)`：**输出内容**到结果窗口
`@writefor(集合名: 表达式)`：**遍历集合**并**输出表达式结果**
`@newline(n)`：插入 n 个**换行符**
示例：

```lingo
calc:
 @write("产量：");
 @writefor(products(i): x(i), " ");
 @newline(1);
endcalc
```
