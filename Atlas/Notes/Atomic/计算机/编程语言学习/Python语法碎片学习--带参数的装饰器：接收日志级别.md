---
topic: "带参数的装饰器：接收日志级别"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 带参数的装饰器：接收日志级别

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

def log_decorator(level="info"):
    # 第二层：接收被装饰函数
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            print(f"[{level.upper()}] 函数 {func.__name__} 执行，参数：{args}")
            result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator
