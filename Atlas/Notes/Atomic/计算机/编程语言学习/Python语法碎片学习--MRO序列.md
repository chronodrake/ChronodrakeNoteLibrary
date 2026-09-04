---
topic: "MRO序列"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# MRO序列

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- `super` 能工作的底层基石是 Python 的 **MRO（Method Resolution Order，方法解析顺序）**。MRO 是一个类的「继承顺序链表」，Python 使用 **C3 线性化算法** 生成这个链表，确保在多重继承中，每个类只会被调用一次

即super提供了一个父类的代理
