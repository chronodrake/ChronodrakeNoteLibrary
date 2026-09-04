---
topic: "创建序列张量"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 创建序列张量

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

arange = torch.arange(0, 10, 2)  # 从 0 到 10（不包含），步长 2
print(arange)  # 输出: tensor([0, 2, 4, 6, 8])
