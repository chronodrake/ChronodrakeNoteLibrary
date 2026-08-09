---
topic: "把前缀改为 Ctrl+a"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/Linux指令速查]]"
source_path: "计算机/项目构建工具学习/Linux指令速查.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/Linux指令速查]]"
---
# 把前缀改为 Ctrl+a

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/Linux指令速查]]

unbind C-b
set -g prefix C-a
bind C-a send-prefix
```
改完执行 `Ctrl+b :` → `source-file ~/.tmux.conf` 生效。
