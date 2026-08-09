---
topic: "Haskell数据类型"
source: "[[迁移/原始笔记/计算机/编程语言学习/Haskell学习]]"
source_path: "计算机/编程语言学习/Haskell学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Haskell学习]]"
---
# Haskell数据类型

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Haskell学习]]

- 布尔运算的符号是 `&&`（与）、`||`（或）、`not`（非），不是 Python 的 `and/or/not`

  等于用 `==`，不等于用 `/=`，别写成 `!=`（这是 C/Java 的写法，Haskell 不识别）

- Haskell中拥有与其他语言类似的编译语言

  - 核心基础类型：Int/Integer（整数）、Double（浮点数）、Bool（布尔）、Char（字符）、String（字符串）

  - 不可变绑定：`=` 是 “给值起别名”，不是赋值，绑定后永远不能修改，只能生成新绑定

  - 类型工具：用 `:t` 查看任意值的类型，建立 “类型第一” 的认知

  - 类型转换：用 `show`（数值转字符串）、`read`（字符串转数值）、`fromIntegral`（整数转浮点数）避免类型错误
