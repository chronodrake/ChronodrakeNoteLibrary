---
topic: "格式化与对齐"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 格式化与对齐

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `s.format(*args, **kwargs)`：通过 `{}` 占位符格式化字符串。
- `s.center(width, [fillchar])`：居中对齐，`fillchar` 为填充字符（默认空格）。
- `s.ljust(width, [fillchar])`：左对齐。
- `s.rjust(width, [fillchar])`：右对齐。
- `s.zfill(width)`：左侧补 `0` 至指定宽度。
