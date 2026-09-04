# Unity计算着色器相关

> - 与计算机体系结构相关的对象需要关注几个上下文：
>
>   - **扩展上下文**：计算机的冯诺依曼体系结构导致了状态的储存和状态的演化是两个不同的系统，需要考虑IO
>     - IO上下文：我们的数据经常涉及到跨系统的IO，需要引入缓冲区
>       - 我们需要关注该系统的缓冲区
>     - 储存上下文：存在纵向的上下文，即储存的开销
>       - **状态记忆 - 往往需要子系统 - 为了缓解IO开销需要缓冲区**
>
>   - 目的性：所有的计算机概念和对象设计出来的
>     - 这个对象所要解决的问题
>   - 优化： 因为我们的对象需要解决的问题，需要考虑实际运用的成本等上下文
>     - 时间复杂度
>     - 空间复杂度
>     - 特定上下文下的优化目标
>
>   - 输入： 输入的数据
>   - 输出：输出的数据
>   - 状态记忆
>   - 生命周期
>   - 作用域

- 在这个领域中，我们需要关注的特殊上下文是： 
  - 缓冲区上下文：我们涉及到渲染管线不同子系统的信息传递和交流，涉及到跨系统的IO操作缓冲区是我们需要关注的对象
    - 会引入一个中间层对象储存我们的数据
  - 并行计算上下文：
    - 考虑线程和线程组的排布与索引
  - 

## 着色器与计算着色器

- 常规的shader分为顶点着色器和片元着色器
  - 着色器可以迅速迁移到GPU上面进行并行计算
  - 每一个着色器定义了顶点和片元输入当前场景的数据，根据自身的状态，按照一定的管线（一般要求是纯函数），对数据执行操作，并最终输出颜色属性
  - 顶点着色器和片元着色器最终输出是屏幕颜色
  - 计算着色器输入是GPU上的数据，输出是渲染的颜色
- 计算着色器输入是数据，输出是数据

## 数据储存

### 关系与结构

1. Shader：Shader表征了渲染管线的时候光栅化流程中GPU对数据的操作
   - 其状态参量为：当前场景光照、材质属性采样器等相关资源
   - 定义了计算的结构和管线
2. Material：Material是Shader的一个赋予了本征属性的实例，是具体的数据（本征量 + Shader的计算结构）
3. 

### 目的性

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

### 计算机中的数据分层

Unity 程序至少涉及两个主要存储域：

```
CPU 内存
    ↕ 上传 / 读回
GPU 显存
```

#### CPU 内存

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

#### GPU 显存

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

## Unity 中的主要数据存储对象

### 1. 普通 C# 数据

例如：

```
float deltaTime;
Vector3 mouthPosition;
Vector3 mouthDirection;
bool isBreathingFire;
```

它们存在于 CPU 内存中，适合保存少量控制信息。

C# 可以把它们传给 Shader：

```
computeShader.SetFloat("_DeltaTime", deltaTime);
computeShader.SetVector("_MouthPosition", mouthPosition);
computeShader.SetVector("_MouthDirection", mouthDirection);
```

GPU 侧声明：

```
float _DeltaTime;
float3 _MouthPosition;
float3 _MouthDirection;
```

这类数据通常通过常量缓冲区传入 GPU。

------

### 2. `Texture2D`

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

### 3. `RenderTexture`

`RenderTexture` 是 GPU 可写的动态纹理，适合保存计算结果和渲染中间结果。

常见用途：

- Compute Shader 输出；
- 流体速度场；
- 压力场；
- 温度、燃料、烟雾场；
- Camera 输出；
- 后处理结果；
- 二维和三维体积场。

创建可供 Compute Shader 写入的纹理：

```
RenderTexture texture =
    new RenderTexture(descriptor);

texture.enableRandomWrite = true;
texture.Create();
```

Compute Shader 中：

```
RWTexture2D<float2> _VelocityWrite;
```

