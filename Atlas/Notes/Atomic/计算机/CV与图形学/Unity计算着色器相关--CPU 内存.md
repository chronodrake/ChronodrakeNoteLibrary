---
topic: "CPU 内存"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# CPU 内存

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

主要保存：

- C# 对象；
- 游戏逻辑状态；
- `Transform`；
- 输入状态；
- Inspector 参数；
- 网格和纹理的 CPU 副本；
- GPU 命令描述。

CPU 适合：

- 复杂控制逻辑；
- 串行决策；
- 对象生命周期管理；
- 少量参数计算；
- 调度 GPU 工作。
