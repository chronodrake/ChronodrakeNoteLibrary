---
topic: "Blinn-Phong模型改进"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# Blinn-Phong模型改进

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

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
