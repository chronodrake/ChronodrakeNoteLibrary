---
topic: "Material 的状态记忆"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# Material 的状态记忆

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

Material 可以跨帧保存参数。

例如：

```
material.SetFloat("_Intensity", 5.0f);
```

只要没有再次修改或销毁 Material，后续绘制会继续使用这个值。

如果 Material 绑定了一张 `RenderTexture`：

```
material.SetTexture("_SmokeTex", smokeTexture);
```

只要 `RenderTexture` 对象没有被替换，Compute Shader 每帧改变纹理内容后，Material 会自动读取其新内容。

```
Material 一直引用同一 GPU 纹理
                  ↓
纹理内部数据每帧变化
                  ↓
不需要每帧重新 SetTexture
```

如果使用 ping-pong 并交换了纹理对象，则需要更新绑定：

```
(smokeRead, smokeWrite) =
    (smokeWrite, smokeRead);

material.SetTexture(
    "_SmokeTex",
    smokeRead
);
```

------
