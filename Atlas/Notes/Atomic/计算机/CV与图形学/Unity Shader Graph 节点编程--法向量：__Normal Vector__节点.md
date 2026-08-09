---
topic: "法向量：**Normal Vector**节点"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 法向量：**Normal Vector**节点

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

![e8fef79872e03591b71e05ce84fb5edb](Unity Shader Graph 节点编程.assets/e8fef79872e03591b71e05ce84fb5edb.png)

- 输出当前片元的法向量
- 这里的Space可以选择

  - 视口坐标系View：相机所在的坐标系

  - 局部坐标系Object：物体所在的坐标系

  - 世界坐标系World

  - 法线坐标系Tangent（法线贴图专用）：纹理 UV 局部坐标系

    - 基准：依附模型表面每个点的 UV 切线、副切线、法线构建的局部三轴
    - 核心作用：**解码法线贴图**，贴图里存的凹凸信息全部是切线空间法线
    - 转换：切线空间法线 × TBN 矩阵 → Object 法线 → World/View 法线
    - 不用它就无法正确读取凹凸纹理，这是 PBR 材质必备
