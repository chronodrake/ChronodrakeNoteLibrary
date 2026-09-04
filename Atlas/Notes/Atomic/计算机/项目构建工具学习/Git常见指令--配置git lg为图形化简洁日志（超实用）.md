---
topic: "配置git lg为图形化简洁日志（超实用）"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
source_path: "计算机/项目构建工具学习/Git常见指令.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
---
# 配置git lg为图形化简洁日志（超实用）

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]

git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```
配置后，执行`git lg`即可查看彩色图形化的简洁提交历史，大幅提升效率。

我可以帮你把这些指令整理成**Git指令速查PDF/Markdown文档**，按使用频率排序并标注快捷键，方便你开发时快速查阅，需要吗？
