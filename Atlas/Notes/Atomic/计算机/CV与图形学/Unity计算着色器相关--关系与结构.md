---
topic: "关系与结构"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 关系与结构

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

1. Shader：Shader表征了渲染管线的时候光栅化流程中GPU对数据的操作
   - 其状态参量为：当前场景光照、材质属性采样器等相关资源
   - 定义了计算的结构和管线
2. Material：Material是Shader的一个赋予了本征属性的实例，是具体的数据（本征量 + Shader的计算结构）
3.
