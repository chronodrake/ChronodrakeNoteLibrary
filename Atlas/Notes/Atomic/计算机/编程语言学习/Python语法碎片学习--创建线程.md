---
topic: "创建线程"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 创建线程

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

t1 = threading.Thread(target=task, args=("A", 1), name="Thread-A")
t2 = threading.Thread(target=task, args=("B", 0.5), name="Thread-B")
