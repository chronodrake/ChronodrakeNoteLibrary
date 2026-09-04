---
topic: "clone（克隆）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# clone（克隆）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：创建图像的完整副本（包括数据和元信息），与原图完全独立。  
**返回值**：`Mat`（复制后的新图像矩阵）  
**传入实参**：无（通过`Mat`对象调用）  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat img_copy = img.clone(); // 完全复制，修改img_copy不影响img
```
