---
topic: "线程通信：队列（Queue）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 线程通信：队列（Queue）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

线程间传递数据推荐使用 `queue.Queue`（线程安全的队列），无需手动加锁。

示例：生产者-消费者模型
```python
import threading
import queue
import time

q = queue.Queue(maxsize=5)  # 最大容量为5的队列

def producer():
    for i in range(5):
        q.put(i)
        print(f"生产者放入数据：{i}")
        time.sleep(0.5)

def consumer():
    while True:
        data = q.get()
        print(f"消费者取出数据：{data}")
        q.task_done()  # 标记任务完成
