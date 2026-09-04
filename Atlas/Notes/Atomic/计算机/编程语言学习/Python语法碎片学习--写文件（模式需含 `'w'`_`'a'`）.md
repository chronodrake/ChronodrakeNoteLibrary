---
topic: "写文件（模式需含 `'w'`/`'a'`）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 写文件（模式需含 `'w'`/`'a'`）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `f.write(s)`：将字符串 `s` 写入文件（**不会自动加换行**，需手动加 `\n`）。
- `f.writelines(lines)`：将字符串列表 `lines` 写入文件（同样不会自动加换行）。

```python
with open('output.txt', 'w', encoding='utf-8') as f:
    f.write('第一行\n')
    f.write('第二行\n')
```
