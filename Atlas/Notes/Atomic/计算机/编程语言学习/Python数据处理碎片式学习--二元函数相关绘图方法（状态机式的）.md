---
topic: "二元函数相关绘图方法（状态机式的）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 二元函数相关绘图方法（状态机式的）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.contour(X, Y, Z)</code></td><td>绘制二维等势线</td><td><code>levels</code>：等势线数量 / 指定值；<code>cmap</code>：颜色映射；<code>colors</code>：统一颜色</td><td><code>contour = plt.contour(X,Y,Z, levels=20, cmap='viridis')</code></td></tr><tr><td><code>plt.contourf(X, Y, Z)</code></td><td>绘制填充式等势线（等高面）</td><td>同<code>plt.contour</code></td><td><code>plt.contourf(X,Y,Z, levels=20)</code></td></tr><tr><td><code>plt.clabel(contour)</code></td><td>给等势线添加数值标签</td><td><code>inline</code>：标签是否嵌入线内；<code>fontsize</code>：字体大小</td><td><code>plt.clabel(contour, inline=True, fontsize=8)</code></td></tr><tr><td><code>plt.quiver(X, Y, U, V)</code></td><td>绘制二维矢量场（箭头图）</td><td><code>color</code>：箭头颜色；<code>scale</code>：箭头缩放比例；<code>width</code>：箭头线宽；<code>alpha</code>：透明度</td><td><code>plt.quiver(X,Y,U,V, color='red', scale=50, width=0.005)</code></td></tr></tbody></table>
