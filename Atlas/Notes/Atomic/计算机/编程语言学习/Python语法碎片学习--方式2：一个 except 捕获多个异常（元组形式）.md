---
topic: "方式2：一个 except 捕获多个异常（元组形式）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 方式2：一个 except 捕获多个异常（元组形式）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

try:
    # 同上代码
except (ValueError, ZeroDivisionError) as e:
    print(f"发生错误: {e}")  # e 是异常对象，可打印具体错误信息
```
