---
topic: "3. 配置 `tasks.json`（编译和链接命令，类似 VS 的 “库目录” 和 “附加依赖项”）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 3. 配置 `tasks.json`（编译和链接命令，类似 VS 的 “库目录” 和 “附加依赖项”）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

- 作用：定义 “构建任务”（调用 g++ 编译代码，链接 OpenCV 库）。

- 操作：

  1. 按 `Ctrl+Shift+P` → 输入 `Tasks: 配置默认生成任务` → 选 `g++.exe 生成活动文件`。
  2. VS Code 会生成 `.vscode\tasks.json`，修改其中的 `args` 部分（编译和链接参数）：

  ```json
  {
    "version": "2.0.0",
    "tasks": [
      {
        "type": "cppbuild",
        "label": "C/C++: g++.exe 生成活动文件", // 任务名称，后续调试会用到
        "command": "D:/mingw64/bin/g++.exe", // 编译器路径
        "args": [
          "-fdiagnostics-color=always",
          "-g", // 生成调试信息
          "${file}", // 当前编辑的文件（可改为"${workspaceFolder}/src/*.cpp"编译所有cpp）
          "-o", // 输出可执行文件
          "${fileDirname}/${fileBasenameNoExtension}.exe",
          // 以下是 OpenCV 配置：头文件路径（-I）、库路径（-L）、链接库（-l）
          "-I", "D:/opencv-mingw/build/include",
          "-I", "D:/opencv-mingw/build/include/opencv2",
          "-L", "D:/opencv-mingw/build/x64/mingw/lib", // 库文件(.a)路径
          "-lopencv_world490", // 链接 OpenCV 库（文件名去掉lib前缀，如libopencv_world490.a → 写 -lopencv_world490）
          "-Wl,-Bstatic", // 静态链接部分库（可选，减少运行时依赖）
          "-Wl,-Bdynamic"
        ],
        "options": {
          "cwd": "${fileDirname}"
        },
        "problemMatcher": ["$gcc"],
        "group": {
          "kind": "build",
          "isDefault": true
        },
        "detail": "编译器: D:/mingw64/bin/g++.exe"
      }
    ]
  }
  ```
  
  - 关键参数说明：
    - `-I 路径`：指定头文件目录（类似 VS 的 “包含目录”）。
    - `-L 路径`：指定库文件目录（类似 VS 的 “库目录”）。
    - `-l库名`：指定要链接的库（类似 VS 的 “附加依赖项”，注意去掉 `lib` 前缀和 `.a` 后缀）。
