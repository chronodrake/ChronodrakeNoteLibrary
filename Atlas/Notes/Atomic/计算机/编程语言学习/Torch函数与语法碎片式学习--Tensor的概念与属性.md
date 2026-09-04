---
topic: "Tensor的概念与属性"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# Tensor的概念与属性

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

- 张量分为CPU张量和GPU张量，可以由device属性指定设备
  - GPU张量存在显存上，CPU张量存在内存上
  - GPU张量没有办法转为Numpy数组，需要转到CPU张量才能转到内存上
- 可以用Python原生列表构建张量，也可以用Numpy数组构建张量

- **GPU 加速**：Tensor 可以轻松地在 CPU 和 GPU 之间移动
- **自动微分**：内置自动求导机制，非常适合深度学习
