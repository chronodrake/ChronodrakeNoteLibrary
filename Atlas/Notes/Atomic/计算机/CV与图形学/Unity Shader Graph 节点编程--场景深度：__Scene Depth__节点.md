---
topic: "场景深度：**Scene Depth**节点"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 场景深度：**Scene Depth**节点

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

![QQ_1783754168163](Unity Shader Graph 节点编程.assets/QQ_1783754168163.png)

- 截图节点的作用：输入当前屏幕的UV坐标，得到当前UV坐标对应的z-buffer深度缓冲值
  - 这里使用default输入的默认为当前屏幕的UV坐标，z,w置0（因为unity默认所有的uv坐标都为经过透视投影但是还没有经过透视裁剪的屏幕坐标）
  - 输出的是z-buffer中储存的上一个像素的深度信息（到相机原点的距离）
- 如果输入一个屏幕像素的空间点（x,y,z,w）输出的是自动经过透视裁剪的深度w
