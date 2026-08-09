---
topic: "误操作恢复（reflog救急）"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
source_path: "计算机/项目构建工具学习/Git常见指令.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
---
# 误操作恢复（reflog救急）

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]

若执行了`git reset --hard`/误删分支等操作，导致代码丢失，可通过`git reflog`查看操作记录，恢复到指定状态：
1. 执行`git reflog`，找到误操作前的**提交ID/操作记录**；
2. 执行`git reset --hard <目标提交ID>`，恢复到该状态。
