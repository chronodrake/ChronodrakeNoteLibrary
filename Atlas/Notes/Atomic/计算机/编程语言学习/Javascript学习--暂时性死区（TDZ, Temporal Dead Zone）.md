---
topic: "暂时性死区（TDZ, Temporal Dead Zone）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 暂时性死区（TDZ, Temporal Dead Zone）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- **定义**：在块级作用域内，从作用域开始到变量声明语句之间的区域，就是该变量的暂时性死区。在死区内访问变量会直接抛出 `ReferenceError`。
- **设计目的**：从语法层面强制“先声明后使用”，避免变量提升带来的逻辑混乱，减少隐性 Bug。
- **本质**：`let`/`const` 并非完全没有提升，它们的「创建阶段」提升到了块顶部，但「初始化阶段」没有提升，因此声明前无法访问。
  ```javascript
  {
    // 暂时性死区开始
    console.log(num); // 报错：Cannot access 'num' before initialization
    let num = 10; // 死区结束，变量初始化完成
  }
  ```
