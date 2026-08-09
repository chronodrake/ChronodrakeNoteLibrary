---
topic: "测试配置是否成功"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 测试配置是否成功

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

在 `src/main.cpp` 中写测试代码：

```cpp
#include <opencv2/opencv.hpp>
using namespace cv;

int main() {
    Mat img = imread("D:/test.jpg"); // 替换为你的图片路径
    if (img.empty()) {
        printf("图片未找到！");
        return -1;
    }
    imshow("测试", img);
    waitKey(0);
    return 0;
}
```

- 按 `Ctrl+Shift+B` 执行构建（或点击 “终端→运行生成任务”），生成 `.exe`。
- 按 `F5` 调试运行，若弹出图片窗口，说明配置成功。
