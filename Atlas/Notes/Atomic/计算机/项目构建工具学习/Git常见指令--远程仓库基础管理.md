---
topic: "远程仓库基础管理"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
source_path: "计算机/项目构建工具学习/Git常见指令.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]"
---
# 远程仓库基础管理

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/Git常见指令]]

| 指令                                    | 用途                                               | 说明                                                    |
| --------------------------------------- | -------------------------------------------------- | ------------------------------------------------------- |
| `git remote`                            | 查看本地关联的**远程仓库名**（默认远程名为origin） |                                                         |
| `git remote -v`                         | 查看远程仓库的**名称+URL**（fetch/pull和push地址） |                                                         |
| `git remote add <远程仓库名> <远程URL>` | 为本地仓库关联远程仓库                             | 如：git remote add origin https://gitee.com/xxx/xxx.git |
| `git remote rename <旧名> <新名>`       | 重命名远程仓库                                     | 如：git remote rename origin gitee                      |
| `git remote rm <远程仓库名>`            | 移除本地与指定远程仓库的关联                       | 仅删除本地关联，不影响远程仓库本身                      |
| `git remote show <远程仓库名>`          | 查看指定远程仓库的详细信息（分支、提交等）         | 如：git remote show origin                              |
