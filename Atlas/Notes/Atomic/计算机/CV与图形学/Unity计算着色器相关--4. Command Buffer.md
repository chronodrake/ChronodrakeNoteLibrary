---
topic: "4. Command Buffer"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 4. Command Buffer

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

用于传递“应该执行什么命令”：

```
设置参数
绑定纹理
Dispatch Compute Shader
绘制 Mesh
切换 Render Target
```

Command Buffer 不主要保存流体状态，而是保存操作顺序。

------
