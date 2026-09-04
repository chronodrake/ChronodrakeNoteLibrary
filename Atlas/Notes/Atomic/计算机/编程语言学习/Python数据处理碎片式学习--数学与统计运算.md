---
topic: "数学与统计运算"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 数学与统计运算

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><strong>聚合统计</strong></td><td></td></tr><tr><td><code>sum(axis=None, ...)</code></td><td>沿轴求和。</td></tr><tr><td><code>mean(axis=None, ...)</code></td><td>沿轴求均值。</td></tr><tr><td><code>std(axis=None, ddof=0, ...)</code></td><td>标准差（<code>ddof=0</code> 为总体，<code>ddof=1</code> 为样本）。</td></tr><tr><td><code>var(axis=None, ddof=0, ...)</code></td><td>方差。</td></tr><tr><td><code>min(axis=None, ...)</code> / <code>max(...)</code></td><td>最小值 / 最大值。</td></tr><tr><td><code>argmin(axis=None, ...)</code> / <code>argmax(...)</code></td><td>最小值 / 最大值的索引。</td></tr><tr><td><code>ptp(axis=None, ...)</code></td><td>峰峰值（<code>max - min</code>）。</td></tr><tr><td><code>median(axis=None, ...)</code></td><td>中位数。</td></tr><tr><td><code>percentile(q, axis=None, ...)</code></td><td>q 百分位数（q 为 0-100）。</td></tr><tr><td><code>quantile(q, axis=None, ...)</code></td><td>q 分位数（q 为 0-1，NumPy 1.15+）。</td></tr><tr><td><strong>累积与差分</strong></td><td></td></tr><tr><td><code>cumsum(axis=None, ...)</code></td><td>累积和。</td></tr><tr><td><code>cumprod(axis=None, ...)</code></td><td>累积积。</td></tr><tr><td><code>diff(n=1, axis=-1, ...)</code></td><td>n 阶差分（后减前）。</td></tr><tr><td><code>gradient(edge_order=1)</code></td><td>计算梯度（多维数组返回各维度梯度）。</td></tr><tr><td><strong>线性代数</strong></td><td></td></tr><tr><td><code>dot(b, out=None)</code></td><td>点积（1D 为内积，2D 为矩阵乘法）。</td></tr><tr><td><code>vdot(b)</code></td><td>向量点积（处理复数时共轭）。</td></tr><tr><td><code>inner(b)</code></td><td>内积（最后一维对齐）。</td></tr><tr><td><code>outer(b, out=None)</code></td><td>外积（<code>a[:, None] * b[None, :]</code>）。</td></tr><tr><td><code>matmul(b, out=None)</code></td><td>矩阵乘法（<code>@</code> 运算符，支持广播）。</td></tr><tr><td><code>tensordot(b, axes=2)</code></td><td>张量点积（沿指定轴求和）。</td></tr><tr><td><code>cross(b, ...)</code></td><td>叉积（3D 向量）。</td></tr><tr><td><code>trace(offset=0, ...)</code></td><td>迹（对角线元素和）。</td></tr></tbody></table>
