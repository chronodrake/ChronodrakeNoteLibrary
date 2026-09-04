---
topic: "画布与子图管理"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 画布与子图管理

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.figure()</code></td><td>创建新画布（Figure 对象）</td><td><code>figsize=(w,h)</code>：画布尺寸（英寸）；<code>dpi</code>：分辨率；<code>facecolor</code>：背景色</td><td><code>plt.figure(figsize=(8,6), dpi=100)</code></td></tr><tr><td><code>plt.subplot(nrows, ncols, index)</code></td><td>在画布上创建单个子图</td><td><code>nrows/ncols</code>：子图网格的行数 / 列数；<code>index</code>：子图位置（从 1 开始）</td><td><code>plt.subplot(2,2,1)</code>（2x2 网格的第 1 个子图）</td></tr><tr><td><code>plt.subplots(nrows, ncols)</code></td><td>批量创建子图网格，返回画布和子图数组</td><td><code>nrows/ncols</code>：子图网格的行数 / 列数；<code>sharex/sharey</code>：是否共享坐标轴</td><td><code>fig, axes = plt.subplots(2,2)</code></td></tr><tr><td><code>plt.gca()</code></td><td>获取当前坐标轴（Axes 对象）</td><td>无</td><td><code>ax = plt.gca()</code></td></tr><tr><td><code>plt.gcf()</code></td><td>获取当前画布（Figure 对象）</td><td>无</td><td><code>fig = plt.gcf()</code></td></tr><tr><td><code>plt.clf()</code></td><td>清空当前画布</td><td>无</td><td><code>plt.clf()</code></td></tr><tr><td><code>plt.close()</code></td><td>关闭画布</td><td>无参数关闭当前画布；<code>'all'</code>关闭所有画布</td><td><code>plt.close('all')</code></td></tr></tbody></table>

这里有两种处理这种绘图系统的范式：

- 一种是状态机式的，通过一些接口调整画布与plt之间的状态
- 一种是OOP式的，通过返回一些画布上的对象用oop的方式交互，管理属性和行为
