---
topic: "VBO（顶点缓冲对象）的本质与`glBufferData`"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# VBO（顶点缓冲对象）的本质与`glBufferData`

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
