---
topic: "普通 for 循环（按索引遍历）"
source: "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
source_path: "计算机/数据结构与算法学习/数据结构学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
---
# 普通 for 循环（按索引遍历）

> [!source] 原始来源：[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]

最基础的方式，通过索引访问字符，兼容所有浏览器，但需注意**Unicode 扩展字符**（如 emoji、部分生僻字）的问题。

```javascript
const str = 'JavaScript';
for (let i = 0; i < str.length; i++) {
  console.log(`索引${i}：${str[i]}`); // 输出：索引0：J，索引1：a...
}

// 注意：Unicode扩展字符（如😀）占2个索引位，普通for循环会遍历出乱码
const emojiStr = 'JS😀';
for (let i = 0; i < emojiStr.length; i++) {
  console.log(emojiStr[i]); // 输出：J、S、�、�（乱码）
}
```
