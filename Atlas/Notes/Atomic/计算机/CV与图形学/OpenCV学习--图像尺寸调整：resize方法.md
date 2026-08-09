---
topic: "图像尺寸调整：resize方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 图像尺寸调整：resize方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：按指定尺寸或缩放因子调整图像大小（拉伸、缩小）。  
**返回值**：`void`（直接修改输出图像矩阵）  
**传入实参**：  
- `InputArray src`：输入图像矩阵；  
- `OutputArray dst`：输出图像矩阵（调整后的结果）；  
- `Size dsize`：目标尺寸（`cv::Size(width, height)`，宽x高），若为`Size(0,0)`则通过`fx`和`fy`计算；  
- `double fx`（可选）：水平方向缩放因子（`dsize`为`0`时生效）；  
- `double fy`（可选）：垂直方向缩放因子（`dsize`为`0`时生效）；  
- `int interpolation`（可选）：插值方法（默认`INTER_LINEAR`），常用值：  
  - `INTER_NEAREST`：最近邻插值（速度快，精度低）；  
  - `INTER_LINEAR`：双线性插值（默认，平衡速度和精度）；  
  - `INTER_CUBIC`：双三次插值（精度高，速度慢，适合放大）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat resized_img;
// 缩放到宽300、高200
cv::resize(img, resized_img, cv::Size(300, 200), 0, 0, cv::INTER_LINEAR); 
// 或按0.5倍缩放（宽高均为原图一半）
cv::resize(img, resized_img, cv::Size(0,0), 0.5, 0.5, cv::INTER_CUBIC); 
```
