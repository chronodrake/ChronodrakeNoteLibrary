---
topic: "资产"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
source_path: "计算机/CV与图形学/Unity Shader Graph 节点编程.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]"
---
# 资产

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity Shader Graph 节点编程]]

- Unity 中，**资产是项目中可复用、可编辑、可持久化存储的独立资源单元**，是 Unity 引擎能识别、加载、调度使用的所有资源的统称。

- 它的本质是项目`Assets`文件夹下的一个磁盘文件，对应 Project 窗口里的每一个条目，Unity 通过唯一的 GUID 管理它，不会因为改文件名 / 路径就断引用。

- 游戏对象上是资产的引用