绑定：

```
computeShader.SetTexture(
    kernel,
    "_VelocityWrite",
    velocityTexture
);
```

它代表的不是普通图片，而是一个离散数值场：

$ \mathbf u_{i,j} = \begin{bmatrix} u_{i,j}\\ v_{i,j} \end{bmatrix} $

例如：

```
RG 通道 → 二维速度
R 通道  → 压力
R 通道  → 温度
R 通道  → 烟雾密度
RGBA    → 调试颜色或多个联合标量
```

------

### 4. `GraphicsBuffer` / `ComputeBuffer`

Buffer 用于保存线性或结构化数据。

适合：

- 粒子数组；
- 网格顶点；
- 间接绘制参数；
- 稀疏活动单元；
- 任意自定义结构；
- 统计和归约结果。

C# 结构：

```
struct Particle
{
    public Vector3 position;
    public Vector3 velocity;
}
```

HLSL 对应：

```
struct Particle
{
    float3 position;
    float3 velocity;
};

RWStructuredBuffer<Particle> _Particles;
```

规则二维流体优先使用纹理；粒子、稀疏数据和不规则结构优先使用 Buffer。

------

### 5. Render Target

Render Target 是渲染管线当前要写入的目标。

常见目标包括：

```
Camera Color
Camera Depth
Shadow Map
中间 RenderTexture
```

片元 Shader 的输出：

```
float4 Frag(...) : SV_Target
{
    return color;
}
```

并不必然直接写入显示器，而是写入当前绑定的 Color Render Target。

因此更准确的说法是：

```
Vertex Shader：
    输出裁剪空间顶点和供光栅化插值的数据

Fragment Shader：
    输出当前片元对 Color/Depth Render Target 的贡献

最终 Render Target：
    经过 URP 后续 Pass 和显示系统，呈现在屏幕上
```

------

## 纹理的数据格式

纹理不仅有宽度和高度，还有数据格式。

例如：

| Unity `GraphicsFormat` | HLSL 含义  | 流体用途         |
| ---------------------- | ---------- | ---------------- |
| `R16_SFloat`           | `float`    | 温度、烟雾、燃料 |
| `R32_SFloat`           | `float`    | 压力、散度       |
| `R16G16_SFloat`        | `float2`   | 二维速度         |
| `R32G32_SFloat`        | `float2`   | 高精度二维速度   |
| `R16G16B16A16_SFloat`  | `float4`   | 联合场、HDR 颜色 |
| `R8_UNorm`             | 归一化标量 | 障碍物蒙版       |

格式决定：

- 每个单元有几个通道；
- 每个通道占用多少位；
- 是否为浮点数；
- 是否支持负数；
- 数值精度；
- 显存占用；
- 是否支持随机写入和过滤。

例如压力可能为负，因此不能使用只保存 \([0,1]\) 的无符号归一化格式。

------

## Shader

### Shader 的目的

Shader 定义一套 GPU 程序：

```
输入数据
    ↓
GPU 并行计算
    ↓
输出到渲染目标
```

普通渲染 Shader 通常包含：

```
Vertex Shader
    ↓
Rasterization
    ↓
Fragment Shader
```

Shader 负责定义：

- 参数接口；
- 顶点如何变换；
- 片元颜色如何计算；
- 使用哪些纹理和 Buffer；
- 渲染 Pass；
- 混合、深度、剔除等渲染状态；
- Shader Variant。

Shader 本身通常不保存某个物体的具体颜色和纹理。它更接近一份程序模板。

例如：

```
Shader "Learning/FireVolume"
{
    Properties
    {
        _SmokeTex("Smoke", 2D) = "black" {}
        _FireColor("Fire Color", Color) = (1, 0.2, 0, 1)
        _Intensity("Intensity", Float) = 1
    }
}
```

这里定义了材质可以提供哪些参数。

------

## Material

### Material 是什么

