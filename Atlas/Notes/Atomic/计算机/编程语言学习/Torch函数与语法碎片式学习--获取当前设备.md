---
topic: "获取当前设备"
source: "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
source_path: "计算机/编程语言学习/Torch函数与语法碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]"
---
# 获取当前设备

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Torch函数与语法碎片式学习]]

if torch.cuda.is_available():
    print("当前设备:", torch.cuda.current_device())
    print("设备名称:", torch.cuda.get_device_name(0))
