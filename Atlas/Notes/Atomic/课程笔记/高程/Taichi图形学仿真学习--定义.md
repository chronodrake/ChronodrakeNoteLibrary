---
topic: "定义"
source: "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
source_path: "课程笔记/高程/Taichi图形学仿真学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
---
# 定义

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]

- 定义：用 `@ti.kernel` 装饰函数，内部逻辑会被 JIT 编译为并行执行的机器码

  ```python
  @ti.kernel
  def add(x: ti.field(ti.f32), y: ti.field(ti.f32), z: ti.field(ti.f32)):
      for i in x:  # 自动并行化循环
          z[i] = x[i] + y[i]
  ```
