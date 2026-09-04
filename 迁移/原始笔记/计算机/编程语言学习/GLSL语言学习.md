# GLSL语言学习

## Shader底层硬件运作机制与OpenGL状态机

### 关于Shader和图形渲染硬件层面的四个模型

**客户端 - 服务端模型**：OpenGL 是一个「CPU 客户端 - GPU 服务端」的异步架构。在 CPU 上写的所有`gl*`函数，都只是给 GPU「发命令」，**不是立即执行**；CPU 和 GPU 是两个完全独立的处理器，并行运行。

**内存隔离**：CPU 有系统内存（RAM），GPU 有专属显存（VRAM），两者通过 PCIe 总线通信，GPU 不能直接访问 CPU 的系统内存，所有数据必须显式传输到显存才能被 GPU 快速访问。

**驱动是核心翻译官**：OpenGL 只是一套 API 标准，真正的实现是显卡厂商的驱动（NVIDIA/AMD/Intel）。调用的所有 OpenGL 函数，最终都会进入驱动，由驱动把高级 API 翻译成 GPU 能理解的硬件指令，同时负责显存管理、GPU 任务调度。

**GPU 的 SIMT 并行架构**：GPU 的核心优势是「单指令多线程」，上千个轻量级线程同时执行同一段代码（比如着色器），只是输入数据不同。顶点着色器每个顶点对应一个线程，片段着色器每个像素对应一个线程，这是 GPU 渲染效率的核心。

### 着色器的编译与链接

`glCreateShader`→`glShaderSource`→`glCompileShader`→`glCreateProgram`→`glAttachShader`→`glLinkProgram`→`glUseProgram`

- GLSL 的编译**完全是驱动在 CPU 端完成的**，GPU 不负责编译 GLSL，它只能执行自己专属的 ISA（比如 NVIDIA 的 PTX、AMD 的 RDNA ISA）。

#### `glCreateShader`：创建着色器对象

```cpp
unsigned int vertexShader = glCreateShader(GL_VERTEX_SHADER);
```

  - **CPU / 驱动层**：驱动在系统内存中创建一个着色器管理对象，记录着色器类型（顶点 / 片段 / 计算）、源码指针、编译状态、编译后的中间代码，**完全不涉及 GPU 操作**，只是驱动的 CPU 端资源管理。
  - **本质**：相当于在 C++ 里创建了一个源码文件的容器，还没有做任何编译。

#### glShaderSource：传入 GLSL 源码

- **CPU / 驱动层**：驱动把`const char*`字符串源码，完整拷贝到驱动管理的系统内存中，和之前创建的着色器对象绑定，**依然没有 GPU 操作**。
- **注意**：这里传入的源码，驱动会完整保留，用于后续编译报错时的日志输出（就是`glGetShaderInfoLog`拿到的错误信息）。

```cpp
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
```

#### `glCompileShader`：编译着色器

这是核心步骤，驱动的编译器完整执行类 C++ 的编译流程，分为 4 个阶段：

1. **前端处理**：词法分析、语法分析、语义分析，检查 GLSL 语法错误（比如类型不匹配、未定义变量、location 重复、输入输出不匹配），有错误直接记录到日志，编译终止。
2. **IR 生成**：把合法的 GLSL 代码转换成中间表示（IR，比如 SPIR-V），和硬件无关的中间代码，方便跨平台兼容。
3. **硬件相关优化**：驱动的后端编译器做海量优化，包括死代码消除（未使用的变量 / 函数直接删掉）、常量折叠、循环展开、指令重排、精度优化，甚至会提前计算可复用的数学表达式，这也是不同显卡驱动渲染性能差异的核心原因。
4. **机器码生成**：把优化后的 IR，翻译成对应 GPU 的 ISA 机器码，存在着色器对象的系统内存中，**依然没有传到 GPU**。

#### `glLinkProgram`：链接着色器程序

顶点 / 片段着色器是两个独立的编译单元，链接的本质是「把多个编译单元合并成一个完整的 GPU 可执行程序」，类似 C++ 的链接过程。

- 驱动层核心操作
  1. **接口匹配检查**：验证顶点着色器的`out`输出变量，和片段着色器的`in`输入变量，在类型、location、数量上完全匹配，不匹配直接链接失败。
  2. 资源地址分配
     - 给所有`uniform`变量分配唯一的位置索引（就是`glGetUniformLocation`拿到的 int 值），记录每个 uniform 的类型、大小、在 uniform 缓冲区中的偏移地址。
     - 绑定顶点属性`layout(location=0)`的索引，和后续 VAO 的顶点属性指针做映射。
     - 给纹理采样器`sampler2D`分配纹理单元索引。
  3. **机器码合并与重定位**：把多个着色器的机器码合并，处理函数调用、资源绑定的地址重定位，生成一个完整的、GPU 可执行的程序二进制文件，存在程序对象的系统内存中。
- **实用技巧**：链接完成后，可以用`glGetProgramBinary`导出这个二进制文件，下次启动直接用`glProgramBinary`加载，跳过编译链接步骤，这就是游戏里常用的「着色器预编译」，避免启动卡顿。

```cpp
    unsigned int shaderProgram = glCreateProgram();
    glAttachShader(shaderProgram, vertexShader);
    glAttachShader(shaderProgram, fragmentShader);
    glLinkProgram(shaderProgram);

    // 删除着色器对象（链接后不需要了）
    glDeleteShader(vertexShader);
    glDeleteShader(fragmentShader);
```

#### `glUseProgram`：绑定着色器程序

这个函数应用于核心的while循环里面，实现逐帧绘制

这是这个阶段**第一次真正和 GPU 交互**：

