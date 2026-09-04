---
topic: "从 NumPy 数组创建（共享内存）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 从 NumPy 数组创建（共享内存）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

tensor1 = torch.from_numpy(np_array)
print(tensor1)  # 输出: tensor([1, 2, 3])
