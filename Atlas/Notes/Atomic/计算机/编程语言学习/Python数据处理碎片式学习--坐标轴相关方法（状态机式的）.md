---
topic: "坐标轴相关方法（状态机式的）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 坐标轴相关方法（状态机式的）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.xlabel(label)</code></td><td>设置 x 轴标签</td><td><code>fontsize</code>：字体大小；<code>color</code>：字体颜色</td><td><code>plt.xlabel('Time', fontsize=12)</code></td></tr><tr><td><code>plt.ylabel(label)</code></td><td>设置 y 轴标签</td><td>同<code>plt.xlabel</code></td><td><code>plt.ylabel('Amplitude', fontsize=12)</code></td></tr><tr><td><code>plt.xlim(left, right)</code></td><td>设置 x 轴范围</td><td><code>left/right</code>：x 轴最小值 / 最大值</td><td><code>plt.xlim(0, 10)</code></td></tr><tr><td><code>plt.ylim(bottom, top)</code></td><td>设置 y 轴范围</td><td>同<code>plt.xlim</code></td><td><code>plt.ylim(-5, 5)</code></td></tr><tr><td><code>plt.xticks(ticks, labels)</code></td><td>设置 x 轴刻度</td><td><code>ticks</code>：刻度位置；<code>labels</code>：刻度标签</td><td><code>plt.xticks([0,1,2], ['Jan','Feb','Mar'])</code></td></tr><tr><td><code>plt.yticks(ticks, labels)</code></td><td>设置 y 轴刻度</td><td>同<code>plt.xticks</code></td><td><code>plt.yticks([0,1,2])</code></td></tr><tr><td><code>plt.axis('equal')</code></td><td>强制 x/y 轴比例相等</td><td>无</td><td><code>plt.axis('equal')</code></td></tr><tr><td><code>plt.axis('off')</code></td><td>隐藏坐标轴</td><td>无</td><td><code>plt.axis('off')</code></td></tr><tr><td><code>plt.grid()</code></td><td>显示网格</td><td><code>alpha</code>：透明度；<code>linestyle</code>：网格线型；<code>color</code>：网格颜色</td><td><code>plt.grid(alpha=0.3, linestyle='--')</code></td></tr></tbody></table>
