---
topic: "Dataset抽象类"
source: "[[迁移/原始笔记/计算机/机器学习与深度学习/Pytorch学习]]"
source_path: "计算机/机器学习与深度学习/Pytorch学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/机器学习与深度学习/Pytorch学习]]"
---
# Dataset抽象类

> [!source] 原始来源：[[迁移/原始笔记/计算机/机器学习与深度学习/Pytorch学习]]

Dataset是每一个Pytorch神经网络每一个数据集对象都应该继承的类

 ### 虚方法：`__getitem__`

Dataset父类重载了[]运算符

要求：投入实参idx