`Material` 是渲染 Shader 的参数和状态实例。

可以近似理解为：

```
Shader：
    定义“怎样渲染”

Material：
    定义“使用哪些具体参数渲染”
```

例如同一个火焰 Shader 可以对应多个 Material：

```
FireVolume.shader
 ├─ OrangeFire.mat
 │   ├─ _FireColor = 橙色
 │   └─ _Intensity = 5
 │
 └─ BlueFire.mat
     ├─ _FireColor = 蓝色
     └─ _Intensity = 8
```

两份 Material 使用同一个 Shader 程序，但参数不同。

------

### Material 的目的性

Material 解决的问题是：

> 同一个 Shader 程序怎样在不同物体、不同资源和不同视觉参数下复用。

如果没有 Material，就需要为每个颜色和纹理组合编写不同 Shader。Material 将“程序”和“参数”分离：

$ \text{最终渲染行为} = \text{Shader 程序} + \text{Material 参数} $

------

### Material 保存什么

Material 主要保存：

#### 1. Shader 引用

```
这个材质使用哪个 Shader
```

C#：

```
Material material;
Shader shader = material.shader;
```

#### 2. 标量和向量参数

例如：

```
_Intensity
_DensityScale
_SmokeAbsorption
_FireColor
```

C# 设置：

```
material.SetFloat("_Intensity", 5.0f);
material.SetColor("_FireColor", Color.red);
```

#### 3. 纹理和 Buffer 的绑定关系

例如：

```
_SmokeTex       → smokeTexture
_TemperatureTex → temperatureTexture
_FireGradient   → gradientTexture
```

C#：

```
material.SetTexture(
    "_SmokeTex",
    smokeTexture
);
```

这里 Material 通常保存的是 GPU 资源绑定关系，不是整张纹理数据的副本。

#### 4. Shader Keywords

例如：

```
USE_SMOKE
USE_NOISE
USE_SOFT_DEPTH
```

关键字可能选择不同的 Shader Variant。

#### 5. 渲染状态或控制渲染状态的参数

例如：

```
透明或不透明
混合模式
是否写入深度
剔除模式
渲染队列
```

------

### Material 不保存什么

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

### Material 的输入和输出

#### 输入

Material 的输入包括：

- Shader；
- 标量；
- 向量；
- 颜色；
- 矩阵；
- Texture；
- Buffer；
- Keywords；
- 渲染状态。

#### 输出

Material 本身不直接产生颜色。

它参与构造一次 Draw Call：

```
Mesh
+ Transform
+ Material
+ Camera
+ Lighting
+ Shader Pass
        ↓
Draw Call
        ↓
GPU 执行 Shader
        ↓
写入 Render Target
```

因此 Material 更接近“绘制配置实例”，而不是执行器。

------

### Material 的状态记忆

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

### Material 的生命周期

#### 材质资产

在 Project 中创建的 `.mat`：

```
FireVolume.mat
```

由 Unity 资产系统管理。

它可以被多个 Renderer 共享。

#### 运行时材质实例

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

### `sharedMaterial` 与 `material`

#### `sharedMaterial`

```
renderer.sharedMaterial
```

返回共享材质。

修改它会影响所有使用同一材质的 Renderer：

```
Renderer A ─┐
Renderer B ─┼→ Shared Material
Renderer C ─┘
```

#### `material`

```
renderer.material
```

Unity 通常会为该 Renderer 创建一份材质实例，使修改不影响其他对象。

优点：

- 可以独立修改。

缺点：

- 会增加材质实例；
- 可能破坏批处理；
- 需要注意生命周期。

------

## MaterialPropertyBlock

### 目的性

如果多个对象共享一个 Material，但每个对象只有少量参数不同，不一定要创建多个材质实例。

可以使用 `MaterialPropertyBlock`：

