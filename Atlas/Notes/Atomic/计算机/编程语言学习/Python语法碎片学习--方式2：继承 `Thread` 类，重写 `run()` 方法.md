---
topic: "方式2：继承 `Thread` 类，重写 `run()` 方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 方式2：继承 `Thread` 类，重写 `run()` 方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```python
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        super().__init__(name=name)
        self.delay = delay

    def run(self):
        # 线程执行的逻辑写在 run() 中
        for i in range(3):
            print(f"线程 {self.name} 执行，第 {i+1} 次")
            time.sleep(self.delay)

t1 = MyThread("A", 1)
t2 = MyThread("B", 0.5)
t1.start()
t2.start()
```
