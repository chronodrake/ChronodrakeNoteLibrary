---
topic: "复合数据类型"
source: "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
source_path: "课程笔记/高程/Taichi图形学仿真学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
---
# 复合数据类型

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]

- **向量 `ti.Vector`**：
  - 定义：`v = ti.Vector([x, y, z])`（Python 层面）或 `ti.Vector.field(n, dtype, shape)`（向量场）
  - 访问：`v[0]`/`v.x`（2D/3D 向量支持 `.x`/`.y`/`.z`/`.w` 语义）
- **矩阵 `ti.Matrix`**：
  - 定义：`m = ti.Matrix([[a, b], [c, d]])` 或 `ti.Matrix.field(n, m, dtype, shape)`（矩阵场）
  - 常用操作：`m.transpose()`（转置）、`m.determinant()`（行列式）、`m.inverse()`（逆矩阵）

同时我们做物理仿真自然离不开场

- **标量场**：`x = ti.field(dtype=ti.f32, shape=(width, height))`（2D 网格标量场）
- **向量场/矩阵场**：`v = ti.Vector.field(3, dtype=ti.f32, shape=(n,))`（n 个 3D 向量的场）
- **稀疏场**：通过 `ti.root.pointer()`/`ti.root.dense()` 等构建稀疏结构，节省内存（适用于大规模稀疏场景）
- 访问方式：通过索引 `x[i, j]`、`v[k].x` 直接读写场元素
