---
topic: "着色器的编译与链接"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# 着色器的编译与链接

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

`glCreateShader`→`glShaderSource`→`glCompileShader`→`glCreateProgram`→`glAttachShader`→`glLinkProgram`→`glUseProgram`

- GLSL 的编译**完全是驱动在 CPU 端完成的**，GPU 不负责编译 GLSL，它只能执行自己专属的 ISA（比如 NVIDIA 的 PTX、AMD 的 RDNA ISA）。
