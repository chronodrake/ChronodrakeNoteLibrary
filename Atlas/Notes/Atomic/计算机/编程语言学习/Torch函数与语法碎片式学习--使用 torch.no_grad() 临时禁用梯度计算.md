---
topic: "使用 torch.no_grad() 临时禁用梯度计算"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 使用 torch.no_grad() 临时禁用梯度计算

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

with torch.no_grad():
    y = x * 2
    print("y.requires_grad (在 no_grad 中):", y.requires_grad)
