---
topic: "调用"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 调用

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

delete_data(100)
```

- 使用三重嵌套，可以指定参数生成的函数的最大参数
- `@log_decorator(level="warning")` 等价于：
  1. 先执行 `log_decorator(level="warning")`，返回 `decorator` 函数；
  2. 再执行 `decorator(delete_data)`，返回 `wrapper` 函数；
  3. 最后 `delete_data = wrapper`。



装饰器与函数式编程的lambda演算和闭包息息相关，是程序语言不得不品的一环

- 装饰器依赖闭包实现
- 内层函数可以记录外部变量

~~至于内存管理？不是图灵机何来内存管理！~~
