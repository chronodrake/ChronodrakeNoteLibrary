---
topic: "显示和保存（状态机式的）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 显示和保存（状态机式的）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.show()</code></td><td>显示图表（弹出窗口）</td><td>无</td><td><code>plt.show()</code></td></tr><tr><td><code>plt.savefig(fname)</code></td><td>保存图表到文件</td><td><code>fname</code>：文件名（支持<code>png/jpg/pdf/svg</code>等）；<code>dpi</code>：分辨率；<code>bbox_inches</code>：裁剪空白（<code>'tight'</code>）</td><td><code>plt.savefig('plot.png', dpi=300, bbox_inches='tight')</code></td></tr></tbody></table>
