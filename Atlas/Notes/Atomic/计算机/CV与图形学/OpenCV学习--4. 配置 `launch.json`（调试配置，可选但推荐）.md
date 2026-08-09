---
topic: "4. 配置 `launch.json`（调试配置，可选但推荐）"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 4. 配置 `launch.json`（调试配置，可选但推荐）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

- 作用：让 VS Code 能单步调试程序（类似 VS 的 “本地 Windows 调试器”）。

- 操作：

  1. 打开 `main.cpp` → 左侧 “运行和调试” → 点击 “创建 launch.json 文件” → 选 `C++ (GDB/LLDB)` → 选 `g++.exe 生成和调试活动文件`。
  2. 修改生成的 `.vscode\launch.json`：

  ```json
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "g++.exe - 生成和调试活动文件",
        "type": "cppdbg",
        "request": "launch",
        "program": "${fileDirname}/${fileBasenameNoExtension}.exe", // 要调试的程序路径
        "args": [],
        "stopAtEntry": false,
        "cwd": "${fileDirname}",
        "environment": [],
        "externalConsole": false, // 调试时用内置控制台
        "MIMode": "gdb",
        "setupCommands": [
          {
            "description": "为 gdb 启用整齐打印",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
          },
          {
            "description": "将反汇编风格设置为 Intel",
            "text": "-gdb-set disassembly-flavor intel",
            "ignoreFailures": true
          }
        ],
        "preLaunchTask": "C/C++: g++.exe 生成活动文件", // 调试前先执行构建任务（即tasks.json中的label）
        "miDebuggerPath": "D:/mingw64/bin/gdb.exe", // gdb调试器路径
        "setupCommands": [
          {
            "description": "Enable pretty-printing for gdb",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
          }
        ],
        "logging": {
          "moduleLoad": false,
          "trace": true
        }
      }
    ]
  }
  ```
