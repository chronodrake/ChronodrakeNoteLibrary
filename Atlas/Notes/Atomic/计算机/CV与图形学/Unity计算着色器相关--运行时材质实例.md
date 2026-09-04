---
topic: "运行时材质实例"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 运行时材质实例

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

```
Material runtimeMaterial =
    new Material(shader);
```

这是运行时对象，不再使用时需要：

```
Destroy(runtimeMaterial);
```

频繁创建材质会：

- 增加内存；
- 产生资源管理负担；
- 破坏批处理；
- 增加 Draw Call 状态切换。

通常应创建后长期复用。

------
