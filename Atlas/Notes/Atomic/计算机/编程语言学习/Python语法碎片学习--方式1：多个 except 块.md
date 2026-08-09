---
topic: "方式1：多个 except 块"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 方式1：多个 except 块

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

try:
    a = int(input("输入被除数: "))
    b = int(input("输入除数: "))
    result = a / b
    print("结果:", result)
except ValueError:
    print("错误：请输入整数！")
except ZeroDivisionError:
    print("错误：除数不能为零！")
