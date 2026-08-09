---
topic: "结构"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 结构

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- Promise字面意思就是一个承诺，Promise是一个承诺对象
- 用于解决带副作用的异步问题
  - **Promise 就是 JavaScript 里的「异步错误处理 Monad」**（尽管这个定义并不是特别严谨）

Promise 是一个**表示异步操作最终结果的对象**，它像一个「承诺」：承诺现在开始执行一个异步任务，未来会返回成功或失败的结果。

- 不是用来替代回调，而是对回调做了标准化的封装，让异步逻辑可组合、可链式调用。

  所有现代异步 API（fetch、axios、fs.promises、数据库操作）都基于 Promise 封装。
