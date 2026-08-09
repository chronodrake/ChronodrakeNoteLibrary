---
topic: "2. 配置 `c_cpp_properties.json`（告诉 VS Code 头文件和编译器位置）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 2. 配置 `c_cpp_properties.json`（告诉 VS Code 头文件和编译器位置）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

- 作用：提供语法提示、头文件路径解析（类似 VS 的 “包含目录”）。

- 操作：

  1. 在项目文件夹中新建 `src` 文件夹，创建 `main.cpp`（后续写测试代码）。
  2. 按 `Ctrl+Shift+P` 调出命令面板 → 输入 `C/C++: 编辑配置 (UI)` → 打开配置界面。
  3. 关键配置：
     - **编译器路径**：选 MinGW 的 `g++.exe` 路径（如 `D:\mingw64\bin\g++.exe`）。
     - **包含路径**：添加 OpenCV 的头文件路径（如 `D:\opencv-mingw\build\include`、`D:\opencv-mingw\build\include\opencv2`）。
     - **C++ 标准**：选 `c++17` 或更高（OpenCV 部分功能依赖）。
  4. 配置完成后，VS Code 会在项目文件夹下生成 `.vscode\c_cpp_properties.json`，内容大致如下（可手动修改）：

  ```json
  {
    "configurations": [
      {
        "name": "Win32",
        "includePath": [
          "${workspaceFolder}/**",
          "D:/opencv-mingw/build/include",
          "D:/opencv-mingw/build/include/opencv2"
        ],
        "defines": ["_DEBUG", "UNICODE", "_UNICODE"],
        "compilerPath": "D:/mingw64/bin/g++.exe",
        "cStandard": "c17",
        "cppStandard": "c++17",
        "intelliSenseMode": "windows-gcc-x64"
      }
    ],
    "version": 4
  }
  ```
