---
topic: "使用 torch.tensor() 创建（不共享内存）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 使用 torch.tensor() 创建（不共享内存）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

tensor2 = torch.tensor(np_array)
np_array[1] = 200
print(tensor2)  # 输出: tensor([100, 2, 3]) (不受影响)
```

- **如果我们使用torch.from_numpy去构造Tensor对象，将会是浅拷贝！Tensor与Numpy数组共享一片内存**
  - 这样构造的Tensor一定需要再CPU上面
- **如果我们使用构造函数，传入Numpy实参，将会是拷贝构造**
  - 同样只有CPU张量才可to_numpy转为Numpy数组
