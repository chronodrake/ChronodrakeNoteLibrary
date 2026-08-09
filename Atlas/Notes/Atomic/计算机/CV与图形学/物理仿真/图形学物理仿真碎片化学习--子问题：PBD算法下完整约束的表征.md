---
topic: "子问题：PBD算法下完整约束的表征"
source: "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]"
source_path: "计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]"
---
# 子问题：PBD算法下完整约束的表征

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]

1. 问题定义
我们有一个约束函数 $C(\mathbf{p})$，当前预测位置下约束值为 $C(\mathbf{p})$，我们希望找到一个位置修正量 $\Delta \mathbf{p}$，使得修正后约束满足：
$$C(\mathbf{p} + \Delta \mathbf{p}) = 0$$

 2. 一阶泰勒近似
因为约束通常是非线性的，无法直接求解，因此用**一阶泰勒展开**做近似：
$$C(\mathbf{p} + \Delta \mathbf{p}) \approx C(\mathbf{p}) + \nabla C(\mathbf{p}) \cdot \Delta \mathbf{p} = 0$$
其中 $\nabla C$ 是约束函数对位置的梯度，代表约束变化最快的方向。

 3. 梯度方向修正
位置修正量一定沿着约束梯度方向（最速下降方向，修正效率最高），因此设：
$$\Delta \mathbf{p} = \lambda \cdot \nabla C(\mathbf{p})$$
$\lambda$ 是拉格朗日乘子，决定修正的幅度。

4. 求解拉格朗日乘子
把 $\Delta \mathbf{p}$ 代入泰勒近似公式：
$$C + \nabla C \cdot (\lambda \nabla C) = 0$$
$$C + \lambda \cdot |\nabla C|^2 = 0$$
解得：
$$\lambda = -\frac{C}{|\nabla C|^2}$$

 5. 质量加权修正
如果约束涉及多个粒子，每个粒子的修正量要按**逆质量比例分配**（质量越大，移动越少）：
- 第 $i$ 个粒子的修正量：$\Delta \mathbf{p}_i = \lambda \cdot w_i \cdot \nabla_{\mathbf{p}_i} C$
- 分母替换为所有粒子的梯度加权和：$\lambda = -\frac{C}{\sum_j w_j \cdot |\nabla_{\mathbf{p}_j} C|^2}$

6. 例：双粒子距离约束
- 约束：$C = |\mathbf{p}_1 - \mathbf{p}_2| - d_0 = 0$（两粒子距离等于静止长度 $d_0$）
- 梯度：$\nabla_1 C = \frac{\mathbf{p}_1-\mathbf{p}_2}{|\mathbf{p}_1-\mathbf{p}_2|} = \mathbf{n}$（单位向量，从p2指向p1）；$\nabla_2 C = -\mathbf{n}$
- 两粒子质量相同，$w_1=w_2=w$
- 分母：$w|\mathbf{n}|^2 + w|-\mathbf{n}|^2 = 2w$
- 拉格朗日乘子：$\lambda = -\frac{C}{2w}$
- 修正量：
  $$\Delta \mathbf{p}_1 = \lambda w \nabla_1 C = -\frac{C}{2}\mathbf{n}$$
  $$\Delta \mathbf{p}_2 = \lambda w \nabla_2 C = \frac{C}{2}\mathbf{n}$$

结果为：两个粒子各往中间移动一半的距离误差
