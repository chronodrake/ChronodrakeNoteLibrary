---
topic: "使用张量索引"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 使用张量索引

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

print("\n使用张量索引:")
row_indices = torch.tensor([0, 1, 3])
col_indices = torch.tensor([2, 1, 0])
print(x[row_indices, col_indices])  # 输出: tensor([ 3,  5, 10])
```

- 在每个维度上进行列表索引，选中对应的行
- 我们应该注意，**无论是多么高维的张量**
  - 其外层索引一定是一个元组（与其形状相同）
  - 内层索引一定是一个向量or列表，可以使用现成的或者Numpy的切片
- 可以使用省略号对象，代表元组中任意数量的`:`
