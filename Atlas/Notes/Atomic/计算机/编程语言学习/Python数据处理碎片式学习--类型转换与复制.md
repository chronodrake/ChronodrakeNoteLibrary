---
topic: "类型转换与复制"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 类型转换与复制

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>astype(dtype, ...)</code></td><td>转换数据类型（返回新数组，如 <code>arr.astype(np.float32)</code>）。</td></tr><tr><td><code>view(dtype=None, type=None)</code></td><td>创建视图（不复制数据，改变 dtype 或子类）。</td></tr><tr><td><code>copy(order='C')</code></td><td>创建副本（深拷贝，与原数组无关）。</td></tr><tr><td><code>tolist()</code></td><td>转换为 Python 列表（递归转换，如 2D 数组 → 列表的列表）。</td></tr><tr><td><code>tofile(fid, sep="", format="%s")</code></td><td>写入文件（二进制或文本，<code>sep</code> 为空则二进制）。</td></tr><tr><td><code>tobytes(order='C')</code></td><td>转换为字节串（<code>tostring</code> 已弃用，用 <code>tobytes</code>）。</td></tr></tbody></table>
