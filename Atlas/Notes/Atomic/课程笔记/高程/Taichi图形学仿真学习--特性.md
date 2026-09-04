---
topic: "特性"
source: "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
source_path: "课程笔记/高程/Taichi图形学仿真学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
---
# 特性

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]

- **自动并行**：核函数内的 `for` 循环（如 `for i in x`）会被自动拆分为多线程/多线程块执行（CPU/GPU 透明切换）
- **类型严格**：参数需明确类型（标量/`ti.Vector`/`ti.Matrix`/场），返回值仅支持标量
- **Python 特性限制**：核内不可用任意 Python 语法（如 `print` 需用 `ti.print`，不支持列表推导式、类定义等）
