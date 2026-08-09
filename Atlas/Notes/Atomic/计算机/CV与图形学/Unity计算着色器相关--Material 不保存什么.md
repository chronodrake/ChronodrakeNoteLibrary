---
topic: "Material 不保存什么"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Material 不保存什么

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Material 通常不负责保存：

- Mesh 顶点；
- 每帧完整的流体状态；
- Camera Color；
- 大量粒子数组；
- Shader 线程局部变量；
- Compute Shader 的执行结果本身。

例如：

```
material.SetTexture("_SmokeTex", smokeTexture);
```

不是把烟雾像素复制到 Material，而是建立：

```
Material 的 _SmokeTex 参数
        ↓
引用 smokeTexture 对应的 GPU 资源
```

真正的烟雾状态仍然保存在 `RenderTexture` 中。

------
