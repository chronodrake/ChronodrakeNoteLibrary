---
topic: "2. 默认导出"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 2. 默认导出

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

一个模块**只能有一个**默认导出，代表模块的主要输出，导入时可以自定义名称，不需要加花括号。
```javascript
// 导出函数、对象、类都可以
export default function request(url, options) {
  return fetch(url, options);
}

// 也可以导出对象
export default {
  name: 'utils',
  version: '1.0.0'
};
```

> 命名导出和默认导出可以在同一个模块中共存。
