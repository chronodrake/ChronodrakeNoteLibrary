---
topic: "基本数据类型"
source: "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
source_path: "课程笔记/高程/Taichi图形学仿真学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]"
---
# 基本数据类型

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/Taichi图形学仿真学习]]

- **整数类型**：`ti.i8`/`ti.i16`/`ti.i32`/`ti.i64`（有符号），`ti.u8`/`ti.u16`/`ti.u32`/`ti.u64`（无符号）
  - **浮点数类型**：`ti.f16`/`ti.f32`/`ti.f64`
  - 可通过 `ti.init(default_fp=ti.f32, default_ip=ti.i32)` 设置全局默认精度
