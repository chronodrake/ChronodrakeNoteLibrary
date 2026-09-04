---
topic: "子命令（Subparsers）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 子命令（Subparsers）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

实现类似 `git commit`/`git push` 的层级命令：
```python
import argparse
parser = argparse.ArgumentParser(description="简易工具")
subparsers = parser.add_subparsers(dest="cmd")
