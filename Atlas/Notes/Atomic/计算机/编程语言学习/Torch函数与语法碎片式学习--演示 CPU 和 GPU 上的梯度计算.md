---
topic: "演示 CPU 和 GPU 上的梯度计算"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 演示 CPU 和 GPU 上的梯度计算

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

def demonstrate_gradients(device):
    print(f"\n在 {device} 上演示:")
    
    # 创建张量
    x = torch.tensor([1.0, 2.0, 3.0], device=device, requires_grad=True)
    print(f"x 设备: {x.device}")
    
    # 前向传播
    y = x ** 2 + 2 * x + 1
    z = y.mean()
    print(f"y 设备: {y.device}")
    print(f"z 设备: {z.device}")
    
    # 反向传播
    z.backward()
    print(f"梯度: {x.grad}")
    print(f"梯度设备: {x.grad.device}")
