---
topic: "查找与替换"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 查找与替换

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `s.find(sub, [start, end])`：查找子串 `sub`，返回起始索引（未找到返回 `-1`）。
- `s.index(sub, [start, end])`：类似 `find`，但未找到时抛出 `ValueError`。
- `s.count(sub, [start, end])`：统计子串 `sub` 出现的次数。
- `s.replace(old, new, [count])`：将 `old` 替换为 `new`，`count` 限制替换次数（默认全部）。
