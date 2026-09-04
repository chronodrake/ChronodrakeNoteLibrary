---
topic: "使用自定义异常"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 使用自定义异常

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

def check_age(age):
    if not 0 <= age <= 120:
        raise AgeError(age)  # 抛出自定义异常
    print("年龄有效")

try:
    check_age(150)
except AgeError as e:
    print(f"年龄错误：{e.age} 不在有效范围内，{e.message}")
```
