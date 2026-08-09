---
topic: "核心共性（let/const 共同规则）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 核心共性（let/const 共同规则）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

1. **块级作用域**
   仅在声明它的**代码块**（`{ }` 包裹的区域）内有效，比如 `if`、`for`、`while`、函数体、独立代码块。外部无法访问块内声明的变量，从根源避免了变量污染。
   ```javascript
   if (true) {
     let a = 10;
     const b = 20;
   }
   console.log(a); // 报错：a is not defined
   ```

2. **不存在变量提升（搭配暂时性死区）**
   不允许在声明语句之前访问变量，强制“先声明、后使用”的编码规范，避免隐性逻辑错误。

3. **不允许重复声明**
   同一个作用域内，不能用 `let`/`const` 重复声明同名变量，重复声明会直接报语法错误，避免命名冲突。
   ```javascript
   let num = 1;
   let num = 2; // 报错：Identifier 'num' has already been declared
   ```

4. **不挂载全局对象**
   在全局作用域声明时，不会像 `var` 一样挂载到 `window`（浏览器）/ `global`（Node）全局对象上，避免全局命名空间污染。
