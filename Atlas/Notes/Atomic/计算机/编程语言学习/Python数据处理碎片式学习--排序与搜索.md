---
topic: "排序与搜索"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 排序与搜索

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>sort(axis=-1, kind=None, ...)</code></td><td><strong>原地</strong>排序（<code>kind='quicksort'</code>/<code>'mergesort'</code>/<code>'heapsort'</code>）。</td></tr><tr><td><code>argsort(axis=-1, kind=None, ...)</code></td><td>返回排序后的索引数组。</td></tr><tr><td><code>argpartition(kth, axis=-1, ...)</code></td><td>返回分区索引（第 k 小元素在正确位置）。</td></tr><tr><td><code>partition(kth, axis=-1, ...)</code></td><td><strong>原地</strong>分区（第 k 小元素在正确位置，左右分别更小 / 更大）。</td></tr><tr><td><code>searchsorted(v, side='left', ...)</code></td><td>在有序数组中找 <code>v</code> 的插入位置。</td></tr><tr><td><code>nonzero()</code></td><td>返回非零元素的索引（元组，每个维度一个数组）。</td></tr><tr><td><code>compress(condition, axis=None, ...)</code></td><td>根据 <code>condition</code>（布尔数组）筛选元素。</td></tr></tbody></table>
