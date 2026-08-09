---
topic: "获得旋转矩阵：getRotationMatrix2D方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 获得旋转矩阵：getRotationMatrix2D方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：计算图像绕指定中心点旋转指定角度的仿射变换矩阵（2x3矩阵），支持旋转后缩放。  
**返回值**：`cv::Mat`（返回2行3列的浮点型仿射变换矩阵）  
**传入实参**：  

- `cv::Point2f center`：旋转中心点坐标（格式为(x, y)，通常为图像的中心像素坐标）；  
- `double angle`：旋转角度（单位为度），正值表示逆时针旋转，负值表示顺时针旋转；  
- `double scale`：旋转后图像的缩放因子（1.0表示不缩放，>1.0放大，<1.0缩小）。  


**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
int h = img.rows;  // 图像高度
int w = img.cols;  // 图像宽度

// 1. 绕图像中心逆时针旋转30度，不缩放（scale=1.0）
cv::Mat rot_mat1 = cv::getRotationMatrix2D(cv::Point2f(w/2, h/2), 30, 1.0);

// 2. 绕左上角(0,0)顺时针旋转45度，缩小至0.5倍
cv::Mat rot_mat2 = cv::getRotationMatrix2D(cv::Point2f(0, 0), -45, 0.5);
```


**对应的矩阵形式**：  

getRotationMatrix2D返回的2x3仿射矩阵形式如下（其中θ为旋转角度的弧度值，由输入的angle转换而来）：  

```
[ scale×cosθ   ,  -scale×sinθ   ,  (1 - scale×cosθ)×center.x + scale×sinθ×center.y ]
[ scale×sinθ   ,   scale×cosθ   ,  (1 - scale×cosθ)×center.y - scale×sinθ×center.x ]
```

- 矩阵前2列是旋转+缩放的核心变换部分，决定像素的旋转方向和缩放比例；  
- 第3列是平移补偿部分，确保旋转中心不变（避免旋转后图像偏移）。  

当旋转中心为原点(0,0)且scale=1.0时，矩阵简化为：  

```
[ cosθ  ,  -sinθ  ,  0 ]
[ sinθ  ,   cosθ  ,  0 ]
```

为了实现旋转+缩放的效果，需要对原矩阵进行处理
