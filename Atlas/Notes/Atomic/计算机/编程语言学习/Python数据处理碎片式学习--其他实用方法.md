---
topic: "其他实用方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 其他实用方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>conj()</code> / <code>conjugate()</code></td><td>返回复数的共轭数组。</td></tr><tr><td><code>round(decimals=0, out=None)</code></td><td>四舍五入到指定小数位。</td></tr><tr><td><code>clip(min=None, max=None, out=None)</code></td><td>将元素限制在 <code>[min, max]</code> 区间。</td></tr><tr><td><code>byteswap(inplace=False)</code></td><td>交换字节序（如大端→小端，<code>inplace=True</code> 则原地修改）。</td></tr><tr><td><code>newbyteorder(new_order='S')</code></td><td>改变字节序（返回新数组，<code>'S'</code> 交换，<code>'&lt;'</code> 小端，<code>'&gt;'</code> 大端）。</td></tr><tr><td><code>dump(file)</code></td><td>将数组 pickle 到文件。</td></tr><tr><td><code>dumps()</code></td><td>返回数组的 pickle 字节串。</td></tr><tr><td><code>getfield(dtype, offset=0)</code></td><td>获取结构化数组的字段（<code>offset</code> 为字节偏移）。</td></tr><tr><td><code>setfield(val, dtype, offset=0)</code></td><td>设置结构化数组的字段。</td></tr></tbody></table>
