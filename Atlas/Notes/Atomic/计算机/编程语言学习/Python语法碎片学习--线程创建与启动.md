---
topic: "线程创建与启动"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 线程创建与启动

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

通过 `threading.Thread` 类创建线程，核心参数：
- `target`：线程执行的目标函数；
- `args`/`kwargs`：传递给目标函数的参数（元组/字典）；
- `name`：线程名称（可选）。
