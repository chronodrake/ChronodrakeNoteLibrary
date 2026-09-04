---
topic: "标题、图例和彩色条（状态机式的）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 标题、图例和彩色条（状态机式的）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.title(label)</code></td><td>设置图表标题</td><td><code>fontsize</code>：字体大小；<code>loc</code>：标题位置（<code>'center'/'left'/'right'</code>）</td><td><code>plt.title('Result', fontsize=14, loc='center')</code></td></tr><tr><td><code>plt.legend()</code></td><td>显示图例</td><td><code>loc</code>：图例位置（<code>'best'/'upper right'</code>等）；<code>fontsize</code>：字体大小</td><td><code>plt.legend(loc='best', fontsize=10)</code></td></tr><tr><td><code>plt.colorbar(mappable)</code></td><td>添加颜色条</td><td><code>label</code>：颜色条标签；<code>orientation</code>：方向（<code>'vertical'/'horizontal'</code>）</td><td><code>plt.colorbar(contour, label='Value')</code></td></tr></tbody></table>
