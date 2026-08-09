---
topic: "折射板块（使用自发光实现）：Emission"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 折射板块（使用自发光实现）：Emission

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

- 根据厚度和偏折强度系点乘平面法线近似建模凝胶对光线的偏折效果，实现一个类似折射的效果（与蒙特卡洛路径追踪比还是差远了）

![ ](Unity Shader Graph 节点编程.assets/126bc79fda2f3903d05b358b7c6c6c64.png)

- 计算方式：
  1. 根据当前片元深度与Z-Buffer得到该史莱姆凝胶的厚度$d$，进行Clamp饱和钳位防止超出限制
  2. 厚度与指定的折射系数（偏移系数）$d \times \lambda$得到总偏移系数$m$
  3. 将总偏移系数点乘该面元处的法线（**这里的法线需要是View视口坐标**）$m \cdot \vec{n}$​，取其X和Y通道（对应UV的通道）得到偏移向量
  4. 将偏移向量变为四维向量后与原面元屏幕位置相加得到折射（偏移）后的结果

	![7f6a09e83ffa70ef41da80bd822d505f](Unity Shader Graph 节点编程.assets/7f6a09e83ffa70ef41da80bd822d505f.png)

  5. 同BaseColor板块，Z-Buffer与当前坐标深度相减得到史莱姆凝胶的厚度的相反数，再将其与衰减系数（可调参数）相乘放置在自然常数指数上面，建模光线折射的衰减
  6. 用这个自然指数作为插值量对屏幕坐标进行插值
  ![a6e662c7c4431abb6fa55b4fb66789e7](Unity Shader Graph 节点编程.assets/a6e662c7c4431abb6fa55b4fb66789e7.png)
  7. 利用 1 - 菲涅尔反射系数得到菲涅尔透射系数（自乘一次的rim） ，作为最终的透射调制项，建模菲涅尔透射，调整透射的物理呈现
