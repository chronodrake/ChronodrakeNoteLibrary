---
topic: "open()函数与文件对象"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# open()函数与文件对象

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

`open()` 用于打开文件并返回**文件对象**，语法如下：

```python
f = open(file, mode='r', encoding=None)
```

- `file`：文件路径（相对或绝对路径）。
- `mode`：文件打开模式（如读、写、追加等）。
- `encoding`：文件编码（如 `'utf-8'`，处理中文时建议指定）。

<table><thead><tr><th>模式</th><th>说明</th><th>注意</th></tr></thead><tbody><tr><td><code>'r'</code></td><td>只读</td><td>文件必须存在，否则报错。</td></tr><tr><td><code>'w'</code></td><td>只写</td><td>文件不存在则创建；存在则<strong>覆盖</strong>原内容。</td></tr><tr><td><code>'a'</code></td><td>追加</td><td>文件不存在则创建；存在则在<strong>末尾追加</strong>内容。</td></tr><tr><td><code>'r+'</code></td><td>读写</td><td>可读可写，文件必须存在。</td></tr><tr><td><code>'w+'</code></td><td>读写</td><td>可读可写，文件不存在则创建，存在则覆盖。</td></tr><tr><td><code>'a+'</code></td><td>读写</td><td>可读可写，文件不存在则创建，写入时追加到末尾。</td></tr></tbody></table>

注：加 `'b'` 表示二进制模式（如 `'rb'`、`'wb'`），用于处理非文本文件（图片、视频等）
