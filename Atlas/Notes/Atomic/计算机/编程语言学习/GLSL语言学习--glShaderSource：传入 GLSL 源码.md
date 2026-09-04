---
topic: "glShaderSource：传入 GLSL 源码"
source: "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
source_path: "计算机/编程语言学习/GLSL语言学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]"
---
# glShaderSource：传入 GLSL 源码

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/GLSL语言学习]]

- **CPU / 驱动层**：驱动把`const char*`字符串源码，完整拷贝到驱动管理的系统内存中，和之前创建的着色器对象绑定，**依然没有 GPU 操作**。
- **注意**：这里传入的源码，驱动会完整保留，用于后续编译报错时的日志输出（就是`glGetShaderInfoLog`拿到的错误信息）。

```cpp
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
```
