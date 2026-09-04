---
topic: "2. 重命名导入"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 2. 重命名导入

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

用 `as` 关键字修改导入后的名称，解决命名冲突问题。
```javascript
import { add as addNumber } from './math.js';
```
