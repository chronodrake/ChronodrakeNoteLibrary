---
topic: "创建与 x 形状相同的随机张量"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 创建与 x 形状相同的随机张量

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

rand_like = torch.rand_like(x, dtype=torch.float32)  # 可以改变数据类型
print(rand_like)
```

---