- **CPU / 驱动层**：更新 OpenGL 上下文的当前状态，标记「接下来的绘制都使用这个着色器程序」；同时驱动把链接好的 GPU 程序二进制文件，通过 PCIe 总线，**DMA 传输到 GPU 的显存中**，加载到 GPU 的指令缓存（Instruction Cache）里，让 GPU 的着色器核心可以直接读取执行。
- **性能点**：频繁调用`glUseProgram`会导致 GPU 指令缓存刷新，造成性能损耗，这也是渲染优化中「合批」的核心原因之一 —— 尽量减少着色器切换。```

```cpp
glUseProgram(shaderProgram);
```

### 顶点的传输与VAO/VBO 底层逻辑

`glGenBuffers`→`glBindBuffer`→`glBufferData`→`glGenVertexArrays`→`glBindVertexArray`→`glVertexAttribPointer`

**VAO 不存储顶点数据**，顶点数据只存在 VBO 里，并且最终会传到 GPU 显存中。VAO 的本质是「顶点属性的状态描述符集合」，只记录「GPU 该怎么从 VBO 里读取数据」

#### `glGenBuffers`+`glBindBuffer`：创建并绑定 VBO

- **CPU / 驱动层**：`glGenBuffers`在系统内存中创建一个缓冲管理对象，记录缓冲类型、大小、显存地址、使用标记；`glBindBuffer`更新 OpenGL 上下文的状态，把当前`GL_ARRAY_BUFFER`目标绑定到这个 VBO，后续的操作都针对这个 VBO 生效，**无 GPU 操作**。

```cpp
    // 创建 VAO（顶点数组对象）和 VBO（顶点缓冲对象）
    unsigned int VBO, VAO;
    glGenVertexArrays(1, &VAO);
    glGenBuffers(1, &VBO);

	 // 绑定 VAO（后续操作都记录在 VAO 中）
    glBindVertexArray(VAO);

	 // 绑定 VBO 并上传顶点数据
    glBindBuffer(GL_ARRAY_BUFFER, VBO);
```

#### `glBufferData`：上传顶点数据到 GPU 显存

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

#### VBO（顶点缓冲对象）的本质与`glBufferData`

- 首先为了减少CPU数据总线频繁地与GPU的PCIe总线进行沟通产生开销，我们会将顶点数组批次加入GPU显存上的缓冲区
- **VBO 就是 GPU 显存里的一块 “连续货架”**，专门用来放顶点数据（位置、颜色、纹理坐标等）。

```CPP
// 1. 你在CPU家里准备的“货物”：顶点数据
float vertices[] = {
    -0.5f, -0.5f, 0.0f, // 位置1
     0.5f, -0.5f, 0.0f, // 位置2
     0.0f,  0.5f, 0.0f  // 位置3
};

// 2. glGenBuffers：在GPU仓库里“租一个空货架”，给它一个编号（VBO ID）
unsigned int VBO;
glGenBuffers(1, &VBO);  //1指的是这里的

// 3. glBindBuffer：“指定接下来要操作的是这个货架”
glGenBuffers(GL_ARRAY_BUFFER, VBO); 

// 4. glBufferData：核心！把CPU家里的货物，一次性运到GPU的货架上
glBufferData(
    GL_ARRAY_BUFFER,    // 操作目标：刚才绑定的货架
    sizeof(vertices),   // 货物有多大（字节数）
    vertices,           // 货物在CPU家里的地址
    GL_STATIC_DRAW      // “使用说明”：货物放这几乎不动，画很多次（驱动会把它放到最快的仓库区域）
);
```

![72d9f549da6eb217727eff3507a59653](GLSL语言学习.assets/72d9f549da6eb217727eff3507a59653.png)

- openGL的设计范式是状态机模式（行为设计范式），将状态与数据解耦合

- 我们需要用`glGenBuffers`创建VBO对象，并使用`glGenBuffers`将其与OpenGL状态机绑定，告诉接下来的数据填入哪个插槽，以及要填入的数据类型



#### VAO（顶点属性数组对象） 的本质与`glVertexAttribPointer`

- VAO 到底存了什么？**它是一个状态集合，每个顶点属性对应一组完整的读取规则**，包括：
  1. 该属性绑定的 VBO ID（数据来源）
  2. 数据分量数（比如 3 对应`vec3`）、数据类型（`GL_FLOAT`）
  3. 步长（stride，相邻两个顶点的字节偏移）
  4. 该属性在顶点数据中的起始偏移量
  5. 是否归一化、是否启用
  6. 当前绑定的 EBO（索引缓冲）ID
- **`glVertexAttribPointer`+`glEnableVertexAttribArray`的底层**：驱动把传入的参数，完整记录到当前绑定的 VAO 对象中，**完全是 CPU 端的状态更新，无 GPU 操作**。
- **为什么要有 VAO？** 没有 VAO 的话，每次绘制前都要调用 N 次`glVertexAttribPointer`来设置顶点属性，每次调用都会产生 CPU→GPU 的命令开销；VAO 把所有状态一次性存好，后续只要绑定 VAO，所有顶点属性状态就一次性加载完成，极大减少了 CPU 的命令开销。

```cpp
// 1. glGenVertexArrays：打印一张“空白的取货说明书”，给它一个编号（VAO ID）
unsigned int VAO;
glGenVertexArrays(1, &VAO); 

// 2. glBindVertexArray：“接下来我要填写这张说明书，并且后续绘制都用它”
glBindVertexArray(VAO); 

// 3. glVertexAttribPointer：核心！在说明书上写清楚「怎么取货」
glVertexAttribPointer(
    0,                  // 属性编号：对应顶点着色器里的 layout(location=0)
    3,                  // 每个属性有几个分量：这里是3（x,y,z）
    GL_FLOAT,           // 分量类型：float
    GL_FALSE,           // 是否归一化：不用（如果是颜色0-255转0-1才用）
    3 * sizeof(float),  // 步长：下一个顶点的“位置”，隔多少字节（这里每个顶点只有位置，3个float）
    (void*)0            // 偏移：这个属性在顶点里从第几个字节开始（位置从0开始）
);


