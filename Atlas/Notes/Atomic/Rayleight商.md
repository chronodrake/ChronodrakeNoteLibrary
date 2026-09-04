---
up:
related:
date: 2026-08-18
tags:
---
# Rayleight商

## 目的
- 定义一个量，表征矩阵对某一个方向上的向量的作用强度
> 能否用一个标量 $\rho$，近似描述矩阵 $A$ 在方向 $x$ 上的作用强度？

## 实现
设
$$A\in\mathbb{R}^{n\times n}, \qquad x\in\mathbb{R}^n\setminus\{0\}.$$
Rayleigh 商定义为
$$R_A(x) = \frac{x^{\mathsf T}Ax}{x^{\mathsf T}x}.$$
若 $|x|_2=1$，则
$$R_A(x)=x^{\mathsf T}Ax.$$
## 特性
- Rayleight商的极值对应矩阵的特征值
- 其驻点方向对应矩阵的特征向量
- Rayleight商一般用于表征对称矩阵的性质（eg：协方差矩阵）

## 上下文

- 对称矩阵的特征值和特征向量与Rayleight商息息相关
	- 我们正是通过定义对Rayleight商的最小二乘证明了对于统计协方差矩阵或者刚体的惯量矩阵（其实这俩是一个东西），其特征向量对应该矩阵能量（二次型）的主轴方向，同时也是最贴近直线的方向向量方向
	- 在点云重建、PCA分析、线性回归中有很大用处

## 广义化
- 推广到一般有[[广义Rayleight商]]
