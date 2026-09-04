---
topic: "维度与形状"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 维度与形状

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>shape</code></td><td>元组，表示数组的维度（如 <code>(2, 3)</code> 表示 2 行 3 列）。</td></tr><tr><td><code>ndim</code></td><td>整数，数组的维度数（秩），如 <code>2</code> 表示二维数组。</td></tr><tr><td><code>size</code></td><td>整数，数组元素的总个数（等于 <code>shape</code> 各元素的乘积）。</td></tr><tr><td><code>strides</code></td><td>元组，每个维度的字节步长（内存中连续元素的字节差）。</td></tr></tbody></table>
