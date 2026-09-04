---
topic: "使用列表索引"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 使用列表索引

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

print("\n使用列表索引:")
rows = [0, 2]
cols = [1, 2]
print(x[rows])       # 选择第 0 和第 2 行
print(x[rows, cols]) # 选择 (0,1) 和 (2,2) 位置的元素
