---
topic: "异常的层次"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 异常的层次

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

Python 的异常是**类继承结构**，顶层基类是 `BaseException`，常见内置异常的继承关系如下（简化版）：

```
BaseException
├── Exception          # 大多数内置异常的基类
│   ├── ValueError     # 值错误（如 int('abc')）
│   ├── TypeError      # 类型错误（如 1 + 'a'）
│   ├── IndexError     # 索引越界（如 list[5] 但列表只有3个元素）
│   ├── KeyError       # 字典键不存在（如 dict['不存在的键']）
│   ├── FileNotFoundError  # 文件未找到
│   └── ...
├── KeyboardInterrupt  # 用户按 Ctrl+C 中断
└── SystemExit         # 程序退出
```

- 不要用 `except:`（无类型）或 `except BaseException:`，因为这会捕获 `KeyboardInterrupt`（Ctrl+C 退出）等系统级异常，导致程序无法正常终止；

- 尽量捕获**具体的异常类型**（如 `ValueError`），或在必要时捕获 `Exception`（但仍需谨慎），避免隐藏真实错误。
