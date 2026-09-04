---
topic: "环境变量管理"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 环境变量管理

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.environ</code></td><td>字典对象，包含<strong>所有环境变量</strong>（如 <code>os.environ["PATH"]</code>）。</td></tr><tr><td><code>os.getenv(key, default=None)</code></td><td>获取指定环境变量的值（不存在则返回<code>default</code>）。</td></tr><tr><td><code>os.putenv(key, value)</code></td><td>设置环境变量（注意：部分系统不生效，推荐直接修改 <code>os.environ</code>）。</td></tr><tr><td><code>os.unsetenv(key)</code></td><td>删除环境变量（同样推荐修改 <code>os.environ</code>）。</td></tr></tbody></table>