glEnableVertexAttribArray(0); 
```

- VAO本质是解释了GPU如何读取和理解数据，这里实现了数据（二进制数的状态空间）和范畴的解耦
- 同时我们也使用状态机范畴去理解和建模对于顶点属性对象，同样绑定和解绑

![b3cb072a556744e1e2a80b66eaa2adc8](GLSL语言学习.assets/b3cb072a556744e1e2a80b66eaa2adc8.png)

- VAO是一个数组对象，我们可以使用`Glint`创建这个对象的引用
- 可以绑定对应的VAO







### Draw Call 的完整执行链路

#### 1. CPU 端：驱动处理 Draw Call 命令

- 驱动首先做合法性校验：当前 OpenGL 上下文是否绑定了有效的 VAO、着色器程序？启用的顶点属性是否有对应的 VBO 绑定？校验失败会直接生成 GL 错误。
- 驱动把这个 Draw Call，翻译成 GPU 能理解的硬件指令包，添加到驱动的图形命令队列中，CPU 继续执行后续代码。
- 驱动会做「批处理」：不会每个 Draw Call 都提交一次命令，而是攒一批命令，等到队列满了、或者你调用`glFlush`/`glfwSwapBuffers`时，再一次性把整个命令包通过 PCIe 总线提交给 GPU。

#### 2. GPU 端：命令处理器接收与分发

GPU 的**命令处理器（Command Processor，CP）** 是 GPU 的前端核心，它接收到 CPU 发来的命令包，解析后，把任务分发给 GPU 对应的硬件单元，首先是**顶点获取单元（Vertex Fetch Unit）**。

#### 3. 顶点获取与顶点着色器并行执行

1. **顶点获取**：顶点获取单元根据 VAO 里的状态描述，从 GPU 显存的 VBO 中，读取对应的顶点数据，批量发送给 GPU 的流式多处理器（SM，NVIDIA 叫法，AMD 叫计算单元 CU）—— 也就是 GPU 的着色器核心。
2. 顶点着色器并行执行：GPU 会为每个顶点启动一个独立的线程，每个线程完整执行一次你写的顶点着色器代码，完全并行。比如你画 3 个顶点，GPU 就启动 3 个线程；画 1 万个顶点，就启动 1 万个线程，这就是 GPU 的 SIMT 架构的威力。
   - 每个线程读取输入的顶点属性（比如`aPos`），执行矩阵变换、光照计算等逻辑，输出`gl_Position`（裁剪空间坐标）和其他`out`变量。
   - 执行完成后，输出结果被送到图元装配单元。

#### 4. 图元装配与光栅化（固定功能硬件单元）

这部分是 GPU 的固定功能单元，不可用 GLSL 编程，只能通过 OpenGL API 配置参数：

1. **图元装配**：把顶点着色器输出的顶点，组装成对应的图元（三角形），做透视除法（把裁剪空间坐标转换为 NDC 坐标）、视口变换（把 NDC 坐标转换为屏幕像素坐标），同时做视锥裁剪，丢弃屏幕外的图元。
2. **光栅化**：把矢量的三角形图元，转换成离散的「片段（Fragment，候选像素）」，计算每个片段在三角形内的重心坐标，对顶点着色器输出的变量（比如法线、纹理坐标）做**线性插值**，得到每个片段的输入属性，发送给 SM 执行片段着色器。

#### 5. 片段着色器并行执行

这是 GPU 最耗时的阶段，也是并行规模最大的阶段：

- GPU 会为**光栅化生成的每个片段，启动一个独立的线程**，并行执行片段着色器代码。比如你的三角形覆盖了 1000 个像素，GPU 就会启动 1000 个线程，同时执行同一段片段着色器代码，只是输入的插值数据不同。
- 每个线程执行你写的颜色计算、纹理采样、光照计算等逻辑，输出`FragColor`（最终颜色）和可选的`gl_FragDepth`（深度值），发送给逐片段操作单元。

#### 6. 逐片段测试与帧缓冲写入（固定功能单元）

对片段着色器的输出做最终校验，只有通过所有测试的片段，才能写入帧缓冲：

1. 像素所有权测试、裁剪测试：丢弃不属于当前窗口、不在裁剪矩形内的片段。
2. 模板测试、深度测试：和模板缓冲、深度缓冲中的值对比，不通过的片段直接丢弃。
3. 混合：开启 Blending 的话，把片段颜色和帧缓冲中已有的颜色做混合计算。
4. 最终写入：把通过所有测试的颜色值，写入 GPU 显存中的**帧缓冲颜色附件**，深度值写入深度缓冲。

#### 7. 交换缓冲与屏幕呈现

当你调用`glfwSwapBuffers`时，驱动会强制提交所有 pending 的命令，等待 GPU 完成当前帧的所有渲染，然后把渲染好的「后缓冲」，和当前屏幕显示的「前缓冲」做交换（双缓冲技术，避免画面撕裂）。

- 最终，GPU 的显示控制器（Display Controller）会从帧缓冲中读取像素数据，通过视频接口发送到显示器，完成一帧的完整渲染。



## GLSL学习

### GLSL 核心数据类型

GLSL 是为 “图形计算” 设计的，所以它的原生类型非常适合处理坐标、颜色、矩阵。

#### 基本类型

- `bool`：布尔值（`true`/`false`）
- `int`：整数
- `float`：浮点数（**最常用**，GLSL 默认精度用 `float`）

#### 向量类型

GLSL 用 `vecn` 表示 n 维浮点数向量，`ivecn` 表示整数向量，`bvecn` 表示布尔向量。

**常用场景**：

- `vec2`：纹理坐标 (u, v)
- `vec3`：位置 (x, y, z)、颜色 (r, g, b)
- `vec4`：齐次坐标 (x, y, z, w)、带透明度的颜色 (r, g, b, a)

##### 向量的构造与访问

```glsl
// 构造
vec3 position = vec3(1.0, 2.0, 3.0);
vec4 color = vec4(position, 1.0); // 用 vec3 拼 vec4

