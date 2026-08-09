---
topic: "`add_argument()` 关键参数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# `add_argument()` 关键参数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

| 参数         | 功能说明                                                     |
| ------------ | ------------------------------------------------------------ |
| `name/flags` | 位置参数名（如 `'input'`）或选项（如 `'-i', '--input'`）     |
| `action`     | 参数动作（如 `'store'`存值、`'store_true'`/`'store_false'`存布尔值） |
| `nargs`      | 参数值数量（如 `'+'`≥1个、`'*'`≥0个、`'?'`0或1个）           |
| `default`    | 参数默认值                                                   |
| `type`       | 参数类型转换（如 `int`、`float`、`open`）                    |
| `choices`    | 参数允许值集合（如 `choices=['A', 'B']`）                    |
| `required`   | 可选参数是否必填（`True`/`False`）                           |
| `help`       | 参数帮助文本                                                 |
| `dest`       | 解析后属性名（如 `dest='output_path'`）                      |
