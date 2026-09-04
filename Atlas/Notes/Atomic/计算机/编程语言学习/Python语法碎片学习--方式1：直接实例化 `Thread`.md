---
topic: "方式1：直接实例化 `Thread`"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 方式1：直接实例化 `Thread`

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```python
import threading
import time

def task(name, delay):
    for i in range(3):
        print(f"线程 {name} 执行，第 {i+1} 次")
        time.sleep(delay)