// 访问（支持 .x/.y/.z/.w 或 .r/.g/.b/.a 或 .s/.t/.p/.q）
float x = position.x;
float red = color.r;
vec2 xy = position.xy; // 支持“混合”访问（swizzling）
vec3 yzx = position.yzx; // 甚至可以打乱顺序！
```

#### 矩阵类型

GLSL 用 `matnxm` 表示 n 列 m 行的矩阵（**注意：列优先！**），图形学中最常用 `mat4`（4x4 变换矩阵）

```glsl
mat4 model = mat4(1.0); // 单位矩阵（对角线为1）
vec4 transformedPos = model * vec4(position, 1.0); // 矩阵 × 向量
```

#### 采样器类型

- `sampler2D`：2D 纹理采样器
- `samplerCube`：立方体纹理采样器

### 常用内置函数

这些函数都是**逐元素**或**按向量 / 矩阵规则**计算的，效率极高：

#### 向量操作

```glsl
vec3 a = vec3(1.0, 2.0, 3.0);
vec3 b = vec3(4.0, 5.0, 6.0);

float len = length(a); // 向量长度
vec3 norm = normalize(a); // 单位化向量
float dotProd = dot(a, b); // 点积
vec3 crossProd = cross(a, b); // 叉积（仅 vec3）
vec3 mixed = mix(a, b, 0.5); // 线性插值：a*(1-t) + b*t
```

#### 数学函数

```glsl
float x = 0.5;
float y = sin(x); // 正弦（还有 cos, tan, asin, acos）
float z = pow(x, 2.0); // 幂次
float w = clamp(x, 0.0, 1.0); // 限制在 [min, max] 范围内
float absVal = abs(-1.0); // 绝对值
```

### 控制流与自定义函数

GLSL 的控制流和 C++ 几乎一样，但要注意：**GPU 是并行计算的，复杂的 if-else 或循环可能影响性能**（初期不用太担心，先写对）。

#### 控制流示例

```glsl
// if-else
float intensity = 0.8;
vec3 color;
if (intensity > 0.5) {
    color = vec3(1.0, 0.0, 0.0);
} else {
    color = vec3(0.0, 0.0, 1.0);
}

// for 循环（注意：循环次数最好是“常量”，否则 GPU 可能无法优化）
for (int i = 0; i < 10; i++) {
    // 做一些重复计算
}
```

#### 自定义函数

GLSL 支持自定义函数，方便代码复用（比如后面写光照计算时）：

```glsl
// 函数声明（必须在使用前）
vec3 calculateLight(vec3 normal, vec3 lightDir);

void main() {
    vec3 normal = vec3(0.0, 1.0, 0.0);
    vec3 lightDir = normalize(vec3(1.0, 1.0, 0.0));
    vec3 finalColor = calculateLight(normal, lightDir);
    FragColor = vec4(finalColor, 1.0);
}

// 函数定义
vec3 calculateLight(vec3 normal, vec3 lightDir) {
    float diff = max(dot(normal, lightDir), 0.0); // 漫反射计算
    return diff * vec3(1.0, 1.0, 1.0);
}
```

### Uniform 变量

这是本章**最实用的部分**！

我们在第一章写的着色器是 “写死” 的（比如三角形颜色固定），如果想让三角形**动起来**或**变色**，需要用 `uniform` 变量 —— 它是 CPU 传给 GPU 的 “全局变量”，所有顶点 / 片段共享。

#### 在 GLSL 中声明 Uniform

在顶点或片段着色器中添加 `uniform` 关键字：

```glsl
// 顶点着色器
#version 330 core
layout (location = 0) in vec3 aPos;
uniform mat4 transform; // 新增：变换矩阵（CPU 传来的）
void main() {
    gl_Position = transform * vec4(aPos, 1.0); // 用矩阵变换顶点！
}

// 片段着色器
#version 330 core
out vec4 FragColor;
uniform vec3 ourColor; // 新增：颜色（CPU 传来的）
void main() {
    FragColor = vec4(ourColor, 1.0);
}
```

####  在 C++ 中设置 Uniform

在渲染循环中添加 Uniform 的设置：

```cpp
// 1. 先获取 Uniform 的位置（在着色器链接后、渲染循环前）
int transformLoc = glGetUniformLocation(shaderProgram, "transform");
int colorLoc = glGetUniformLocation(shaderProgram, "ourColor");

