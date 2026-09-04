---
topic: "C++渲染循环传参"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# C++渲染循环传参

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
