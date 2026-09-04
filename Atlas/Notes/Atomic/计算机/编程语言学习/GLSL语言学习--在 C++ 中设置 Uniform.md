---
topic: "在 C++ 中设置 Uniform"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 在 C++ 中设置 Uniform

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
