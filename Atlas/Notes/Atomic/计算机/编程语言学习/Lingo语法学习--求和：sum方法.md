---
topic: "求和：sum方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
source_path: "计算机/编程语言学习/Lingo语法学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
---
# 求和：sum方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]

定义i在一个集合内部

```
@sum(S(i):a(i)*x(i))
```

等价于
$$
\sum_{i=1}^{6} a_{i} x_{i}
$$
以及求和嵌套来求二元数组

```
@sum(S(i):@sum:T(j)c(i,j)*x(i))
```

等价于
$$
\sum_{i=1}^{6} \sum_{i=1}^{2} c_{i j} x_{i}
$$
