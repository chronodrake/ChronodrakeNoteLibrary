---
topic: "指定设备"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 指定设备

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

d = torch.tensor([1, 2, 3], device='cuda' if torch.cuda.is_available() else 'cpu')
print(d.device)  # 输出: cuda:0 (如果有GPU)
```
