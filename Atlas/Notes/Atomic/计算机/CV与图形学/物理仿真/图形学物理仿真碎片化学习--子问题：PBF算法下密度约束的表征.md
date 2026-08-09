---
topic: "子问题：PBF算法下密度约束的表征"
source: "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]"
source_path: "计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]"
---
# 子问题：PBF算法下密度约束的表征

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/物理仿真/图形学物理仿真碎片化学习]]

完全遵循 PBD 约束投影的通用数学框架，仅将约束函数替换为密度约束。

1. 约束函数定义
每个粒子 `i` 对应一个纯位置域的完整约束：
$$ C_i(\mathbf{p}_1,\mathbf{p}_2,...,\mathbf{p}_n) = \frac{\rho_i}{\rho_0} - 1 = 0 $$
其中粒子 `i` 的局域密度由标准 SPH 核插值计算（粒子质量统一，公式省略质量项）：
$$ \rho_i = \sum_j W(\mathbf{p}_i - \mathbf{p}_j, h) $$
- 密度计算使用**Poly6 核**：中心区域平滑，边界导数为 0，适合密度标量插值
- 梯度计算使用**Spiky 核**：中心梯度非零，压力计算更稳定
- `h` 为平滑核支持半径，决定粒子交互范围与空间分辨率

2. 一阶泰勒近似
约束为非线性，无法直接求解，沿梯度方向做一阶泰勒展开近似：
$$ C_i(\mathbf{p} + \Delta \mathbf{p}) \approx C_i(\mathbf{p}) + \nabla C_i(\mathbf{p}) \cdot \Delta \mathbf{p} = 0 $$

3. 约束梯度计算
对约束函数关于粒子 `k` 求梯度，分自身粒子与邻居粒子两种情况：
$$ \nabla_{\mathbf{p}_k} C_i = \frac{1}{\rho_0}
\begin{cases}
\sum_j \nabla W(\mathbf{p}_i-\mathbf{p}_j, h) & k=i \\
-\nabla W(\mathbf{p}_i-\mathbf{p}_j, h) & k=j
\end{cases} $$
- 梯度指向密度增长最快的方向，约束修正沿梯度反方向移动粒子，即可降低局域密度

4. 求解拉格朗日乘子 λ
位置修正沿梯度方向：$\Delta \mathbf{p} = \lambda \cdot \nabla C_i$，代入泰勒近似式，加入 CFM（约束力混合）正则化项 $\varepsilon$ 防止除零、软化约束：
$$ \lambda_i = -\frac{C_i}{\sum_k \left| \nabla_{\mathbf{p}_k} C_i \right|^2 + \varepsilon} $$
- $\lambda_i$ 为粒子 `i` 的约束修正系数：负值表示密度过高需向外扩散，正值表示密度过低需向内聚集

5. 位置修正量计算
每个粒子的最终位置修正，由自身约束与所有邻居粒子的约束共同贡献：
$$ \Delta \mathbf{p}_i = \frac{1}{\rho_0} \sum_j (\lambda_i + \lambda_j) \nabla W(\mathbf{p}_i-\mathbf{p}_j, h) $$
- 单次修正无法完全满足约束，通过多次迭代逐步收敛到合法位置
