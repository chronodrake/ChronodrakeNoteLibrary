---
topic: "前置条件（必装工具）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 前置条件（必装工具）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

1. **VS Code**：官网下载安装，安装时勾选 “添加到 PATH”（方便命令行调用）。

  2. **C/C++ 扩展**：打开 VS Code → 左侧 “扩展” → 搜索 “C/C++”（微软官方插件，用于语法高亮、智能提示、编译配置）。

  3. 编译器（MinGW-w64）

   ：VS Code 本身不自带编译器，需安装 GCC 编译器（推荐 MinGW-w64）：

   - 下载地址：[MinGW-w64 官网](https://www.mingw-w64.org/) 或 [SourceForge 镜像](https://sourceforge.net/projects/mingw-w64/files/)（选 `x86_64-posix-seh` 版本，适配 64 位系统）。
   - 安装后将其 `bin` 目录（如 `D:\mingw64\bin`）添加到**系统环境变量 Path**（确保命令行输入 `g++ --version` 能显示版本，验证安装成功）。

  4. OpenCV 库（MinGW 版本）

   - 注意：官网默认的 OpenCV 是 MSVC 编译的，和 MinGW 不兼容！需下载**MinGW 预编译版**（如 [SourceForge 上的 opencv-minGW 版本](https://sourceforge.net/projects/opencvlibrary/files/)），或自己用 CMake 编译。
   - 假设安装路径：`D:\opencv-mingw`，核心目录：`include`（头文件）、`x64\mingw\lib`（库文件 `.a`）、`x64\mingw\bin`（动态库 `.dll`）。
