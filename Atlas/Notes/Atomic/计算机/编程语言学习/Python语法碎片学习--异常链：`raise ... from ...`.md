---
topic: "异常链：`raise ... from ...`"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 异常链：`raise ... from ...`

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

当在处理一个异常时抛出另一个异常，可以用 `from` 关键字**保留原始异常的上下文**，方便调试：

```python
try:
    num = int(input("输入整数: "))
except ValueError as e:
    raise RuntimeError("输入处理失败") from e  # 新异常关联原始异常
```
