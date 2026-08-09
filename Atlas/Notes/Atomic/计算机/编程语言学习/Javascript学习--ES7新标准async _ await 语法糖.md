---
topic: "ES7新标准async / await 语法糖"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# ES7新标准async / await 语法糖

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

async/await 是 ES7 推出的 Promise 语法糖，目的是让异步代码写起来和同步代码几乎一样，进一步提升可读性。

1. async 函数
- 在函数前加 `async` 关键字，函数就变成异步函数
- 本质：函数的返回值会自动包装成 Promise，return 的值就是 Promise 成功的结果，抛出的错误就是 Promise 失败的原因
- 只有 async 函数内部才能使用 await 关键字

2. await 关键字
- 作用：等待一个 Promise 完成，返回它的成功结果
- 执行逻辑：
  1. 遇到 await，会暂停当前 async 函数的执行，等待后面的 Promise 状态改变
  2. 等待期间，主线程不会阻塞，会继续执行函数外面的同步代码
  3. Promise 成功：await 返回结果值，函数继续往下执行
  4. Promise 失败：await 会抛出错误，需要用 try/catch 捕获
- 本质：await 后面的代码，相当于放到了 Promise.then 的回调里，属于微任务。

3. 错误处理
async/await 用 `try/catch` 捕获错误，完全等同于 Promise 的 catch：
```javascript
async function getData() {
  try {
    const user = await getUser();
    const orders = await getOrderList(user.id);
    console.log(orders);
  } catch (err) {
    console.log('统一捕获错误：', err);
  }
}
```

4. 并行处理
await 默认是串行的，如果要并行，先用 Promise.all 包装，再 await：
```javascript
async function initPage() {
  // 并行执行，同时请求
  const [user, goods, banner] = await Promise.all([
    getUser(),
    getGoods(),
    getBanner()
  ]);
}
```

记得能并行就并行！
