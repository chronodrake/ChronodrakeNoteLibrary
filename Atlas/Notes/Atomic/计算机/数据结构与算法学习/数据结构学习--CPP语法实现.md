---
topic: "CPP语法实现"
source: "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
source_path: "计算机/数据结构与算法学习/数据结构学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
---
# CPP语法实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]

```cpp
priority_queue<pair<int, int>, vector<pair<int, int>>, decltype(cmp)> pq(cmp);
```
cpp的标准库内置了模板类优先队列，可以实现对于元素的比较
