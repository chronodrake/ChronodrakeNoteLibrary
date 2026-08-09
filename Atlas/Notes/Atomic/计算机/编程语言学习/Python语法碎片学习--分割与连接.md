---
topic: "分割与连接"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 分割与连接

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `s.split([sep], [maxsplit])`：按 `sep` 分割字符串（默认按空白字符），`maxsplit` 限制分割次数。
- `s.rsplit([sep], [maxsplit])`：从右侧开始分割。
- `s.splitlines([keepends])`：按行分割，`keepends=True` 保留换行符。
- `sep.join(iterable)`：用 `sep` 连接可迭代对象（如列表）中的字符串元素。
