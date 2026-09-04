---
topic: "实现"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 实现

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

1. **创建 Promise，同步执行执行器**

执行 `new Promise(executor)` 时，`executor` 函数会**立即同步执行**，里面的同步代码会立刻运行。

同时，Promise 初始状态为 `pending`，`resolve` 和 `reject` 是两个内置函数，作为参数传入执行器。

2. **异步操作进行，主线程继续往下走**

执行器里的异步代码（比如定时器、网络请求）会交给浏览器 / 运行时处理，主线程不会等待，继续执行后续的同步代码。

3. **异步操作完成，改变 Promise 状态**

异步操作完成后，调用 `resolve(value)` 或 `reject(reason)`：

- Promise 状态从 pending 变为 fulfilled /rejected
- 结果值 / 错误原因会被保存在 Promise 内部
- 状态一旦改变，永久凝固

4. **回调函数进入微任务队列**

状态改变后，对应的 `then` / `catch` 回调不会立即执行，而是会被加入**微任务队列**，等待当前同步代码全部执行完之后再执行。

5. **同步代码执行完毕，清空微任务队列**

主线程执行完所有同步代码后，会去微任务队列里按顺序执行等待的回调，把结果 / 错误传给回调函数。
