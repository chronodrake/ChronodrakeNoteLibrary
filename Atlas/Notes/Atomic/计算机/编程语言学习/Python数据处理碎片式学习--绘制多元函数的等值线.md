---
topic: "绘制多元函数的等值线"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 绘制多元函数的等值线

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

1. 基础库

<table><thead><tr><th>库名</th><th>简称</th><th>核心作用</th></tr></thead><tbody><tr><td><code>numpy</code></td><td><code>np</code></td><td>Python 数值计算基础库，用于生成坐标网格、数值梯度计算、数组批量运算</td></tr><tr><td><code>matplotlib.pyplot</code></td><td><code>plt</code></td><td>主流可视化库，用于绘制等势线 / 等势面、梯度矢量场</td></tr><tr><td><code>sympy</code></td><td><code>sp</code></td><td>符号计算库，用于解析求导，得到精确的梯度表达式（无数值误差）</td></tr><tr><td><code>mpl_toolkits.mplot3d.Axes3D</code></td><td>-</td><td>matplotlib 的 3D 绘图扩展，用于创建 3D 坐标轴、绘制三维等势面和梯度场</td></tr></tbody></table>

2. 生成网格网络（求集合直积）

这里用了一个比较神笔的方式表达直积，我不知道是不是只有这一种方法，不过这种方法感觉确实可以实现直积的效果

`X, Y = np.meshgrid(x, y)`生成一个二维的坐标网格

每个X和Y的形式是一个二维的矩阵，X满足`X`的每一行都是`x`的复制，`Y`的每一列都是`y`的复制。

即生成的二维矩阵满足只有一个自由度，与另一个方向无关

```python
