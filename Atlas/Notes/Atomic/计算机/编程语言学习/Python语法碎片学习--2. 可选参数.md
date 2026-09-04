---
topic: "2. 可选参数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 2. 可选参数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

以 `-`/`--` 开头，顺序灵活：
```python
import argparse
parser = argparse.ArgumentParser(description="问候程序")
parser.add_argument("-n", "--name", default="World", help="姓名")
parser.add_argument("-v", "--verbose", action="store_true", help="详细模式")
args = parser.parse_args()
greeting = f"Hello, {args.name}!"
print(f"[详细] {greeting}" if args.verbose else greeting)
```
运行：`python script.py -n Alice -v` → `[详细] Hello, Alice!`
