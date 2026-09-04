---
topic: "保存图像：imwrite方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 保存图像：imwrite方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

功能：将对应的**图像矩阵**写入文件

返回值：布尔值表示是否成功储存。传入实参：（写入文件的路径，要写入的图形矩阵）

例子：

```cpp
cv::imwrite("new image", img);
```