// 渲染循环中
while (!glfwWindowShouldClose(window)) {
    processInput(window);
    glClear(GL_COLOR_BUFFER_BIT);

    glUseProgram(shaderProgram);

    // --- 设置 Uniform：颜色 ---
    float time = glfwGetTime(); // 获取运行时间
    float green = sin(time) / 2.0f + 0.5f; // 让绿色在 [0,1] 之间波动
    glUniform3f(colorLoc, 1.0f, green, 0.0f); // 传 vec3 给 ourColor

    // --- 设置 Uniform：变换矩阵（让三角形旋转！）---
    glm::mat4 trans = glm::mat4(1.0f); // 用 glm 库
    trans = glm::rotate(trans, time, glm::vec3(0.0, 0.0, 1.0)); // 绕 Z 轴旋转
    glUniformMatrix4fv(transformLoc, 1, GL_FALSE, glm::value_ptr(trans)); // 传 mat4

    glBindVertexArray(VAO);
    glDrawArrays(GL_TRIANGLES, 0, 3);

    glfwSwapBuffers(window);
    glfwPollEvents();
}
```



### 纹理坐标与色彩空间

#### 纹理的本质

- **技术本质**：纹理是 GPU 显存里的一块**2D 像素数组**（或者 1D/3D），每个像素存储颜色值（RGBA）

- **纹理坐标**：为了知道 “贴画的哪个部分贴在模型的哪个顶点上”，我们需要给每个顶点指定一个**纹理坐标 (s, t)**（也叫 UV 坐标），范围通常是 `[0, 1]`

- 纹理本质是对一些信息的储存，我们可以根据这些储存的信息建立起对各种光线反射过程的映射

#### 纹理的传递

我们需要用头文件库`stb_image.h`实现对纹理的映射

```c
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"
```

1. 准备带纹理坐标的顶点数据

```cpp
// 顶点数据：位置(x,y,z) + 纹理坐标(s,t)
float vertices[] = {
    // 位置              // 纹理坐标
    -0.5f, -0.5f, 0.0f,  0.0f, 0.0f, // 左下角 -> 贴画的(0,0)
     0.5f, -0.5f, 0.0f,  1.0f, 0.0f, // 右下角 -> 贴画的(1,0)
     0.0f,  0.5f, 0.0f,  0.5f, 1.0f  // 顶部   -> 贴画的(0.5,1)
};
```

2. 修改 VAO 的顶点属性配置，添加纹理坐标的读取规则：

```cpp
// 绑定VAO/VBO（和之前一样）
glBindVertexArray(VAO);
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

// 1. 配置位置属性（location=0）
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 5 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// 2. 【新增】配置纹理坐标属性（location=1）
glVertexAttribPointer(1, 2, GL_FLOAT, GL_FALSE, 5 * sizeof(float), (void*)(3 * sizeof(float)));
glEnableVertexAttribArray(1);
```

- 这里主要修改OpenGL状态机的顶点缓冲数组VAO的内存对齐和属性大小

3. 用 stb_image 加载图片

```cpp
// 1. 翻转Y轴（图片的原点通常在左上角，OpenGL的纹理原点在左下角，不翻转会倒过来）
stbi_set_flip_vertically_on_load(true);

// 2. 加载图片
int width, height, nrChannels;
unsigned char* data = stbi_load("your_texture.jpg", &width, &height, &nrChannels, 0);
// 注意：把 "your_texture.jpg" 换成你实际的图片路径（比如放在项目根目录下）

if (!data) {
    std::cout << "Failed to load texture" << std::endl;
    return -1;
}
```

4. 将纹理对象向着GPU传输

```cpp
// 1. 创建纹理对象（类似VBO/VAO，先申请ID）
unsigned int texture;
glGenTextures(1, &texture);

// 2. 绑定纹理对象（告诉OpenGL，接下来操作的是这个纹理）
glBindTexture(GL_TEXTURE_2D, texture);

// 3. 【重要】设置纹理参数（环绕方式、过滤方式）
// 环绕方式：纹理坐标超出[0,1]时怎么办？
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT); // S轴重复
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT); // T轴重复
// 过滤方式：纹理被放大/缩小时，怎么插值？
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR); // 缩小时线性过滤
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR); // 放大时线性过滤

// 4. 【核心】上传图片数据到GPU！
glTexImage2D(
    GL_TEXTURE_2D,    // 纹理目标：2D纹理
    0,                 // 多级渐远纹理级别（0是基础级别）
    GL_RGB,            // 纹理在GPU里的存储格式（如果图片有透明通道用GL_RGBA）
    width, height,     // 纹理的宽高
    0,                 // 历史遗留参数，必须填0
    GL_RGB,            // 源图片的格式（jpg是GL_RGB，png是GL_RGBA）
    GL_UNSIGNED_BYTE,  // 源图片的数据类型：unsigned char
    data               // 源图片的数据指针（CPU内存里的data）
);

// 5. 【可选】生成多级渐远纹理（Mipmap）
glGenerateMipmap(GL_TEXTURE_2D);

// 6. 释放CPU内存的图片数据（已经传到GPU了，CPU里的没用了）
stbi_image_free(data);
```

**纹理环绕 (`GL_TEXTURE_WRAP_S/T`)**：

- `GL_REPEAT`：重复贴画（比如贴瓷砖）。
- `GL_CLAMP_TO_EDGE`：超出部分用边缘像素拉伸。

**纹理过滤 (`GL_TEXTURE_MIN/MAG_FILTER`)**：

- `GL_NEAREST`：最近邻过滤（像素风，马赛克）。
- `GL_LINEAR`：线性过滤（平滑，模糊）。

5. 在顶点着色器和片段着色器接受纹理坐标

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec2 aTexCoord; // 新增：接收纹理坐标

out vec2 TexCoord; // 新增：把纹理坐标传给片段着色器（会自动插值）

void main() {
    gl_Position = vec4(aPos, 1.0);
    TexCoord = aTexCoord; // 直接传递纹理坐标
}
```

```glsl
#version 330 core
out vec4 FragColor;

in vec2 TexCoord; // 接收顶点着色器传来的插值后的纹理坐标

uniform sampler2D ourTexture; // 新增：纹理采样器（Uniform）

void main() {
    // 【核心】用 texture() 函数采样纹理
    FragColor = texture(ourTexture, TexCoord);
}
```

6. 在渲染循环中绑定纹理并传递采样器

