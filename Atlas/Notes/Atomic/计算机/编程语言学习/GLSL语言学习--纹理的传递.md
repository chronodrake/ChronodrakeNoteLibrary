---
topic: "纹理的传递"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 纹理的传递

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
