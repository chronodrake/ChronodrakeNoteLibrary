---
topic: "MVP变换"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# MVP变换

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
