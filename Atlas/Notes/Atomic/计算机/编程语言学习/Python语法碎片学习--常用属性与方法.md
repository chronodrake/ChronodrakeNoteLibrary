---
topic: "常用属性与方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 常用属性与方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.name</code></td><td>返回操作系统名称（<code>"nt"</code>→Windows，<code>"posix"</code>→Unix/Linux/macOS）。</td></tr><tr><td><code>os.sep</code></td><td>路径分隔符（Windows→<code>\</code>，Unix→<code>/</code>）。</td></tr><tr><td><code>os.linesep</code></td><td>行终止符（Windows→<code>\r\n</code>，Unix→<code>\n</code>）。</td></tr><tr><td><code>os.stat(path)</code></td><td>获取文件 / 目录的<strong>状态信息</strong>（如大小、修改时间等）。</td></tr><tr><td><code>os.utime(path, times)</code></td><td>修改文件的<strong>访问时间和修改时间</strong>。</td></tr></tbody></table>
