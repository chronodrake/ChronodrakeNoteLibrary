---
topic: "捕获单个异常"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 捕获单个异常

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```python
try:
    num = int(input("请输入一个整数: "))
    print("输入的整数是:", num)
except ValueError:
    print("错误：输入不是有效的整数！")
```

- 若用户输入 `abc`，`int()` 会抛出 `ValueError`，被 `except ValueError` 捕获，执行错误提示；

- 若输入正常，`except` 块跳过。
