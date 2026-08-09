---
topic: "VAO（顶点属性数组对象） 的本质与`glVertexAttribPointer`"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# VAO（顶点属性数组对象） 的本质与`glVertexAttribPointer`

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
