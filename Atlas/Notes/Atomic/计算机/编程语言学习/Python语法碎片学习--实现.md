---
topic: "实现"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

Python 用 `try`、`except`、`else`、`finally` 四个关键字组合实现异常处理，语法如下

```python
try:
    # 可能抛出异常的代码
except 异常类型1:
    # 处理异常类型1的代码
except 异常类型2:
    # 处理异常类型2的代码
else:
    # try 块无异常时执行的代码
finally:
    # 无论是否异常，都会执行的代码（通常用于资源清理）
```
