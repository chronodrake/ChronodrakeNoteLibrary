---
topic: "可迭代对象"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 可迭代对象

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- 可迭代对象（Iterable）：实现了迭代器 `__iter__()` 方法的对象（如列表、元组、字符串、`range` 等），可通过 `iter()` 函数获取其迭代器

- 迭代器（Iterator）：实现了 `__next__()` 方法的对象，通过 `next()` 函数逐个返回元素，直到抛出 `StopIteration` 异常表示遍历结束。

```python
lst = [1, 2, 3]
it = iter(lst)  # 获取迭代器
print(next(it))  # 输出 1
print(next(it))  # 输出 2
print(next(it))  # 输出 3
