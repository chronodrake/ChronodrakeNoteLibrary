---
topic: "共享变量"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 共享变量

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

count = 0
lock = threading.Lock()  # 创建锁

def add():
    global count
    for _ in range(100000):
        lock.acquire()  # 获取锁（若锁被占用则阻塞）
        try:
            count += 1
        finally:
            lock.release()  # 释放锁（务必执行，避免死锁）

t1 = threading.Thread(target=add)
t2 = threading.Thread(target=add)
t1.start()
t2.start()
t1.join()
t2.join()
print(count)  # 加锁后结果稳定为 200000，不加锁可能小于 200000
```