```cpp
// 渲染循环中
while (!glfwWindowShouldClose(window)) {
    processInput(window);
    glClear(GL_COLOR_BUFFER_BIT);

    glUseProgram(shaderProgram);

    // 【新增】1. 绑定纹理（告诉OpenGL，接下来用这个纹理）
    glBindTexture(GL_TEXTURE_2D, texture);

    // 【新增】2. 设置纹理采样器的Uniform（把纹理单元0传给着色器）
    glUniform1i(glGetUniformLocation(shaderProgram, "ourTexture"), 0);

    glBindVertexArray(VAO);
    glDrawArrays(GL_TRIANGLES, 0, 3);

    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

### MVP变换

- MVP矩阵：模型-视图-投影矩阵

<table><thead><tr><th>矩阵</th><th>作用</th><th>变换空间</th></tr></thead><tbody><tr><td><strong>Model（模型矩阵）</strong></td><td>把物体从 “局部空间”（物体自己的坐标系）变换到 “世界空间”（整个场景的坐标系）</td><td>局部 → 世界</td></tr><tr><td><strong>View（视图矩阵）</strong></td><td>把世界空间变换到 “观察空间”（以相机为原点的坐标系）</td><td>世界 → 观察</td></tr><tr><td><strong>Projection（投影矩阵）</strong></td><td>把观察空间变换到 “裁剪空间”（并最终映射到屏幕），实现透视或正交效果</td><td>观察 → 裁剪</td></tr></tbody></table>

1. 在顶点着色器中增加`uniform`变量

```glsl
uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;

void main() {
    // 【核心】应用MVP变换：注意顺序是 P * V * M * 顶点
    gl_Position = projection * view * model * vec4(aPos, 1.0);
    TexCoord = aTexCoord;
}
```

2. 开启OpenGL内置的`z-buffer`算法

```cpp
glEnable(GL_DEPTH_TEST);
```

- 同时需要再渲染循环中清除深度缓冲

```cpp
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT); // 【新增】同时清除颜色和深度缓冲
```

3. 生成MVP矩阵

- 模型变换：

```cpp
model = glm::rotate(model, (float)glfwGetTime() * glm::radians(50.0f), glm::vec3(0.5f, 1.0f, 0.0f));
```

- 视图变换

```cpp
    glm::mat4 view = glm::mat4(1.0f);
    // glm::lookAt(相机位置, 观察目标点, 上向量)
    view = glm::lookAt(
        glm::vec3(0.0f, 0.0f, 3.0f), // 相机在(0,0,3)，往Z轴负方向看
        glm::vec3(0.0f, 0.0f, 0.0f), // 观察目标点在原点
        glm::vec3(0.0f, 1.0f, 0.0f)  // 上向量是Y轴正方向
    );
```

- 投影变换

```cpp
    glm::mat4 projection = glm::mat4(1.0f);
    // glm::perspective(视场角(FOV), 宽高比, 近平面, 远平面)
    projection = glm::perspective(
        glm::radians(45.0f),           // 视场角45度（人眼视角）
        800.0f / 600.0f,               // 窗口宽高比
        0.1f,                           // 近平面（距离相机0.1）
        100.0f                          // 远平面（距离相机100）
    );
```

- 实际上OpenGL帮我们整了很多库函数，我们就可以不用关注这些细节了

### Phong局部光照模型

- 作为经典的光栅化成像的模型，Phong模型这样子表征最终成像颜色

```最终颜色=环境光(Ambient)+漫反射(Diffuse)+高光反射(Specular)```

#### 顶点法线的储存

- 对于正方体来说，我们可以根据其面的法线来定义顶点的法线

- `位置(x,y,z) → 纹理坐标(s,t) → 法线(nx,ny,nz)`（共 8 个 float / 顶点）

- 带法线的立方体顶点数据

```cpp
// 立方体顶点：位置(3) + 纹理坐标(2) + 法线(3)
float vertices[] = {
    // 背面 (Z负方向)
    -0.5f, -0.5f, -0.5f,  0.0f, 0.0f,  0.0f,  0.0f, -1.0f,
     0.5f, -0.5f, -0.5f,  1.0f, 0.0f,  0.0f,  0.0f, -1.0f,
     0.5f,  0.5f, -0.5f,  1.0f, 1.0f,  0.0f,  0.0f, -1.0f,
     0.5f,  0.5f, -0.5f,  1.0f, 1.0f,  0.0f,  0.0f, -1.0f,
    -0.5f,  0.5f, -0.5f,  0.0f, 1.0f,  0.0f,  0.0f, -1.0f,
    -0.5f, -0.5f, -0.5f,  0.0f, 0.0f,  0.0f,  0.0f, -1.0f,

    // 正面 (Z正方向)
    -0.5f, -0.5f,  0.5f,  0.0f, 0.0f,  0.0f,  0.0f,  1.0f,
     0.5f, -0.5f,  0.5f,  1.0f, 0.0f,  0.0f,  0.0f,  1.0f,
     0.5f,  0.5f,  0.5f,  1.0f, 1.0f,  0.0f,  0.0f,  1.0f,
     0.5f,  0.5f,  0.5f,  1.0f, 1.0f,  0.0f,  0.0f,  1.0f,
    -0.5f,  0.5f,  0.5f,  0.0f, 1.0f,  0.0f,  0.0f,  1.0f,
    -0.5f, -0.5f,  0.5f,  0.0f, 0.0f,  0.0f,  0.0f,  1.0f,

    // 左面 (X负方向)
    -0.5f,  0.5f,  0.5f,  1.0f, 0.0f, -1.0f,  0.0f,  0.0f,
    -0.5f,  0.5f, -0.5f,  1.0f, 1.0f, -1.0f,  0.0f,  0.0f,
    -0.5f, -0.5f, -0.5f,  0.0f, 1.0f, -1.0f,  0.0f,  0.0f,
    -0.5f, -0.5f, -0.5f,  0.0f, 1.0f, -1.0f,  0.0f,  0.0f,
    -0.5f, -0.5f,  0.5f,  0.0f, 0.0f, -1.0f,  0.0f,  0.0f,
    -0.5f,  0.5f,  0.5f,  1.0f, 0.0f, -1.0f,  0.0f,  0.0f,

    // 右面 (X正方向)
     0.5f,  0.5f,  0.5f,  1.0f, 0.0f,  1.0f,  0.0f,  0.0f,
     0.5f,  0.5f, -0.5f,  1.0f, 1.0f,  1.0f,  0.0f,  0.0f,
     0.5f, -0.5f, -0.5f,  0.0f, 1.0f,  1.0f,  0.0f,  0.0f,
     0.5f, -0.5f, -0.5f,  0.0f, 1.0f,  1.0f,  0.0f,  0.0f,
     0.5f, -0.5f,  0.5f,  0.0f, 0.0f,  1.0f,  0.0f,  0.0f,
     0.5f,  0.5f,  0.5f,  1.0f, 0.0f,  1.0f,  0.0f,  0.0f,

    // 底面 (Y负方向)
    -0.5f, -0.5f, -0.5f,  0.0f, 1.0f,  0.0f, -1.0f,  0.0f,
     0.5f, -0.5f, -0.5f,  1.0f, 1.0f,  0.0f, -1.0f,  0.0f,
     0.5f, -0.5f,  0.5f,  1.0f, 0.0f,  0.0f, -1.0f,  0.0f,
     0.5f, -0.5f,  0.5f,  1.0f, 0.0f,  0.0f, -1.0f,  0.0f,
    -0.5f, -0.5f,  0.5f,  0.0f, 0.0f,  0.0f, -1.0f,  0.0f,
    -0.5f, -0.5f, -0.5f,  0.0f, 1.0f,  0.0f, -1.0f,  0.0f,

    // 顶面 (Y正方向)
    -0.5f,  0.5f, -0.5f,  0.0f, 1.0f,  0.0f,  1.0f,  0.0f,
     0.5f,  0.5f, -0.5f,  1.0f, 1.0f,  0.0f,  1.0f,  0.0f,
     0.5f,  0.5f,  0.5f,  1.0f, 0.0f,  0.0f,  1.0f,  0.0f,
     0.5f,  0.5f,  0.5f,  1.0f, 0.0f,  0.0f,  1.0f,  0.0f,
    -0.5f,  0.5f,  0.5f,  0.0f, 0.0f,  0.0f,  1.0f,  0.0f,
    -0.5f,  0.5f, -0.5f,  0.0f, 1.0f,  0.0f,  1.0f,  0.0f
};
```

- 更新VBO，使其可以存储对应的属性

```cpp
// 绑定VAO/VBO
glBindVertexArray(VAO);
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

