---
topic: "方法 2: 使用 .cuda() 方法 (仅当 CUDA 可用时)"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 方法 2: 使用 .cuda() 方法 (仅当 CUDA 可用时)

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

if torch.cuda.is_available():
    gpu_tensor2 = cpu_tensor.cuda()
    print("GPU 张量设备 2:", gpu_tensor2.device)
    
    # 移回 CPU
    cpu_tensor2 = gpu_tensor2.cpu()
    print("移回 CPU:", cpu_tensor2.device)
