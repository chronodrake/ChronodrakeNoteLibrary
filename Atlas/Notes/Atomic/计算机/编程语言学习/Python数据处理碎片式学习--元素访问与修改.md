---
topic: "元素访问与修改"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 元素访问与修改

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>item(*args)</code></td><td>获取单个元素（如 <code>arr.item(0,1)</code>，比索引更高效）。</td></tr><tr><td><code>take(indices, axis=None, ...)</code></td><td>沿指定轴取元素（<code>indices</code> 为索引数组）。</td></tr><tr><td><code>put(indices, values, ...)</code></td><td>沿指定轴设置元素（<code>indices</code> 为索引数组，<code>values</code> 为对应值）。</td></tr><tr><td><code>fill(value)</code></td><td><strong>原地</strong>用指定值填充整个数组。</td></tr><tr><td><code>repeat(repeats, axis=None)</code></td><td>重复元素（<code>repeats</code> 为重复次数，可沿轴）。</td></tr><tr><td><code>choose(choices, out=None, ...)</code></td><td>根据索引数组从 <code>choices</code> 中选择元素。</td></tr></tbody></table>
