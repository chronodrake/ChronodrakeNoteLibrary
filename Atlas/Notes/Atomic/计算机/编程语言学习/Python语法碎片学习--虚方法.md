---
topic: "虚方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 虚方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- 软约束虚方法：
  - Python没有虚方法，但是可以通过`Raise NotImplementedError`来约束子类必须重写父类的这个方法，否则就抛出异常，这样就约束了子类必须重写父类的方法
- ABC约束虚方法
  - Python 提供了 `abc` 模块（Abstract Base Class）来更严格地实现抽象方法，本质上也是基于 `raise` 的逻辑，但约束更强（**实例化子类时就报错**，而非调用方法时）

```python
from abc import ABC, abstractmethod
