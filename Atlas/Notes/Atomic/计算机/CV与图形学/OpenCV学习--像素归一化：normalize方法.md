---
topic: "像素归一化：normalize方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 像素归一化：normalize方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：将数组（图像矩阵）归一化到指定范围或按特定范数标准化。  
**返回值**：`void`  
**传入实参**：  

- `InputArray src`：输入数组（图像矩阵）；  
- `OutputArray dst`：输出归一化后的数组；  
- `double alpha`：归一化下界（NORM_MINMAX模式）或缩放因子（其他模式）；  
- `double beta`：归一化上界（仅NORM_MINMAX模式有效，其他模式忽略）；  
- `int norm_type`：归一化类型：  
  - `NORM_MINMAX`：将数组值缩放到`[alpha, beta]`范围；  
  - `NORM_L1`：按L1范数（绝对值和）归一化；  
  - `NORM_L2`：按L2范数（平方和开方）归一化；  
  - `NORM_INF`：按无穷范数（最大值）归一化；  
- `int dtype`：输出数组数据类型（`-1`表示与输入类型相同）；  
- `InputArray mask`：可选掩码，仅对掩码覆盖区域进行归一化（默认空矩阵）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg", cv::IMREAD_GRAYSCALE);
cv::Mat norm_minmax_255, norm_minmax_1, norm_l2;

// 归一化到[0, 255]范围（适用于8位图像）
cv::normalize(img, norm_minmax_255, 0, 255, cv::NORM_MINMAX, CV_8U);

// 归一化到[0, 1.0]范围（浮点型输出）
cv::normalize(img, norm_minmax_1, 0, 1.0, cv::NORM_MINMAX, CV_32F);

// 按L2范数归一化（缩放因子alpha=1）
cv::normalize(img, norm_l2, 1, 0, cv::NORM_L2);
```
