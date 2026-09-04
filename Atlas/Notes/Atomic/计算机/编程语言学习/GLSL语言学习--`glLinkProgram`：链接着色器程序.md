---
topic: "`glLinkProgram`：链接着色器程序"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# `glLinkProgram`：链接着色器程序

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
