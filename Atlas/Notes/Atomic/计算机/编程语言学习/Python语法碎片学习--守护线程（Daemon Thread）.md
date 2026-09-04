---
topic: "守护线程（Daemon Thread）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 守护线程（Daemon Thread）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

守护线程是“后台线程”，**主线程结束时，守护线程会被强制终止**（无论是否执行完毕）。通过 `daemon=True` 或 `setDaemon(True)` 设置。

```python
import threading
import time

def daemon_task():
    while True:
        print("守护线程运行中...")
        time.sleep(1)

t = threading.Thread(target=daemon_task, daemon=True)
t.start()
time.sleep(2)
print("主线程结束，守护线程将被终止")
```
注：守护线程中避免执行需要安全关闭的操作（如文件写入）。