// 1. 位置属性 (location=0)
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 8 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// 2. 纹理坐标属性 (location=1)
glVertexAttribPointer(1, 2, GL_FLOAT, GL_FALSE, 8 * sizeof(float), (void*)(3 * sizeof(float)));
glEnableVertexAttribArray(1);

// 3. 【新增】法线属性 (location=2)
glVertexAttribPointer(2, 3, GL_FLOAT, GL_FALSE, 8 * sizeof(float), (void*)(5 * sizeof(float)));
glEnableVertexAttribArray(2);
```

#### 着色器的代码书写

- 关于法线矩阵的变化

  - **法线不能直接用 Model 矩阵变换**。

    如果 Model 矩阵包含非均匀缩放（比如 X 轴放大 2 倍，Y 轴不变），直接变换后的法线会不再垂直于表面，导致光照计算完全错误。

    正确做法：用**Model 矩阵左上角 3x3 矩阵的逆转置矩阵**来变换法线（GAMES101 核心知识点），因为法线是方向向量，不需要平移，只用 3x3 矩阵即可

##### 顶点着色器实现

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec2 aTexCoord;
layout (location = 2) in vec3 aNormal;

// 传递给片段着色器的插值数据
out vec3 FragWorldPos;  // 顶点在世界空间的位置
out vec2 TexCoord;      // 纹理坐标
out vec3 Normal;        // 变换后的法线

// Uniform矩阵
uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;
uniform mat3 normalMatrix; // 法线矩阵：model矩阵的逆转置3x3矩阵

void main() {
    // 1. 标准MVP变换，输出裁剪空间位置
    gl_Position = projection * view * model * vec4(aPos, 1.0);
    
    // 2. 计算顶点在世界空间的位置，传给片段着色器
    FragWorldPos = vec3(model * vec4(aPos, 1.0));
    
    // 3. 用法线矩阵变换法线，传给片段着色器
    Normal = normalMatrix * aNormal;
    
    // 4. 传递纹理坐标
    TexCoord = aTexCoord;
}
```

- 进行MVP变换
- 将Model变换后的法线传入片段着色器
- 将纹理坐标传递

##### 片段着色器实现

```glsl
#version 330 core
out vec4 FragColor;

// 从顶点着色器接收的插值数据
in vec3 FragWorldPos;
in vec2 TexCoord;
in vec3 Normal;

// 纹理采样器
uniform sampler2D ourTexture;

// 光照相关Uniform（CPU传入）
uniform vec3 lightPos;     // 光源在世界空间的位置
uniform vec3 lightColor;   // 光源颜色
uniform vec3 viewPos;      // 相机在世界空间的位置
uniform float ambientStrength;  // 环境光系数
uniform float specularStrength; // 高光系数
uniform float shininess;    // 高光光泽度

void main() {
    // 1. 采样纹理，得到物体的基础漫反射颜色
    vec3 objectColor = texture(ourTexture, TexCoord).rgb;

    // --------------------------
    // 2. 计算环境光分量
    // --------------------------
    vec3 ambient = ambientStrength * lightColor * objectColor;

    // --------------------------
    // 3. 计算漫反射分量
    // --------------------------
    vec3 norm = normalize(Normal); // 必须归一化！插值后的法线可能不是单位向量
    vec3 lightDir = normalize(lightPos - FragWorldPos); // 从像素指向光源的方向
    float diff = max(dot(norm, lightDir), 0.0); // Lambert余弦定律，截断负值
    vec3 diffuse = diff * lightColor * objectColor;

    // --------------------------
    // 4. 计算高光反射分量
    // --------------------------
    vec3 viewDir = normalize(viewPos - FragWorldPos); // 从像素指向相机的方向
    vec3 reflectDir = reflect(-lightDir, norm); // 光的镜面反射方向（reflect要求入射光从光源指向像素，所以取反）
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), shininess); // 计算高光强度
    vec3 specular = specularStrength * spec * lightColor;

    // --------------------------
    // 5. 三个分量叠加，输出最终颜色
    // --------------------------
    vec3 finalColor = ambient + diffuse + specular;
    FragColor = vec4(finalColor, 1.0);
}
```

