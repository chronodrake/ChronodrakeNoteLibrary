---
topic: "错误处理"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 错误处理

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- 错误处理机制：

  1. then 的第二个参数

  `then(onFulfilled, onRejected)` 的第二个参数是失败回调，只能捕获**当前 Promise** 的错误，捕获不了 then 回调内部抛出的错误。

  ```javascript
  promise.then(
    res => { throw new Error('then内部出错') },
    err => console.log(err) // 捕获不到上面的错误
  )
  ```

  2. catch 方法

  `.catch(onRejected)` 本质是 `.then(null, onRejected)` 的语法糖，但它能捕获**前面整条链路**上的所有错误，包括：

  - Promise 本身的 reject
  - 前面所有 then 回调里抛出的同步错误
  - 返回的 Promise 的失败

  3. finally 方法

       `.finally(onFinally)` 无论 Promise 成功还是失败，都会执行。设计目的：做清理工作，比如关闭加载动画、关闭连接、释放资源。不接收任何参数，不知道 Promise 是成功还是失败；不会改变 Promise 的状态和结果，会把值原样透传给后面的 then/catch。
