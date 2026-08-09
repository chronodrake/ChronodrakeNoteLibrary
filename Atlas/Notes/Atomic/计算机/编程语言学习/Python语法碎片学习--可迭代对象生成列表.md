---
topic: "可迭代对象生成列表"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 可迭代对象生成列表

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

Python提供的小小语法糖，可以实现类似`map`的效果

```python
my_list = [a * 2 for a in range(0,5)]
```

等价于这样子的写法：

```python
my_list = []
for a in range(0,5):  # 这里的 for 循环内部就是在使用迭代器
    my_list.append(a * 2)
```

- 可以使用`enumerate()`投入迭代器对象返回一个可以得到（下标索引,迭代器返回值）的二元组
- 可以比较方便的记录下标
