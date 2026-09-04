---
topic: "Super关键字"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# Super关键字

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

Python需要手动调用父类的构造函数，具体实现使用`super`关键字

- super关键字本质是一个类，返回一个代理的`super`对象
- 这个对象的作用是「**在 MRO 序列中，找到当前类的下一个类，并代理调用其方法**」
