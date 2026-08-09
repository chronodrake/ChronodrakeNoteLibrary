---
topic: "装饰带参数的函数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 装饰带参数的函数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```PYTHON 
import functools

def log_decorator(func):
    # 使用 functools.wraps 保留原函数的元信息（如 __name__），否则 func.__name__ 会变成 wrapper
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"[日志] 函数 {func.__name__} 开始执行，参数：{args}, {kwargs}")
        result = func(*args, **kwargs)  # 传递参数给原函数
        print(f"[日志] 函数 {func.__name__} 执行结束，结果：{result}")
        return result
    return wrapper
