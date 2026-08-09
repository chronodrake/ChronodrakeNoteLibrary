---
topic: "方法 1: 使用 .to() 方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 方法 1: 使用 .to() 方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

gpu_tensor1 = cpu_tensor.to(device)
print("GPU 张量设备 1:", gpu_tensor1.device)
