---
topic: "主动抛出异常：`raise`"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 主动抛出异常：`raise`

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

可以用 `raise` 语句**主动抛出异常**，用于在代码中显式标记错误情况：

```python
def divide(a, b):
    if b == 0:
        raise ValueError("除数不能为零")  # 主动抛出 ValueError
    return a / b

try:
    result = divide(10, 0)
except ValueError as e:
    print(f"错误：{e}")  # 输出：错误：除数不能为零
```
