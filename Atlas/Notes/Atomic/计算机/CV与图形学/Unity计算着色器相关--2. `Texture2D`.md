---
topic: "2. `Texture2D`"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 2. `Texture2D`

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

`Texture2D` 主要表示普通二维图片或主要由 CPU/资产系统提供的数据。

常见用途：

- 导入的 PNG、JPG；
- 障碍物蒙版；
- 噪声纹理；
- 火焰颜色渐变；
- 查找表；
- CPU 生成后上传的静态纹理。

例如：

```
[SerializeField]
private Texture2D obstacleTexture;
```

Compute Shader 中作为只读输入：

```
Texture2D<float> _ObstacleTexture;
```

其典型数据流是：

```
图片文件
  ↓ Unity 导入
Texture2D
  ↓ GPU 资源绑定
Shader 只读采样
```

`Texture2D` 可以拥有 CPU 像素副本，但是否保留取决于导入时的 `Read/Write` 设置。

------
