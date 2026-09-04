---
topic: "字典的迭代"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 字典的迭代

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```python
dir = {key1 : value}
for k in dir:#这样子默认迭代的是字典的键
for k in dir.values() #这样子可以在值里面迭代
for k in dir.items() #这样子得到的是键值对的元组
```

- 对于任何可迭代容器，可以使用`k in dir`判断某个元素是否**作为键**在这个容器里面
- 可以使用`k in dir.Value()`判断某个元素作为**值**是否在字典里面

```python
other_side = {"r": "l", "l": "r"}[side]
```

- 神秘小焚诀：利用这种奇奇怪怪的方式实现了类似于Switch Case的小方式
