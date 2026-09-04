---
topic: "自定义异常类"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 自定义异常类

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

class AgeError(Exception):
    def __init__(self, age, message="年龄必须在 0-120 之间"):
        self.age = age
        self.message = message
        super().__init__(self.message)
