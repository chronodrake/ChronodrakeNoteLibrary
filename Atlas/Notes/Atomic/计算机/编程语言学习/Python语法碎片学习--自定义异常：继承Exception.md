---
topic: "自定义异常：继承Exception"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 自定义异常：继承Exception

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

可以通过**继承 `Exception` 类**定义自己的异常类型，用于表示业务逻辑中的特定错误：

```python
