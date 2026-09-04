---
topic: "y：根据公式 y = 1*x_0 + 2*x_1 + 3 生成的真实值"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# y：根据公式 y = 1*x_0 + 2*x_1 + 3 生成的真实值

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

y = np.dot(X, np.array([1, 2])) + 3
```

- 这里我们定义样本和特征
- 注意样本一定要是二维的numpy数组

2. 创建线性拟合器对象

```python
from sklearn.linear_model import LinearRegression
