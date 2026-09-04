---
topic: "等待键盘输入：waitKey方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 等待键盘输入：waitKey方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

**功能**：暂停程序执行，等待用户按键输入（配合`imshow`使用，否则窗口会一闪而过）。  
**返回值**：`int`（按下键的ASCII码，若无按键且超时则返回`-1`）  
**传入实参**：  

- `int delay`：延迟时间（单位：毫秒），`0`或负数表示无限等待，直到按键被按下。  

**例子**：  

```cpp
cv::imshow("Window", img); 
int key = cv::waitKey(0); // 无限等待按键
if (key == 27) { // 27是ESC键的ASCII码
    std::cout << "ESC键被按下，关闭窗口" << std::endl;
}
```
