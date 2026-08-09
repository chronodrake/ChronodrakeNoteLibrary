---
topic: "检查 CUDA 是否可用"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 检查 CUDA 是否可用

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

print("CUDA 可用:", torch.cuda.is_available())
print("GPU 数量:", torch.cuda.device_count())
