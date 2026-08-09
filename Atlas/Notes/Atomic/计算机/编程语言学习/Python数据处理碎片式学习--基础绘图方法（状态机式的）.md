---
topic: "基础绘图方法（状态机式的）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 基础绘图方法（状态机式的）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.plot(x, y)</code></td><td>绘制折线图 / 曲线图</td><td><code>color</code>：颜色；<code>linestyle</code>：线型；<code>marker</code>：点标记；<code>label</code>：图例标签</td><td><code>plt.plot(x, y, color='blue', linestyle='--', marker='o', label='data')</code></td></tr><tr><td><code>plt.scatter(x, y)</code></td><td>绘制散点图</td><td><code>s</code>：点大小；<code>c</code>：点颜色（可传入数组映射颜色）；<code>cmap</code>：颜色映射；<code>alpha</code>：透明度</td><td><code>plt.scatter(x, y, s=50, c=z, cmap='viridis', alpha=0.7)</code></td></tr><tr><td><code>plt.bar(x, height)</code></td><td>绘制柱状图</td><td><code>width</code>：柱宽度；<code>color</code>：柱颜色；<code>edgecolor</code>：柱边框颜色</td><td><code>plt.bar(x, height, width=0.5, color='green')</code></td></tr><tr><td><code>plt.barh(y, width)</code></td><td>绘制水平柱状图</td><td>同<code>plt.bar</code>，参数对应水平方向</td><td><code>plt.barh(y, width)</code></td></tr><tr><td><code>plt.hist(x, bins)</code></td><td>绘制直方图</td><td><code>bins</code>：分箱数量 / 边界；<code>density</code>：是否归一化；<code>color</code>：颜色</td><td><code>plt.hist(data, bins=20, density=True, color='orange')</code></td></tr><tr><td><code>plt.pie(x, labels)</code></td><td>绘制饼图</td><td><code>labels</code>：扇区标签；<code>autopct</code>：百分比显示格式；<code>colors</code>：扇区颜色</td><td><code>plt.pie(sizes, labels=['A','B','C'], autopct='%1.1f%%')</code></td></tr><tr><td><code>plt.imshow(img)</code></td><td>显示图像</td><td><code>cmap</code>：颜色映射（灰度图用<code>'gray'</code>）；<code>interpolation</code>：插值方式</td><td><code>plt.imshow(image, cmap='gray', interpolation='bilinear')</code></td></tr></tbody></table>
