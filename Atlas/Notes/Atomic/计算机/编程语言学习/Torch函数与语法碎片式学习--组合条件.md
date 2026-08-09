---
topic: "组合条件"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 组合条件

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

print("\n组合条件索引:")
print(x[(x > 3) & (x < 8)])  # 输出: tensor([4, 5, 6, 7])
print(x[(x <= 2) | (x >= 8)]) # 输出: tensor([1, 2, 8, 9])
```

- 如同Numpy一样支持用一些filter生成mask对象
- 可以用mask进行索引
