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

print(add(2, 3))
print(add(a=5, b=7))  # 关键字参数也支持
```

- 如果被装饰的函数有参数，需要让装饰器的内层函数支持 `*args`（位置参数）和 `**kwargs`（关键字参数），保证通用性。
- 使用`@functools.wraps(func)`保留函数元信息
