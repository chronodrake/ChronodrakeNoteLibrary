---
topic: "创建时直接指定设备"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 创建时直接指定设备

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

gpu_tensor3 = torch.tensor([1, 2, 3], device=device)
print("直接创建 GPU 张量:", gpu_tensor3.device)
```

- 可以使用这样的方式在CPU与GPU之间传递信息
