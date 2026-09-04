---
topic: "基础颜色板块：BaseColor"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 基础颜色板块：BaseColor

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

- 根据菲涅尔定理反射建模凝胶的高光
- 根据视线和材质法线方向得到菲涅尔系数，与基础色相乘得到史莱姆的基础颜色

![dce8f1e75bb1895e7da3919f9c9ad8d7](Unity Shader Graph 节点编程.assets/dce8f1e75bb1895e7da3919f9c9ad8d7.png)

- 计算方式：
  1. 点乘视线方向和Mesh法线方向，得到NV乘积
  2. $（1 - 0.6 \times NV）^{4}$建模菲涅尔反射系数，4次方为调制项，使得产生高光
  3. 将反射系数与基础颜色相乘得到BaseColor
