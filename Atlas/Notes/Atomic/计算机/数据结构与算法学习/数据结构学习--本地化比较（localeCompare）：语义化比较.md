---
topic: "本地化比较（localeCompare）：语义化比较"
source: "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
source_path: "计算机/数据结构与算法学习/数据结构学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
---
# 本地化比较（localeCompare）：语义化比较

> [!source] 原始来源：[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]

解决关系运算符的缺陷，支持按**语言规则**（如中文拼音、数字数值）比较，返回数值：

- 返回`0`：两字符串相等；
- 返回`负数`：当前字符串排在参数字符串前；
- 返回`正数`：当前字符串排在参数字符串后。

```javascript
// 1. 数字字符串按数值比较
console.log('100'.localeCompare('2', undefined, { numeric: true })); // 1（100>2）

// 2. 中文按拼音比较（需浏览器支持）
console.log('博'.localeCompare('李', 'zh-CN')); // -1（"博"拼音bo在"李"li前）

// 3. 忽略大小写比较
console.log('Abc'.localeCompare('abc', undefined, { sensitivity: 'base' })); // 0
```
