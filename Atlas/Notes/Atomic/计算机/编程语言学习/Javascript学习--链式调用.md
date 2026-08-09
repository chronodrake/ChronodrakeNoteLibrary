---
topic: "链式调用"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 链式调用

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- 链式调用的实现：
  - `then()` 方法永远会**返回一个新的 Promise 对象**，所以可以在后面继续 `.then().then().catch()`，形成链式结构 
- 返回值的种类
  - then 回调的返回值，表征了当前层级的异步任务的执行结果，决定了新 Promise 的状态和结果，有 4 种情况：
    1. **返回普通值**（数字、字符串、对象等）：新 Promise 会变成 fulfilled，结果就是这个返回值，会传给下一个 then。
    2. **返回另一个 Promise**：新 Promise 会跟随这个返回的 Promise，等它状态改变后再改变，实现异步串行。
    3. **抛出异常**：新 Promise 会变成 rejected，错误就是抛出的值，会被后续 catch 捕获。 
    4. **没有 return**：默认返回 `undefined`，新 Promise 变为 fulfilled，值为 undefined。
- 错误冒泡机制（状态坍缩）
  - 链式调用中，上一个 then 的返回值，会作为下一个 then 回调的参数传入。
  - 如果中间某一步返回 Promise，链条会「暂停」，等这个 Promise 完成后，再把结果往下传。
  - 这就是串行异步操作的原理：通过 return 新的 Promise，让异步操作按顺序执行。
- 链式调用中，任何一个环节发生错误（reject 或抛出异常），都会**沿着链条向后传递**，直到遇到第一个 `catch`。
  - 不需要在每个 then 后面都写错误处理，只需要在链条末尾写一个 catch，就能捕获前面所有步骤的错误。
  - 这就是统一错误处理的基础，解决了回调地狱中错误处理分散的问题。
