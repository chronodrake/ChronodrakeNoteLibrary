---
topic: "图像色彩空间转换：cvtColor方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 图像色彩空间转换：cvtColor方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：将图像从一种色彩空间转换为另一种（如BGR转灰度、BGR转RGB等），**OpenCV默认图像格式为BGR（蓝绿红）**。  
**返回值**：`void`（直接修改输出图像矩阵）  
**传入实参**：  

- `InputArray src`：输入图像矩阵（如`Mat`类型，多通道或单通道）；  
- `OutputArray dst`：输出图像矩阵（转换后的结果，需提前定义或自动分配内存）；  
- `int code`：色彩空间转换代码（必须指定，常见值：`COLOR_BGR2GRAY`（BGR转灰度）、`COLOR_BGR2RGB`（BGR转RGB）、`COLOR_BGR2HSV`（BGR转HSV）等）；  
- `int dstCn`（可选）：目标图像的通道数，默认`0`（自动根据`src`和`code`计算）。  

**例子**：  
```cpp
cv::Mat bgr_img = cv::imread("image.jpg"); // 读取默认BGR格式图像
cv::Mat gray_img;
// 将BGR图像转为灰度图
cv::cvtColor(bgr_img, gray_img, cv::COLOR_BGR2GRAY); 
```
