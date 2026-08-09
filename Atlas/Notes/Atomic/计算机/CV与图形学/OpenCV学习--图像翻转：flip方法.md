---
topic: "图像翻转：flip方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 图像翻转：flip方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：水平、垂直或同时翻转图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArray src`：输入图像矩阵；  
- `OutputArray dst`：输出翻转后的图像矩阵；  
- `int flipCode`：翻转模式：  
  - `0`：垂直翻转（上下颠倒）；  
  - `1`：水平翻转（左右颠倒）；  
  - `-1`：同时垂直和水平翻转（旋转180°）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat flip_horizontal, flip_vertical, flip_both;
cv::flip(img, flip_horizontal, 1); // 水平翻转
cv::flip(img, flip_vertical, 0);   // 垂直翻转
cv::flip(img, flip_both, -1);      // 同时翻转
```
