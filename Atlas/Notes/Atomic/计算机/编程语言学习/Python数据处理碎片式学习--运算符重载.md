---
topic: "运算符重载"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 运算符重载

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>__getitem__(key)</code></td><td>索引访问（如 <code>arr[0]</code>、<code>arr[:, 1]</code>）。</td></tr><tr><td><code>__setitem__(key, value)</code></td><td>索引赋值（如 <code>arr[0] = 1</code>）。</td></tr><tr><td><code>__len__()</code></td><td>长度（<code>len(arr)</code>，返回第一维大小）。</td></tr><tr><td><code>__iter__()</code></td><td>迭代器（可遍历第一维元素）。</td></tr><tr><td><code>__add__</code>、<code>__sub__</code>、<code>__mul__</code>、<code>__truediv__</code></td><td>算术运算符（<code>+</code>、<code>-</code>、<code>*</code>、<code>/</code>，元素级运算）。</td></tr><tr><td><code>__radd__</code> 等</td><td>反向算术运算符（如 <code>1 + arr</code>）。</td></tr></tbody></table>
