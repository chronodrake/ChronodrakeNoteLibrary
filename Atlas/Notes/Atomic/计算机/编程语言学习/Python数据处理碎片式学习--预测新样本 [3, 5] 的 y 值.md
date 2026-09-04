---
topic: "预测新样本 [3, 5] 的 y 值"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 预测新样本 [3, 5] 的 y 值

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

X_new = np.array([[3, 5]])
y_pred = reg.predict(X_new)
print("预测值:", y_pred)  # 输出: [16.]（计算：1*3 + 2*5 + 3 = 16）
```
