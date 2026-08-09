---
topic: "加载深度学习网络流程"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 加载深度学习网络流程

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

- 在训练器主类中初始化一个模型字典
  - 实例化这个模型类
  - 决定使用几层，等相关的参数
  - 转换设备
  - 将模型的参数加入待训练参数列表

- 初始化优化器：随机梯度下降

```python
self.model_optimizer = optim.Adam(self.parameters_to_train, self.learning_rate)
```
