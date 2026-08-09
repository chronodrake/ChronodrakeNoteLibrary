---
topic: "创建一个示例张量"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 创建一个示例张量

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

x = torch.tensor([[1, 2, 3], [4, 5, 6]], dtype=torch.float32)

print("形状:", x.shape)        # 输出: torch.Size([2, 3])
print("数据类型:", x.dtype)    # 输出: torch.float32
print("设备:", x.device)        # 输出: cpu
print("维度:", x.ndim)          # 输出: 2
print("元素个数:", x.numel())   # 输出: 6
```
