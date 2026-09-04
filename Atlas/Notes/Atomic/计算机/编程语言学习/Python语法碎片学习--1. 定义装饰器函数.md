---
topic: "1. 定义装饰器函数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 1. 定义装饰器函数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

def log_decorator(func):
    # 内层函数：实现额外功能 + 调用原函数
    def wrapper():
        print(f"[日志] 函数 {func.__name__} 开始执行")  # 额外功能：打印日志
        result = func()  # 调用原函数
        print(f"[日志] 函数 {func.__name__} 执行结束")
        return result  # 返回原函数的执行结果
    return wrapper  # 返回内层函数
