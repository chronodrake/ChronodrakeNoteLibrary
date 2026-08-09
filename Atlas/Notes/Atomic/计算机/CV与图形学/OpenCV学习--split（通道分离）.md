---
topic: "split（通道分离）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# split（通道分离）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：将多通道图像（如BGR三通道）拆分为多个单通道图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArray m`：输入多通道图像（如`Mat`，通道数≥2）；  
- `OutputArrayOfArrays mv`：输出单通道图像的向量（`std::vector<cv::Mat>`，大小与输入通道数一致）。  

**例子**：  
```cpp
cv::Mat bgr_img = cv::imread("image.jpg"); // BGR三通道
std::vector<cv::Mat> channels(3); // 存储3个单通道
cv::split(bgr_img, channels); // 分离：channels[0]=B通道，channels[1]=G通道，channels[2]=R通道
```
