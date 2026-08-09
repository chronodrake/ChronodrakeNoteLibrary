---
topic: "Promise 与事件循环：微任务机制"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# Promise 与事件循环：微任务机制

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

1. 宏任务与微任务
JavaScript 把异步任务分成两类，执行优先级不同：
| 类型                    | 常见场景                                                     | 执行时机                                                   |
| :---------------------- | :----------------------------------------------------------- | :--------------------------------------------------------- |
| **宏任务（MacroTask）** | setTimeout、setInterval、DOM 事件、网络请求、script 整体代码 | 每轮事件循环执行一个                                       |
| **微任务（MicroTask）** | Promise.then/catch/finally、async/await、MutationObserver    | 当前宏任务的同步代码执行完后，下一个宏任务开始前，全部清空 |

 2. 执行优先级规则
1. 先执行当前所有**同步代码**
2. 同步代码执行完，**清空所有微任务队列**（按入队顺序全部执行完）
3. 微任务清空后，取下一个宏任务执行
4. 重复上述过程，这就是事件循环

3. 例子
```javascript
console.log('1 同步开始');

setTimeout(() => {
  console.log('2 setTimeout 宏任务');
}, 0);

Promise.resolve().then(() => {
  console.log('3 Promise 微任务1');
}).then(() => {
  console.log('4 Promise 微任务2');
});

console.log('5 同步结束');
```
**执行流分步解析**：
1. 同步执行：输出 `1 同步开始`
2. 遇到 setTimeout：交给定时器线程，0ms 后把回调加入宏任务队列
3. 遇到 Promise.resolve：立即成功，then 回调加入微任务队列
4. 同步执行：输出 `5 同步结束`
5. 同步代码全部完成，开始清空微任务队列：
   - 执行第一个 then，输出 `3 Promise 微任务1`，第二个 then 回调加入微任务队列
   - 执行第二个 then，输出 `4 Promise 微任务2`
6. 微任务清空，执行下一个宏任务：输出 `2 setTimeout 宏任务`

最终输出顺序：`1 → 5 → 3 → 4 → 2`

> **所有 Promise 回调都在同步代码之后、下一个宏任务之前执行**，微任务优先级远高于宏任务。

易错：

1. 避免嵌套 Promise
不要在 then 里面又写 new Promise 和回调，重新变回回调地狱：
```javascript
// 又嵌套了
getUser().then(user => {
  getOrder(user.id).then(order => {
    console.log(order);
  })
})

// return 出去，链式传递
getUser()
  .then(user => getOrder(user.id))
  .then(order => console.log(order))
```

2. 区分并行和串行
- **串行**：一个完成再执行下一个，用链式 then 依次 return Promise
- **并行**：所有同时执行，用 Promise.all
- 不要把可以并行的请求写成串行，会造成不必要的等待，拖慢性能。

 3. 错误处理原则
- 每条 Promise 链路末尾必须有 catch 兜底
- 业务错误和网络错误在 catch 中分类处理
- 不要在 catch 里吞掉错误不做任何处理，会导致问题无法排查

4. Promise 无法被真正取消
原生 Promise 一旦创建就会开始执行，无法中途取消。
- 取消请求的能力是由底层 API 提供的（比如 fetch 的 AbortController），不是 Promise 本身的能力。
- AbortController 的原理是：通过 signal 通知 fetch 中断请求，让 Promise 变为 rejected，并不是终止 Promise 本身。

---
