---
topic: "内存与视图"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 内存与视图

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>data</code></td><td>缓冲区对象，指向数组数据的内存区域。</td></tr><tr><td><code>base</code></td><td><code>ndarray</code> 或 <code>None</code>，若数组是视图，则指向原数组；否则为 <code>None</code>。</td></tr><tr><td><code>flags</code></td><td>类字典对象，包含数组的内存布局信息（如 <code>C_CONTIGUOUS</code>、<code>OWNDATA</code>）。</td></tr></tbody></table>