- 用纹理采样器采样纹理
- 计算环境光：`ambient = ambinentStrength * lightColor * objectColor`
- 

##### C++渲染循环传参

```glsl
// 渲染循环
while (!glfwWindowShouldClose(window)) {
    processInput(window);
    // 清除颜色缓冲+深度缓冲
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    glUseProgram(shaderProgram);
    glBindTexture(GL_TEXTURE_2D, texture);
    glBindVertexArray(VAO);

    // --------------------------
    // 1. 计算MVP矩阵（和之前一致）
    // --------------------------
    glm::mat4 model = glm::mat4(1.0f);
    model = glm::rotate(model, (float)glfwGetTime() * glm::radians(50.0f), glm::vec3(0.5f, 1.0f, 0.0f));
    glm::mat4 view = glm::lookAt(glm::vec3(0.0f, 0.0f, 3.0f), glm::vec3(0.0f, 0.0f, 0.0f), glm::vec3(0.0f, 1.0f, 0.0f));
    glm::mat4 projection = glm::perspective(glm::radians(45.0f), 800.0f / 600.0f, 0.1f, 100.0f);

    // 【核心】计算法线矩阵：model矩阵左上角3x3的逆转置矩阵
    glm::mat3 normalMatrix = glm::transpose(glm::inverse(glm::mat3(model)));

    // 传递MVP矩阵
    glUniformMatrix4fv(glGetUniformLocation(shaderProgram, "model"), 1, GL_FALSE, glm::value_ptr(model));
    glUniformMatrix4fv(glGetUniformLocation(shaderProgram, "view"), 1, GL_FALSE, glm::value_ptr(view));
    glUniformMatrix4fv(glGetUniformLocation(shaderProgram, "projection"), 1, GL_FALSE, glm::value_ptr(projection));
    // 传递法线矩阵
    glUniformMatrix3fv(glGetUniformLocation(shaderProgram, "normalMatrix"), 1, GL_FALSE, glm::value_ptr(normalMatrix));

    // --------------------------
    // 2. 传递光照相关Uniform
    // --------------------------
    // 基础光照参数
    glm::vec3 lightPos = glm::vec3(1.2f, 1.0f, 2.0f); // 光源位置
    glm::vec3 lightColor = glm::vec3(1.0f, 1.0f, 1.0f); // 白光
    glm::vec3 viewPos = glm::vec3(0.0f, 0.0f, 3.0f); // 相机位置（和lookAt的eye一致）
    float ambientStrength = 0.1f; // 环境光强度
    float specularStrength = 0.5f; // 高光强度
    float shininess = 32.0f; // 高光光泽度

    // 传给着色器
    glUniform3fv(glGetUniformLocation(shaderProgram, "lightPos"), 1, glm::value_ptr(lightPos));
    glUniform3fv(glGetUniformLocation(shaderProgram, "lightColor"), 1, glm::value_ptr(lightColor));
    glUniform3fv(glGetUniformLocation(shaderProgram, "viewPos"), 1, glm::value_ptr(viewPos));
    glUniform1f(glGetUniformLocation(shaderProgram, "ambientStrength"), ambientStrength);
    glUniform1f(glGetUniformLocation(shaderProgram, "specularStrength"), specularStrength);
    glUniform1f(glGetUniformLocation(shaderProgram, "shininess"), shininess);

    // --------------------------
    // 绘制立方体
    // --------------------------
    glDrawArrays(GL_TRIANGLES, 0, 36);

    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

##### Blinn-Phong模型改进

```glsl
// --------------------------
// 4. Blinn-Phong 高光反射分量
// --------------------------
vec3 viewDir = normalize(viewPos - FragWorldPos);
vec3 lightDir = normalize(lightPos - FragWorldPos);
vec3 halfwayDir = normalize(lightDir + viewDir); // 计算半程向量
float spec = pow(max(dot(norm, halfwayDir), 0.0), shininess * 2.0); // 光泽度要放大2-4倍，和Phong效果匹配
vec3 specular = specularStrength * spec * lightColor;
```

**法线必须归一化**：这是最常见的错误，即使顶点着色器传入的是单位法线，插值后也会失去单位长度，必须在片段着色器中重新`normalize`。

**坐标空间统一**：所有的计算（光源位置、相机位置、顶点位置、法线）必须在同一个空间（我们这里用世界空间），绝对不能混用世界空间和观察空间的坐标。

**法线矩阵的正确使用**：只要 Model 矩阵有缩放，就必须用逆转置矩阵变换法线，养成习惯永远传递法线矩阵，不会出错。

**逐顶点 vs 逐像素光照**：

- 逐顶点（Gouraud）：在顶点着色器计算光照，插值颜色，性能高，但高光不平滑，低模下会出现明显的色块。
- 逐像素（Phong）：在片段着色器计算光照，插值法线和位置，效果平滑，是当前的标准做法。



