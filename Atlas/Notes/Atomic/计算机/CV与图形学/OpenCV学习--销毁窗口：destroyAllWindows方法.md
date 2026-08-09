---
topic: "销毁窗口：destroyAllWindows方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 销毁窗口：destroyAllWindows方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：关闭所有通过`imshow`创建的显示窗口，释放资源。  
**返回值**：`void`  
**传入实参**：无  

**例子**：  
```cpp
cv::imshow("Window1", img1);
cv::imshow("Window2", img2);
cv::waitKey(0); 
cv::destroyAllWindows(); // 关闭所有窗口
```
