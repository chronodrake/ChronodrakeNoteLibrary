---
topic: "Spiky 平滑核及其梯度"
source: "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]"
source_path: "计算机/CV与图形学/物理仿真/史莱姆模拟.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]"
---
# Spiky 平滑核及其梯度

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]

**核心用途**：压力梯度计算、约束求解、位置修正
- 核函数公式：$W(r) = \frac{15}{\pi h^6} (h-r)^3$
- 梯度公式：$\nabla W(r) = -\frac{45}{\pi h^6} (h-r)^2 \cdot \frac{\mathbf{r}}{r}$
- 特点：
  1.  中心处梯度非零，可产生有效的压力排斥力，避免粒子堆叠结块
  2.  梯度方向沿粒子连线，符合压力的物理方向
- 对应实现：
  - `SpikyKernelPow3(float r)`：Spiky核函数本身，用于表面张力等计算
  - `DerivativeSpikyPow3(float r)`：Spiky核的一阶导数，用于约束梯度求解

---
