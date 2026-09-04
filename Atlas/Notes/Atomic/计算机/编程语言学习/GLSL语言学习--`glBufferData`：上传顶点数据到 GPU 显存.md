---
topic: "`glBufferData`：上传顶点数据到 GPU 显存"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# `glBufferData`：上传顶点数据到 GPU 显存

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

这是核心的 CPU→GPU 数据传输步骤，底层发生 3 件事：

1. 显存分配：驱动根据传入的size和usage参数，在 GPU 显存中分配一块连续的内存空间：
   - `GL_STATIC_DRAW`：数据几乎不修改、绘制次数极多，驱动会分配到 GPU 的高速显存（靠近着色器核心的 DRAM），访问延迟最低。
   - `GL_DYNAMIC_DRAW`：数据频繁修改，驱动会分配到可快速写入的显存区域，甚至做系统内存 - 显存的映射，方便 CPU 更新。
   - `GL_STREAM_DRAW`：数据每帧修改、只用一次，驱动会用环形缓冲区，避免频繁分配释放
2. DMA 传输：驱动启动DMA（直接内存访问） 传输，把 CPU 系统内存里的顶点数组，通过 PCIe 总线，完整拷贝到刚刚分配的 GPU 显存中。
   - 关键特性：DMA 传输完全不需要 CPU 参与，CPU 只需要发起传输，就可以继续执行后续代码，DMA 控制器会自动完成数据拷贝，避免 CPU 被 IO 占用。
3. **状态记录**：驱动把这块显存的物理地址、大小、usage 参数，记录到 VBO 的管理对象中，后续 GPU 可以通过 VBO 直接定位到显存里的顶点数据。

- **关键结论**：`glBufferData`调用完成后，CPU 里的顶点数组就可以释放了！后续绘制用的是 GPU 显存里的数据，和 CPU 内存无关。

```cpp
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```