```
MaterialPropertyBlock propertyBlock =
    new MaterialPropertyBlock();

renderer.GetPropertyBlock(propertyBlock);

propertyBlock.SetFloat(
    "_Intensity",
    intensity
);

propertyBlock.SetTexture(
    "_SmokeTex",
    smokeTexture
);

renderer.SetPropertyBlock(propertyBlock);
```

关系为：

```
共享 Material
    +
单个 Renderer 的 PropertyBlock 覆盖
    =
本次 Draw Call 使用的最终参数
```

例如：

```
Dragon A:
    _SmokeTex = SmokeA

Dragon B:
    _SmokeTex = SmokeB
```

------

### MaterialPropertyBlock 的状态和作用域

它的作用域通常是单个 Renderer，或者 Renderer 的某个材质槽。

它适合：

- 单个对象的颜色；
- 单个对象的强度；
- 每条龙各自的模拟纹理；
- 少量对象差异参数。

它不适合：

- 保存完整流体场；
- 代替 RenderTexture；
- 在大量对象中无条件保证最佳批处理性能。

------

## Material 和 Compute Shader 的关系

Compute Shader 不通过 Material 调度。

这是两个不同的参数绑定系统：

```
ComputeShader.SetFloat/SetTexture
    → 设置计算 kernel 的资源

Material.SetFloat/SetTexture
    → 设置渲染 Shader 的资源
```

例如同一个烟雾纹理：

```
computeShader.SetTexture(
    updateSmokeKernel,
    "_SmokeWrite",
    smokeTexture
);

material.SetTexture(
    "_SmokeTex",
    smokeTexture
);
```

Compute Shader：

```
RWTexture2D<float> _SmokeWrite;
```

渲染 Shader：

```
TEXTURE2D(_SmokeTex);
SAMPLER(sampler_SmokeTex);
```

两边的变量名可以不同，因为 C# 分别完成绑定。

真正建立联系的是同一个 `RenderTexture` 对象：

```
Compute Shader
    ↓ 写入 _SmokeWrite
RenderTexture smokeTexture
    ↓ 绑定到 _SmokeTex
Rendering Shader
```

------

## 数据传递的中间层

不同类型的数据使用不同中间层。

### 1. Constant Buffer

用于小型数值：

```
float
Vector
Color
Matrix
```

例如：

```
CBUFFER_START(UnityPerMaterial)
    float4 _FireColor;
    float _Intensity;
    float _SmokeAbsorption;
CBUFFER_END
```

数据流：

```
C# / Material 数值
       ↓
Constant Buffer
       ↓
GPU Shader
```

------

### 2. Texture Resource Binding

用于纹理资源：

```
Texture2D
RenderTexture
Texture3D
```

数据流：

```
Material.SetTexture
       ↓
GPU 资源描述符/绑定槽
       ↓
Shader Texture 参数
```

传递的是资源关联，而不是把完整纹理复制到 Material。

------

### 3. Buffer Resource Binding

用于结构化数据：

```
GraphicsBuffer
ComputeBuffer
Vertex Buffer
Index Buffer
```

数据流：

```
C# Buffer
   ↓ SetBuffer
GPU Buffer 绑定
   ↓
StructuredBuffer / RWStructuredBuffer
```

------

### 4. Command Buffer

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

## 流体项目中的数据设计

你的二维火焰流体可以采用：

| 状态     | 存储对象                       | 格式         |
| -------- | ------------------------------ | ------------ |
| 速度     | `RenderTexture`                | `RG32F`      |
| 压力     | 两张 `RenderTexture`           | `R32F`       |
| 散度     | `RenderTexture`                | `R32F`       |
| 温度     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 燃料     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 烟雾     | 两张 `RenderTexture`           | `R16F/R32F`  |
| 障碍物   | `Texture2D` 或 `RenderTexture` | `R8`         |
| 火焰渐变 | `Texture2D`                    | RGBA         |
| 美术参数 | `Material`                     | float/color  |
| 龙嘴输入 | C# → Compute 常量              | vector/float |



