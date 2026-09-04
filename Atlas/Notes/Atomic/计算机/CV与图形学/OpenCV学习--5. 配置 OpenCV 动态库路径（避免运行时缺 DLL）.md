---
topic: "5. 配置 OpenCV 动态库路径（避免运行时缺 DLL）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 5. 配置 OpenCV 动态库路径（避免运行时缺 DLL）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

- 方法 1：将 OpenCV 的 `bin` 目录（如 `D:\opencv-mingw\build\x64\mingw\bin`）添加到**系统环境变量 Path**（推荐，一劳永逸）。
- 方法 2：将 `bin` 目录下的所有 `.dll` 文件（如 `opencv_world490.dll`）复制到你的可执行文件（`.exe`）同级目录（临时测试用）。
