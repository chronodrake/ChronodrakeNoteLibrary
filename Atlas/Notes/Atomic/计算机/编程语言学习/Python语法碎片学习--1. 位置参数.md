---
topic: "1. 位置参数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 1. 位置参数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

按顺序传递，无需前缀：
```python
import argparse
parser = argparse.ArgumentParser(description="计算平方")
parser.add_argument("num", type=int, help="输入整数")
args = parser.parse_args()
print(args.num ** 2)
```
运行：`python script.py 5` → 输出 `25`
