---
topic: "merge（通道合并）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# merge（通道合并）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：将多个单通道图像合并为一个多通道图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArrayOfArrays mv`：输入单通道图像的向量（需同尺寸、同类型）；  
- `OutputArray dst`：输出多通道图像（通道数等于向量大小）。  

**例子**：  

```cpp
std::vector<cv::Mat> channels(3); 
// 假设已通过split获取B、G、R通道，此处交换R和B通道（转为RGB）
cv::merge({channels[2], channels[1], channels[0]}, dst_rgb); // 输出为RGB三通道
```
