---
topic: "配套函数：使用nameWindow管理窗口"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 配套函数：使用nameWindow管理窗口

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

定义显示窗口类型

```cpp
namedWindow("Display Image" + showing_count, cv::WINDOW_FREERATIO);//将窗口类型设置为自由拖放的窗口
```
