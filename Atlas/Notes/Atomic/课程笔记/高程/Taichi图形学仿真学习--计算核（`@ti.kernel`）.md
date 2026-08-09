---
topic: "计算核（`@ti.kernel`）"
source: "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
source_path: "课程笔记/高程/Taichi图形学仿真学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
---
# 计算核（`@ti.kernel`）

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]

Taichi 的性能核心，通过装饰器将 Python 函数编译为高效并行代码：

可以省去并行计算复杂的底层逻辑，只关注上层的东西

计算核是并行的强类型的语言
