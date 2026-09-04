---
topic: "copyTo（复制到目标）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# copyTo（复制到目标）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：将图像复制到目标矩阵，可指定掩码（仅复制掩码非零区域）。  
**返回值**：`void`  
**传入实参**：  

- `OutputArray dst`：目标图像矩阵（尺寸需与原图一致，或自动调整）；  
- `InputArray mask`（可选）：掩码矩阵[^图像阈值化处理]（单通道，非零区域才会被复制）。  

[^图像阈值化处理]:使用threshold方法，将矩阵中高于或低于目标值的化为0或255。

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat img_copy;
img.copyTo(img_copy); // 无掩码，等价于clone

// 带掩码示例（仅复制亮度>100的区域）
cv::Mat gray, mask;
cv::cvtColor(img, gray, cv::COLOR_BGR2GRAY);
cv::threshold(gray, mask, 100, 255, cv::THRESH_BINARY); // 掩码：亮区域为255（非零）
cv::Mat masked_copy;
img.copyTo(masked_copy, mask); // 仅复制mask中非零区域
```
