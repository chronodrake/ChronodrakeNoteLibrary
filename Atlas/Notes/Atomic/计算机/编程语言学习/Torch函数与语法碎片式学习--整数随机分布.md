---
topic: "整数随机分布"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 整数随机分布

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

randint = torch.randint(0, 10, (2, 3))  # 从 0 到 10（不包含）的整数
print(randint)
