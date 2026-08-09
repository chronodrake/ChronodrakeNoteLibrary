---
topic: "目的性"
source: "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
source_path: "计算机/CV与图形学/Unity计算着色器相关.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]"
---
# 目的性

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Unity计算着色器相关]]

GPU 着色器本质上应被看作一组并行执行的程序，而不是负责长期保存状态的对象。

Shader 每次执行时：

1. 从绑定的资源中读取输入；
2. 在寄存器中进行临时计算；
3. 将结果写入指定输出资源；
4. 线程结束后，局部变量消失。

因此，如果需要让某一帧的计算结果成为下一帧的输入，就必须引入独立的状态存储对象：

```
第 n 帧状态资源
      ↓ Shader 读取
并行计算
      ↓ Shader 写入
第 n+1 帧状态资源
```

例如流体速度的状态转移：

$ \mathbf u^{n+1} = F(\mathbf u^n,\Delta t,\mathbf f,p,\ldots) $

其中：

- Shader/Compute Shader 表示状态转移函数 \(F\)；
- `RenderTexture` 或 `GraphicsBuffer` 保存状态 \(\mathbf u^n\)；
- C# 负责选择输入输出资源和发出计算命令。

所以需要区分：

```
Shader：
    描述状态如何演化

Texture / Buffer：
    保存状态

Material：
    保存渲染 Shader 的参数值和资源绑定关系

C# / URP：
    组织执行顺序和资源生命周期
```

------
