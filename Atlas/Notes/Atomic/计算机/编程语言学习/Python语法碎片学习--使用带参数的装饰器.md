---
topic: "使用带参数的装饰器"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 使用带参数的装饰器

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

@log_decorator(level="warning")
def delete_data(id):
    print(f"删除 ID 为 {id} 的数据")
    return "删除成功"
