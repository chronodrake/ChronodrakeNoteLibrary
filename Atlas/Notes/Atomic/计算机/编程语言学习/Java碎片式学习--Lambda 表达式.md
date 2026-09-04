---
topic: "Lambda 表达式"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# Lambda 表达式

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

简化函数式接口的实现，语法：`(参数) -> { 逻辑 }`（单行逻辑可省略 `{}` 和 `return`）

例：`(k, v) -> System.out.println(k + ":" + v)` 是 `BiConsumer<String, Integer>` 的 Lambda 实现。
