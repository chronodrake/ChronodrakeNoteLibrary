---
topic: "片段着色器实现"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 片段着色器实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
