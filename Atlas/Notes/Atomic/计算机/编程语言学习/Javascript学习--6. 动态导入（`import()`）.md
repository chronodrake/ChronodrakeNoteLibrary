---
topic: "6. 动态导入（`import()`）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 6. 动态导入（`import()`）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

函数形式的动态导入，返回一个 Promise，可以在运行时按需加载模块，常用于路由懒加载、按需加载重型模块。
```javascript
// 点击按钮时才加载模块
button.addEventListener('click', async () => {
  const heavyModule = await import('./heavy-module.js');
  heavyModule.run();
});
```
