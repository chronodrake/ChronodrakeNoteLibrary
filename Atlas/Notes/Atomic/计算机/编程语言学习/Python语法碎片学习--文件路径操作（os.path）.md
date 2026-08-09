---
topic: "文件路径操作（os.path）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 文件路径操作（os.path）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.path.abspath(path)</code></td><td>返回路径的<strong>绝对路径</strong>（如 <code>os.path.abspath("file.txt")</code>）。</td></tr><tr><td><code>os.path.basename(path)</code></td><td>返回路径的<strong>文件名部分</strong>（如 <code>os.path.basename("/a/b/c.txt")</code> → <code>"c.txt"</code>）。</td></tr><tr><td><code>os.path.dirname(path)</code></td><td>返回路径的<strong>目录部分</strong>（如 <code>os.path.dirname("/a/b/c.txt")</code> → <code>"/a/b"</code>）。</td></tr><tr><td><code>os.path.exists(path)</code></td><td>判断路径<strong>是否存在</strong>（返回 <code>True</code>/<code>False</code>）。</td></tr><tr><td><code>os.path.isfile(path)</code></td><td>判断是否为<strong>文件</strong>。</td></tr><tr><td><code>os.path.isdir(path)</code></td><td>判断是否为<strong>目录</strong>。</td></tr><tr><td><code>os.path.join(path, *paths)</code></td><td>智能拼接路径（见上文示例）。</td></tr><tr><td><code>os.path.split(path)</code></td><td>分割路径为 <code>(目录, 文件名)</code> 元组（如 <code>os.path.split("/a/b/c.txt")</code> → <code>("/a/b", "c.txt")</code>）。</td></tr><tr><td><code>os.path.splitext(path)</code></td><td>分割路径为 <code>(文件名, 扩展名)</code> 元组（如 <code>os.path.splitext("c.txt")</code> → <code>("c", ".txt")</code>）。</td></tr><tr><td><code>os.path.getsize(path)</code></td><td>返回文件大小（字节）。</td></tr></tbody></table>
