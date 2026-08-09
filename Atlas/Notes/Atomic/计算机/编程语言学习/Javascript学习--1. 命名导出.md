---
topic: "1. 命名导出"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 1. 命名导出

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

一个模块可以有多个命名导出，导入时名称必须和导出名称严格对应。
```javascript
// 方式1：声明时直接导出
export const BASE_URL = 'https://api.example.com';
export function getUser(id) {
  return fetch(`${BASE_URL}/users/${id}`);
}

// 方式2：统一批量导出
const add = (a, b) => a + b;
const reduce = (a, b) => a - b;
export { add, reduce };
```
