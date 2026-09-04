---
topic: "创建需要计算梯度的张量"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 创建需要计算梯度的张量

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
print("张量 x:", x)
print("x.requires_grad:", x.requires_grad)
print("x.grad (初始):", x.grad)  # 初始为 None
