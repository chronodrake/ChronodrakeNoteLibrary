---
topic: "读文件（模式需含 `'r'`）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 读文件（模式需含 `'r'`）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `f.read()`：一次性读取**全部内容**，返回字符串。
- `f.readline()`：读取**一行**内容（包括换行符 `\n`）。
- `f.readlines()`：读取所有行，返回**列表**（每行是一个元素，含 `\n`）。

```python
with open('data.txt', 'r', encoding='utf-8') as f:
    content = f.read()  # 读取全部内容
    print(content)
```
