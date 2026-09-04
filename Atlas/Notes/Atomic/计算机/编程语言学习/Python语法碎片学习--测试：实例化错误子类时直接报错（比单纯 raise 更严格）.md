---
topic: "测试：实例化错误子类时直接报错（比单纯 raise 更严格）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 测试：实例化错误子类时直接报错（比单纯 raise 更严格）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

cat = Cat()  # 报错：TypeError: Can't instantiate abstract class Cat with abstract method make_sound
dog = Dog()
print(dog.make_sound())  # 正常输出：汪汪汪
```
