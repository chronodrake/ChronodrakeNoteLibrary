---
topic: "静态函数"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 静态函数

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

1.  Promise.resolve(value)

- **设计目的**：快速创建一个 fulfilled 状态的 Promise。
- **执行流**：直接返回成功状态的 Promise，结果就是传入的 value。
- **常见场景**：把普通值包装成 Promise、统一返回格式、快速返回成功结果。
- 特殊情况：如果传入的本身就是 Promise，会原样返回；如果传入的是 thenable 对象（有 then 方法），会跟随它的状态。

2.  Promise.reject(reason)

- **设计目的**：快速创建一个 rejected 状态的 Promise。
- **执行流**：直接返回失败状态的 Promise，错误原因就是传入的 reason。
- **常见场景**：手动抛出可捕获的错误、测试错误处理逻辑。

 3.  Promise.all(promiseArray)

- **设计目的**：**并行执行**多个异步任务，等待全部成功后统一返回结果；只要有一个失败，整体就失败。

- 执行流

  ：

  1. 接收一个 Promise 数组，所有 Promise 同时启动执行
  2. 内部维护成功计数器和结果数组，顺序和输入数组一致
  3. 每成功一个，计数器 +1，把结果存入对应位置
  4. 全部成功：整体 resolve，返回按顺序排列的结果数组
  5. 任意一个失败：整体立即 reject，返回第一个失败的错误，忽略其他任务的结果

- **典型场景**：页面初始化同时请求多个接口，全部返回后再渲染页面。

4.  Promise.race(promiseArray)

- **设计目的**：多个 Promise 竞速，**第一个完成的**的状态就是整体最终状态，无论成功失败。
- 执行流：
  1. 所有 Promise 同时启动
  2. 只要有一个 Promise 状态改变（成功 / 失败），整体就立即采用这个状态和结果
  3. 其他 Promise 还会继续执行，但结果会被忽略

```javascript
// 超时控制例子
function requestWithTimeout(url, timeout = 3000) {
  return Promise.race([
    fetch(url),
    new Promise((_, reject) => 
      setTimeout(() => reject(new Error('请求超时')), timeout)
    )
  ])
}
```

 5.  Promise.allSettled(promiseArray)

- **设计目的**：等待所有 Promise 都结束（无论成功失败），返回每个任务的详细结果。

- 执行流

  ：

  1. 所有 Promise 并行执行
  2. 等全部都状态改变后，整体 resolve，返回一个对象数组
  3. 每个对象包含 `status`（fulfilled/rejected）和 `value`/`reason`

- **典型场景**：批量操作（批量上传、批量导入），需要知道每个任务的成功 / 失败状态，做统计和重试。

6.  Promise.any(promiseArray)

- **设计目的**：只要有**一个成功**，整体就成功；全部都失败，整体才失败。和 Promise.all 完全相反。

- 执行流

  ：

  1. 所有 Promise 并行执行
  2. 第一个成功的 Promise 出现，整体立即 resolve 它的结果
  3. 全部都失败，整体 reject，返回一个 AggregateError 汇总所有错误

- **典型场景**：从多个备用源请求资源，只要有一个成功就可用，比如多 CDN 资源加载。
