---
topic: "线程常用方法与属性"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 线程常用方法与属性

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

| 方法/属性                    | 功能说明                                                   |
| ---------------------------- | ---------------------------------------------------------- |
| `t.start()`                  | 启动线程（调用 `run()` 方法），**每个线程只能调用一次**    |
| `t.run()`                    | 线程执行的逻辑（直接调用不会启动新线程，仅在当前线程执行） |
| `t.join([timeout])`          | 等待线程 `t` 执行完毕（`timeout` 为最大等待秒数）          |
| `t.is_alive()`               | 判断线程是否存活（返回 `True`/`False`）                    |
| `t.name`                     | 线程名称                                                   |
| `t.ident`                    | 线程 ID（操作系统分配的唯一标识符）                        |
| `threading.current_thread()` | 获取当前执行的线程对象                                     |

示例：`join()` 等待线程结束
```python
import threading
import time

def task():
    time.sleep(1)
    print("子线程执行完毕")

t = threading.Thread(target=task)
t.start()
t.join()  # 主线程等待 t 执行完毕
print("主线程执行完毕")  # 等子线程结束后才会打印
```
