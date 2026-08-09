---
topic: "用 `with` 语句简化锁操作"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 用 `with` 语句简化锁操作

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

`with` 会自动调用 `acquire()` 和 `release()`，更安全：
```python
def add():
    global count
    for _ in range(100000):
        with lock:  # 自动获取/释放锁
            count += 1
```
