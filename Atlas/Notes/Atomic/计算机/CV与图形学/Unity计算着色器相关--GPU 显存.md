---
topic: "GPU 显存"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# GPU 显存

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

主要保存：

- 纹理；
- RenderTexture；
- 顶点和索引缓冲；
- 常量缓冲；
- Structured Buffer；
- Color/Depth Render Target；
- 流体速度、压力、温度和烟雾场。

GPU 适合：

- 大量同构数据；
- 高并行计算；
- 规则网格访问；
- 图像和体积采样；
- 渲染。

跨 CPU/GPU 传输通常比 GPU 内部读取更昂贵，所以应尽量采用：

```
CPU 只上传少量控制参数
        ↓
流体状态长期保留在 GPU
        ↓
Compute Shader 更新
        ↓
Rendering Shader 直接读取
```

避免每帧：

```
GPU → CPU → GPU
```

------
