---
topic: "形状与维度方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 形状与维度方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>reshape(shape, order='C')</code></td><td>返回新形状的数组（不改变原数组，需保证元素总数不变）。</td></tr><tr><td><code>resize(new_shape, refcheck=True)</code></td><td><strong>原地修改</strong>数组形状（若新形状更大，会重复填充；更小则截断）。</td></tr><tr><td><code>flatten(order='C')</code></td><td>返回一维<strong>副本</strong>（<code>order='C'</code> 按行，<code>'F'</code> 按列）。</td></tr><tr><td><code>ravel(order='C')</code></td><td>返回一维<strong>视图</strong>（可能复制，优先返回视图）。</td></tr><tr><td><code>squeeze(axis=None)</code></td><td>移除长度为 1 的维度（如 <code>(2,1,3)</code> → <code>(2,3)</code>）。</td></tr><tr><td><code>swapaxes(axis1, axis2)</code></td><td>交换两个维度（如 <code>(2,3)</code> → <code>(3,2)</code>）。</td></tr><tr><td><code>transpose(*axes)</code></td><td>转置数组，可指定轴顺序（无参数时为矩阵转置）。</td></tr><tr><td><code>moveaxis(source, destination)</code></td><td>将轴从 <code>source</code> 移动到 <code>destination</code>（NumPy 1.11+）。</td></tr></tbody></table>
