---
topic: "VS code编译环境配置"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# VS code编译环境配置

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

VS Code 配置 OpenCV 的逻辑和 VS 类似（核心都是让编译器找到头文件、链接库文件），但 VS Code 是**轻量级编辑器**，没有内置编译器和可视化配置界面，需要手动通过配置文件指定工具链路径和依赖，步骤更偏 “手动”。
