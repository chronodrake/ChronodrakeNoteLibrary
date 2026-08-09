---
topic: "顶点着色器实现"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 顶点着色器实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
