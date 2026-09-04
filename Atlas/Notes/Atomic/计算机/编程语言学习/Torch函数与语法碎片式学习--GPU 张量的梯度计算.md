---
topic: "GPU 张量的梯度计算"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# GPU 张量的梯度计算

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

```python
if torch.cuda.is_available():
    # 在 GPU 上创建需要梯度的张量
    x_gpu = torch.tensor([1.0, 2.0, 3.0], device='cuda', requires_grad=True)
    print("GPU 张量 x_gpu:", x_gpu)
    print("x_gpu.device:", x_gpu.device)
    
    # 执行计算
    y_gpu = x_gpu ** 2
    z_gpu = y_gpu.sum()
    
    # 反向传播
    z_gpu.backward()
    print("\nGPU 张量梯度 x_gpu.grad:", x_gpu.grad)
    print("梯度设备:", x_gpu.grad.device)  # 梯度也在 GPU 上
```

- 只有标量才可以用`backward`方法进行反向传播（不然会出现维度爆炸的情况）
- 在我们对Tensor进行复合运算的时候，Torch会将所有计算流程存在一个**有向无环图**里面，执行反向传播，这个图被称为计算图
- 而在反向传播的过程中，我们会发现我们还是要面临一个向量对一个向量求导的运算（结果是一个雅可比矩阵），这里还是会遇到**雅可比矩阵的元素数量特别之大**的问题，但是在反向传播的过程中，我们其实关照的是**向量与雅可比矩阵的乘积**（因为在上游部分我们其实是知道其上游部分的梯度向量的）

$$
\bold{\bar x = \bold{\bar y}\cdot \bold J}
$$

- 上游部分再点乘一个雅可比矩阵即是这一层的梯度

- Torch**不计算完整的雅可比矩阵，只计算「雅可比矩阵乘以一个向量」的结果**—— 这就是向量 - 雅可比乘积（VJP）

- Torch的函数都是可以解析的，所以其VJP可以直接程序上进行推导，将其从一个矩阵变成一个函数（输入为上游梯度，输出为当前矩阵的VJP，也就是梯度），存在Tensor的`.grad_fn`，被称为反向传播函数
- 对于具体的张量对象来说，我们都可以把它展开为向量进行求导
