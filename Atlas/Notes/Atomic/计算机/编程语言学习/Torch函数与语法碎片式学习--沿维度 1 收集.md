---
topic: "沿维度 1 收集"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 沿维度 1 收集

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

index1 = torch.tensor([[0, 1], [1, 2], [2, 0]])
gathered1 = x.gather(1, index1)
print("\n沿维度 1 收集:")
print(gathered1)
```
