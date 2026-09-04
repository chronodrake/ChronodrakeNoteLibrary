---
topic: "屏幕位置：**Screen Position**节点"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 屏幕位置：**Screen Position**节点

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

![5e3bb8e859cd5b75fd297db07d42592b](Unity Shader Graph 节点编程.assets/5e3bb8e859cd5b75fd297db07d42592b.png)

- 输出当前的面元的经过透视变化但是还没有经过透视裁剪的屏幕坐标，形式为（x,y,z,w），w表示深度，指的是当前面元的深度
- 使用Split节点可以拆分w通道，得到当前物体的深度
