---
topic: "创建线性回归模型（默认配置即可）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 创建线性回归模型（默认配置即可）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

reg = LinearRegression()
```

- 这里线性拟合器是用了OOP + 状态机的建模方式

3. 训练模型：用 `fit()` 学习数据规律

```python
reg = reg.fit(X, y)
```

4. 调用 `reg.score(X, y)`，返回的是 **R2 分数**（决定系数）：

```python
r2_score = reg.score(X, y)
print(r2_score)  # 你的代码中会输出 1.0（完美拟合）
```

5. 查看拟合参数

```python
