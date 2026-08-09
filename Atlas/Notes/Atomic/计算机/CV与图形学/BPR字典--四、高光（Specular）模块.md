---
topic: "四、高光（Specular）模块"
source: "[[迁移/原始笔记/计算机/CV与图形学/BPR字典]]"
source_path: "计算机/CV与图形学/BPR字典.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/BPR字典]]"
---
# 四、高光（Specular）模块

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/BPR字典]]

高光模块控制材质的镜面反射行为，对应BRDF的高光部分，完整的物理BRDF公式为：
`BRDF = 菲涅尔项F × 几何项G × 法线分布项D / (4·N·L · N·V)`
（N=法线，L=入射光方向，V=视线方向）
