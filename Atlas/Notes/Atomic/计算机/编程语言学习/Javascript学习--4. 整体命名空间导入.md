---
topic: "4. 整体命名空间导入"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 4. 整体命名空间导入

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

将模块所有导出内容挂载到一个对象上，统一访问。
```javascript
import * as mathUtils from './math.js';
mathUtils.add(1, 2);
mathUtils.reduce(5, 3);
```
