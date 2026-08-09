---
topic: "感兴趣区域（ROI）提取 （~~其实就是裁剪~~）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 感兴趣区域（ROI）提取 （~~其实就是裁剪~~）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：从图像中裁剪出指定矩形区域（无需调用特定函数，通过`Mat`类对象的区域索引实现）。  
**核心操作**：通过`cv::Rect`（矩形）或`cv::Range`（行列范围）定义区域，直接从原图截取。  
**传入实参（本质是索引参数）**：  

- `cv::Rect(x, y, width, height)`：矩形区域，`x`/`y`为左上角坐标（以图像左上角为原点），`width`/`height`为区域宽高；  
- `cv::Range(start, end)`：行/列范围（`start`包含，`end`不包含），可单独用于行或列裁剪。  

**例子**：  
```cpp
cv::Mat img = cv::imread("image.jpg");
// 提取左上角(10, 20)开始，宽200、高150的区域
cv::Rect roi_rect(10, 20, 200, 150); 
cv::Mat roi = img(roi_rect); 

// 提取第50-150行（共100行）、第0-300列的区域
cv::Mat roi_rows = img(cv::Range(50, 150), cv::Range(0, 300)); 
```

**<u>这里Mat类的对象具有一个区域索引的重载构造方法，可以通过投入一个rect类的实参，返回一个被裁剪过的Mat类</u>**
