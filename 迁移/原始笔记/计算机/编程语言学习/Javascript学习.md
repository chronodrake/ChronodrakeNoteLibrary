# Javascript与TypeSricpt学习

## 易错点

### JS函数传参

JS函数传参采用非常非常非常神笔的按值传参，即所有传参都是栈上的引用。

对于一个JS对象来说，JavaScript传的是这个在堆内存的储存的栈内存上的对象的拷贝=》创建实参的副本传递给函数的形参

然后这个形参如果被赋值一个新对象就只是把这个副本的地址重新修改了一下，更改属性才能更改其本值

箭头函数记得加



## 设计相关概念

### Promise

#### 目的性

- JavaScript 是**单线程**语言，同一时间只能执行一段代码。如果遇到耗时操作（网络请求、文件读取、定时器）（显然JavaScript经常遇到这些东西），线程会被阻塞，页面直接卡死。
  - **解决方案**：将耗时操作交给浏览器 / 运行时的其他线程处理，主线程继续往下执行，耗时操作完成后，再通过**回调函数**通知主线程处理结果（异步）
- 早期所有异步操作都靠回调函数处理，当多个异步操作有先后依赖时，代码会层层嵌套，形成「回调地狱（Callback Hell）」：

```javascript
// 例子：先登录，再获取用户信息，再获取用户订单
ajaxLogin(username, password, function(res) {
  getUserInfo(res.userId, function(user) {
    getOrderList(user.id, function(orders) {
      getOrderDetail(orders[0].id, function(detail) {
        // 继续嵌套...
        console.log(detail);
      }, function(err) { console.log('获取订单详情失败', err) })
    }, function(err) { console.log('获取订单失败', err) })
  }, function(err) { console.log('获取用户信息失败', err) })
}, function(err) { console.log('登录失败', err) })
```

代码层层嵌套，可读性极差，维护成本极高

错误处理分散在每一层，无法统一捕获

很难做并行、重试、超时等复杂异步逻辑

代码横向膨胀，不符合正常的从上到下的阅读习惯

-  为了解决这些问题，我们引入了**Promise**这个概念
- Promise 就是为了解决回调地狱而诞生的异步编程标准，核心目的有三个：
  1. **扁平化异步代码**：用链式调用替代嵌套，让异步代码结构和同步代码接近
  2. **统一异步标准**：所有异步操作都遵循同一套接口规范，方便组合和封装
  3. **统一错误处理**：通过链式的 `catch` 统一捕获链路中所有异步错误
  4. **支持组合能力**：提供并行、竞速、批量处理等高级异步操作能力

#### 结构

- Promise字面意思就是一个承诺，Promise是一个承诺对象
- 用于解决带副作用的异步问题
  - **Promise 就是 JavaScript 里的「异步错误处理 Monad」**（尽管这个定义并不是特别严谨）

Promise 是一个**表示异步操作最终结果的对象**，它像一个「承诺」：承诺现在开始执行一个异步任务，未来会返回成功或失败的结果。

- 不是用来替代回调，而是对回调做了标准化的封装，让异步逻辑可组合、可链式调用。

  所有现代异步 API（fetch、axios、fs.promises、数据库操作）都基于 Promise 封装。

##### 状态机

- Promise 有且仅有三种状态

<div class="table-body-JE6MJT"><div class="mdbox-table-root table-container-s7xaQF" messageid="47482801566366466" pluginconfig="[object Object]" data-scroll-inline-overflow="false" data-scroll-inline-at-start="true" data-scroll-inline-start-overflow="false" data-scroll-inline-at-end="true" data-scroll-inline-end-overflow="false"><div class="table-scroll-container-OfUx5s mdbox-table-scroll-container"><div class="container-g0k90b"><table><thead><tr><th align="left">状态</th><th align="left">含义</th><th align="left">触发条件</th></tr></thead><tbody><tr><td align="left"><strong class="container-nB6Z1e">pending（进行中）</strong></td><td align="left">异步操作正在执行，还没有结果</td><td align="left">Promise 刚创建时的初始状态</td></tr><tr><td align="left"><strong class="container-nB6Z1e">fulfilled（已成功）</strong></td><td align="left">异步操作成功完成，有了结果值</td><td align="left">调用 <code>resolve(value)</code></td></tr><tr><td align="left"><strong class="container-nB6Z1e">rejected（已失败）</strong></td><td align="left">异步操作失败，有了失败原因</td><td align="left">调用 <code>reject(reason)</code> 或代码抛出异常</td></tr></tbody></table></div></div></div></div></div>

Promise 的状态改变是**单向、一次性**的：

- 只能从 `pending` → `fulfilled`，或者 `pending` → `rejected`
- 状态一旦改变，就永远凝固，不会再发生任何变化
- 后续无论再调用多少次 resolve/reject，都不会生效

##### 实现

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

###### 链式调用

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

###### 错误处理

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

###### 静态函数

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



##### Promise 与事件循环：微任务机制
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

##### ES7新标准async / await 语法糖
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

#### 实例

- fetch的API请求，返回一个Promise对象，封装了一系列的上下文

```javascript
const url = "https://api.apimart.ai/v1/images/generations";

const payload = {
  model: "gpt-image-2",
  prompt: "一只橘猫坐在窗台上看夕阳，水彩画风格",
  n: 1,
  size: "16:9",
  resolution: "2k"
};

const headers = {
  "Authorization": "Bearer <token>",
  "Content-Type": "application/json"
};

fetch(url, {
  method: "POST",
  headers: headers,
  body: JSON.stringify(payload)
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

- 可以把多重链式的副作用进行打包和封装，将嵌套展平为链式（**与Haskell的单子相同的设计思路**）

### Fetch API

#### 设计目的性
- 是 W3C 标准化的现代 HTTP 请求 API，作为 XMLHttpRequest 的官方替代方案，原生基于 Promise 实现，完全适配 JavaScript 异步编程范式
- 核心设计目标：
  1. **统一异步请求接口**：用 Promise 替代回调式的 XHR，从根源解决回调嵌套问题，和现代异步生态（async/await、错误捕获）无缝衔接
  2. **更细粒度的控制能力**：支持请求/响应流处理、自定义请求头、跨域策略、缓存策略、请求取消等高级能力，控制权完全交给开发者
  3. **同构化标准**：浏览器与 Node.js（18+ 版本）原生支持，降低前后端请求逻辑的迁移与复用成本
  4. **贴合 RESTful 语义**：完整支持 GET/POST/PUT/DELETE/PATCH 等所有 HTTP 方法，完全匹配现代接口开发规范
- 本质上是 Promise 范式在网络请求场景的工程化落地，和 Haskell 单子的「封装上下文、链式组合」设计思想完全同源

#### 核心特性
- 基于 Promise 封装，天然支持链式调用与 async/await 语法
- 采用流式响应设计，可分块读取大数据，支持 JSON、文本、二进制等多种格式解析
- 严格遵循 HTTP 标准语义，完整支持请求头、请求体、跨域、缓存、认证等所有 HTTP 能力
- 配合 `AbortController` 原生支持请求取消，可灵活实现超时控制
- 默认不自动携带 Cookie、不自动处理业务错误，行为高度可配置、可预测

#### JavaScript 语法与实现
##### 基础语法结构
`fetch` 接收两个参数，返回值为 `Promise<Response>`，完全遵循 Promise 的状态规则与链式机制：
```javascript
fetch(url, options?)
  .then(response => { /* 处理响应对象 */ })
  .catch(error => { /* 仅捕获网络层错误 */ })
```
- `url`：目标请求地址，字符串类型
- `options`：可选配置对象，控制请求方法、头信息、请求体、跨域模式等
- 关键特性：**仅当网络连接失败、跨域被拦截、请求被取消时，Promise 才会进入 rejected 状态；HTTP 4xx/5xx 状态码均视为请求成功，不会触发 catch**

##### 常用请求写法
###### GET 请求
默认请求方法，用于获取资源，参数通过 URL 查询字符串传递。
基础写法：
```javascript
// Promise 链式写法
fetch('https://api.example.com/users')
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error('请求失败：', err))

// async/await 写法（现代开发主流）
async function getUsers() {
  try {
    const response = await fetch('https://api.example.com/users')
    if (!response.ok) throw new Error(`HTTP错误：${response.status}`)
    const data = await response.json()
    return data
  } catch (err) {
    console.error('请求失败：', err.message)
  }
}
```
带查询参数：推荐使用 `URLSearchParams` 自动拼接，规避手动拼接的编码与格式错误：
```javascript
const params = new URLSearchParams({
  page: 1,
  size: 10,
  keyword: 'test'
})
const res = await fetch(`https://api.example.com/users?${params}`)
```

###### POST 请求
用于提交数据，需要指定请求方法与对应格式的请求体。
提交 JSON 数据（最常用）：
```javascript
async function addUser() {
  const res = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer your_token_here' // Token 鉴权
    },
    body: JSON.stringify({
      username: 'zhangsan',
      age: 20
    })
  })
  return await res.json()
}
```
提交 FormData（文件上传场景）：无需手动设置 Content-Type，浏览器会自动补充 boundary 标识
```javascript
const formData = new FormData()
formData.append('username', 'zhangsan')
formData.append('avatar', fileInput.files[0])

const res = await fetch('https://api.example.com/upload', {
  method: 'POST',
  body: formData
})
```
URL 编码表单提交：
```javascript
const res = await fetch('https://api.example.com/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded'
  },
  body: new URLSearchParams({
    username: 'admin',
    password: '123456'
  })
})
```

##### Response 响应对象
请求成功后拿到的标准响应对象，包含响应元信息与响应体读取方法：
- 核心属性
  | 属性         | 类型         | 作用                                               |
  | :----------- | :----------- | :------------------------------------------------- |
  | `ok`         | boolean      | 状态码为 2xx 时返回 true，是判断业务成功的核心标识 |
  | `status`     | number       | HTTP 状态码，如 200、401、404、500                 |
  | `statusText` | string       | 状态码对应的文本描述                               |
  | `headers`    | Headers 对象 | 响应头集合，通过 `get(key)` 读取对应字段           |
- 核心方法（均返回 Promise）
  - `res.json()`：解析响应体为 JavaScript 对象，对应接口返回 JSON 的场景
  - `res.text()`：解析响应体为纯文本字符串
  - `res.blob()`：解析为二进制 Blob 对象，用于图片、文件下载
  - `res.formData()`：解析为 FormData 对象
  - `res.arrayBuffer()`：解析为二进制数组缓冲区，用于处理二进制流

##### 错误处理机制
Fetch 的错误分为两类，必须分层处理，这是最常见的易错点：
1. **网络层错误**：断网、域名解析失败、跨域拦截、请求被取消，Promise 直接 reject，进入 catch
2. **业务层错误**：HTTP 4xx/5xx 状态码，Promise 正常 resolve，需要手动通过状态码判断
完整错误处理封装示例：
```javascript
async function request(url, options = {}) {
  try {
    const res = await fetch(url, options)
    // 处理 HTTP 业务错误
    if (!res.ok) {
      const errInfo = await res.json().catch(() => ({}))
      throw new Error(errInfo.message || `请求失败：${res.status}`)
    }
    return await res.json()
  } catch (err) {
    // 区分请求取消与普通错误
    if (err.name === 'AbortError') {
      console.log('请求已被主动取消')
    } else {
      console.error('请求异常：', err.message)
    }
    throw err // 向外抛出错误，交由业务层二次处理
  }
}
```

##### 进阶：请求取消与超时控制
配合 `AbortController` 实现请求中断，结合 `Promise.race` 实现超时控制，和 Promise 静态方法的知识点完全呼应：
```javascript
function fetchWithTimeout(url, options = {}, timeout = 5000) {
  const controller = new AbortController()
  const signal = controller.signal
  
  // 超时后触发取消
  const timer = setTimeout(() => controller.abort(), timeout)
  
  return fetch(url, {
    ...options,
    signal
  }).finally(() => clearTimeout(timer))
}

// 使用
try {
  const data = await fetchWithTimeout('https://api.example.com/data', {}, 3000)
} catch (err) {
  if (err.name === 'AbortError') console.log('请求超时')
}
```

#### TypeScript 类型化实践
TS 不会改变 Fetch 的原生 API，核心价值是为请求参数、响应数据添加静态类型约束，在编译阶段规避字段拼写错误、类型不匹配问题。

##### 响应数据类型标注
最基础的用法：先定义数据接口，解析后通过类型断言标注类型，获得代码提示与类型校验。
```typescript
// 定义业务数据接口
interface User {
  id: number
  username: string
  email: string
  createTime: string
}

// 定义通用响应包装结构
interface ApiResponse<T> {
  code: number
  message: string
  data: T
}

async function getUserById(userId: number): Promise<User> {
  const res = await fetch(`https://api.example.com/users/${userId}`)
  if (!res.ok) throw new Error(`请求失败：${res.status}`)
  
  // 类型断言：告知 TS 解析后的数据结构
  const result = await res.json() as ApiResponse<User>
  
  if (result.code !== 200) throw new Error(result.message)
  return result.data // 自动获得 User 类型的代码提示
}
```
> 注意：`as` 仅为编译期类型断言，运行时不会校验真实数据结构；若后端返回字段与定义不符，运行时仍会出错。生产级场景可搭配 zod 等库做运行时校验。

##### 请求参数类型约束
为请求体参数定义类型，在传参阶段就校验字段合法性：
```typescript
interface CreateUserParams {
  username: string
  password: string
  age?: number // 可选字段
}

async function createUser(params: CreateUserParams): Promise<User> {
  const res = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(params) // params 受类型约束，缺字段/错字段编译时报错
  })
  const result = await res.json() as ApiResponse<User>
  return result.data
}
```

##### 工程化：泛型通用请求封装
实际项目中会封装通用请求函数，通过泛型适配任意返回类型，统一处理鉴权、错误、超时等通用逻辑：
```typescript
// 通用响应结构
interface BaseResponse<T = any> {
  code: number
  message: string
  data: T
}

// 扩展请求配置类型，继承原生 RequestInit
interface RequestOptions extends RequestInit {
  withToken?: boolean
  timeout?: number
}

/**
 * 通用 Fetch 封装
 * @param url 请求地址
 * @param options 请求配置
 * @returns 业务数据 data
 */
async function request<T = any>(url: string, options: RequestOptions = {}): Promise<T> {
  const { timeout = 10000, withToken = true, ...fetchOptions } = options
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), timeout)

  // 统一注入请求头
  const headers = new Headers(fetchOptions.headers)
  if (withToken) {
    const token = localStorage.getItem('token')
    if (token) headers.set('Authorization', `Bearer ${token}`)
  }
  if (!headers.has('Content-Type') && fetchOptions.body && !(fetchOptions.body instanceof FormData)) {
    headers.set('Content-Type', 'application/json')
  }

  try {
    const res = await fetch(url, {
      ...fetchOptions,
      headers,
      signal: controller.signal
    })

    // 统一处理 HTTP 状态码
    if (!res.ok) {
      if (res.status === 401) {
        // Token 过期统一跳转登录
        window.location.href = '/login'
      }
      throw new Error(`HTTP ${res.status}: ${res.statusText}`)
    }

    const result = await res.json() as BaseResponse<T>
    // 统一处理业务状态码
    if (result.code !== 200) {
      throw new Error(result.message || '业务请求失败')
    }

    return result.data
  } catch (err) {
    if (err instanceof Error && err.name === 'AbortError') {
      throw new Error('请求超时')
    }
    throw err
  } finally {
    clearTimeout(timer)
  }
}

// 使用示例：传入泛型自动获得返回值类型
interface Article {
  id: number
  title: string
  content: string
}

async function getArticleList() {
  const data = await request<Article[]>('/api/articles', { method: 'GET' })
  return data
}
```

#### 易错点总结
1. **错误认知偏差**：误以为 HTTP 4xx/5xx 会触发 catch，实际上只有网络层故障才会 reject，必须手动通过 `response.ok` 判断业务成功
2. **请求体格式不匹配**：发送 JSON 时忘记 `JSON.stringify`，或设置了错误的 Content-Type，导致后端无法解析参数
3. **跨域 Cookie 丢失**：跨域请求需要携带 Cookie 时，必须设置 `credentials: 'include'`，否则浏览器不会自动携带
4. **类型断言过度信任**：TS 类型断言仅在编译期生效，不要假设后端返回一定符合类型定义，关键场景需补充运行时校验
5. **串行请求浪费性能**：多个无依赖的接口请求不要连续 await（串行），应使用 `Promise.all` 并行执行，大幅降低总耗时
6. **AbortController 复用问题**：一个 AbortSignal 只能使用一次，取消后不可复用，下次请求需要创建新的 controller 实例



## 语法与实现相关概念

### 变量声明：let 与 const
> TypeScript 完全兼容 JavaScript 的变量声明规则，`let` / `const` 的语法、作用域、生命周期在 JS 和 TS 中完全一致；TS 仅在此基础上增加了类型注解能力，以及专属的类型导入语法。

#### 设计目的性
- 为了替代传统 `var` 声明的种种缺陷（函数级作用域、变量提升、可重复声明、全局污染），提供更严谨、更符合直觉的变量声明机制。
- `let` 用于声明**值会发生变化**的变量，提供块级作用域的可变引用。
- `const` 用于声明**引用不可变**的常量，从语法层面强制保证变量的指向不被修改，增强代码可读性、可维护性，减少意外赋值的 Bug。
- 两者共同构成了现代 JS/TS 的标准变量声明方案，生产级代码中已全面替代 `var`。

#### 核心共性（let/const 共同规则）
1. **块级作用域**
   仅在声明它的**代码块**（`{ }` 包裹的区域）内有效，比如 `if`、`for`、`while`、函数体、独立代码块。外部无法访问块内声明的变量，从根源避免了变量污染。
   ```javascript
   if (true) {
     let a = 10;
     const b = 20;
   }
   console.log(a); // 报错：a is not defined
   ```

2. **不存在变量提升（搭配暂时性死区）**
   不允许在声明语句之前访问变量，强制“先声明、后使用”的编码规范，避免隐性逻辑错误。

3. **不允许重复声明**
   同一个作用域内，不能用 `let`/`const` 重复声明同名变量，重复声明会直接报语法错误，避免命名冲突。
   ```javascript
   let num = 1;
   let num = 2; // 报错：Identifier 'num' has already been declared
   ```

4. **不挂载全局对象**
   在全局作用域声明时，不会像 `var` 一样挂载到 `window`（浏览器）/ `global`（Node）全局对象上，避免全局命名空间污染。

#### 核心区别
| 对比维度     | let                                      | const                                               |
| :----------- | :--------------------------------------- | :-------------------------------------------------- |
| **赋值时机** | 声明时可以不赋值，默认值为 `undefined`   | 声明时**必须立即赋值**，否则直接报错                |
| **重新赋值** | 可以多次修改、重新赋值                   | 不允许重新赋值，变量的内存引用地址不可改变          |
| **适用场景** | 循环计数器、临时变量、值会动态变化的变量 | 常量、配置项、函数表达式、对象/数组引用、导入的模块 |

#### 易错点
1. **const 的“不可变”是引用不可变，不是值不可变**
   这是最高频的误区：`const` 只保证变量指向的内存地址不变。如果声明的是对象、数组、函数等**引用类型**，修改它的内部属性、元素、方法是完全合法的，因为引用地址没有变。
   ```javascript
   const user = { name: '张三' };
   user.name = '李四'; // ✅ 合法，修改属性，引用地址没变
   user = { name: '王五' }; // ❌ 报错，重新赋值，改变了引用地址
   ```

2. **for 循环中的作用域差异**
   `for` 循环中用 `let` 声明计数器，每次循环都会生成一个独立的块级作用域，闭包能拿到正确的循环值；而 `var` 会因为共享同一个变量，出现经典的循环闭包问题。
   ```javascript
   // let：输出 0 1 2
   for (let i = 0; i < 3; i++) {
     setTimeout(() => console.log(i), 0);
   }
   // var：输出 3 3 3（变量共享，循环结束后才执行定时器）
   ```

---

### 作用域与变量生命周期
#### 设计目的性
作用域是 JS 引擎管理变量可见范围与存活时间的核心机制，核心目标：
- 隔离不同代码块的变量，避免命名冲突
- 控制变量的创建与销毁时机，合理回收内存
- 配合词法作用域规则，保证代码执行逻辑的可预测性

#### 作用域分类
1. **全局作用域**
   代码最外层的作用域，在整个程序运行期间都有效，页面关闭/程序退出时才销毁。全局变量可以被任意内层作用域访问，滥用会导致全局污染。

2. **函数作用域**
   仅在函数内部有效，函数执行完毕后，作用域内未被引用的变量会被垃圾回收。`var` 只有函数级作用域，没有块级作用域。

3. **块级作用域**
   由 `{ }` 包裹的代码块形成独立作用域，`let`/`const`/`class` 都支持块级作用域。`if`、`for`、`switch`、单独的代码块都会生成块级作用域。

4. **模块作用域**
   ES Module 规范中，每个 `.js`/`.ts` 文件都是独立的模块，文件顶层的变量、函数仅在本文件内可见，不会泄漏到全局。这是现代前端项目的默认作用域隔离方案。

#### 变量完整生命周期
结合 JS 执行上下文，一个变量从创建到销毁分为三个阶段：
1. **创建阶段**
   进入对应作用域时，JS 引擎先扫描所有声明，为变量分配内存空间：
   - `var`：创建同时初始化为 `undefined`，所以可以在声明前访问（变量提升）
   - `let`/`const`：仅创建，不做初始化，进入「暂时性死区」

2. **执行阶段**
   代码执行到声明语句时：
   - `let`：完成初始化，若有赋值则写入值，无赋值则为 `undefined`
   - `const`：初始化 + 赋值同步完成
   此后变量可以正常访问、修改（let）。

3. **销毁阶段**
   作用域执行完毕后，没有被外部引用的变量会被 JS 垃圾回收机制标记并回收内存。
   - 如果变量被闭包、定时器、事件监听等外部引用，会持续存活，直到引用解除。

#### 暂时性死区（TDZ, Temporal Dead Zone）
- **定义**：在块级作用域内，从作用域开始到变量声明语句之间的区域，就是该变量的暂时性死区。在死区内访问变量会直接抛出 `ReferenceError`。
- **设计目的**：从语法层面强制“先声明后使用”，避免变量提升带来的逻辑混乱，减少隐性 Bug。
- **本质**：`let`/`const` 并非完全没有提升，它们的「创建阶段」提升到了块顶部，但「初始化阶段」没有提升，因此声明前无法访问。
  ```javascript
  {
    // 暂时性死区开始
    console.log(num); // 报错：Cannot access 'num' before initialization
    let num = 10; // 死区结束，变量初始化完成
  }
  ```

#### 作用域链与词法作用域
1. **词法作用域（静态作用域）**
   JS 采用词法作用域：变量的作用域在**代码书写阶段**就已经确定，和函数执行的位置无关，只和定义的位置有关。

2. **作用域链**
   访问一个变量时，JS 引擎的查找规则：
   - 先在**当前作用域**查找，找到就直接使用
   - 找不到就向上一层**父级作用域**查找
   - 一直追溯到全局作用域，全局也找不到则报 `is not defined` 错误
   这个逐层向上的查找链路就是作用域链。

> 延伸：闭包的本质就是利用作用域链规则，让内层函数可以访问外层函数作用域的变量；即使外层函数执行完毕，只要内层函数还被引用，外层变量就不会被回收。

---

### 模块化：包的导入与导出（ES Module）
#### 设计目的性
- 解决大型项目的代码拆分、复用、命名冲突问题：将代码按功能拆分到独立文件（模块）中，每个模块有独立作用域，通过导入/导出实现代码复用。
- ES Module（ESM）是 ES6 推出的**官方标准化模块化方案**，浏览器、Node.js、TS 原生支持，全面替代了早期的 CommonJS、AMD 等非标准方案。
- 支持静态分析：编译阶段就能确定导入导出关系，方便 Tree-Shaking（摇树优化）、按需打包，减小产物体积。

#### 模块导出（export）
导出是模块对外暴露内容的唯一方式，分为两类：

##### 1. 命名导出
一个模块可以有多个命名导出，导入时名称必须和导出名称严格对应。
```javascript
// 方式1：声明时直接导出
export const BASE_URL = 'https://api.example.com';
export function getUser(id) {
  return fetch(`${BASE_URL}/users/${id}`);
}

// 方式2：统一批量导出
const add = (a, b) => a + b;
const reduce = (a, b) => a - b;
export { add, reduce };
```

##### 2. 默认导出
一个模块**只能有一个**默认导出，代表模块的主要输出，导入时可以自定义名称，不需要加花括号。
```javascript
// 导出函数、对象、类都可以
export default function request(url, options) {
  return fetch(url, options);
}

// 也可以导出对象
export default {
  name: 'utils',
  version: '1.0.0'
};
```

> 命名导出和默认导出可以在同一个模块中共存。

#### 模块导入（import）
对应导出规则，有多种导入方式：

##### 1. 命名导入
对应命名导出，必须用大括号包裹，名称与导出完全一致。
```javascript
import { BASE_URL, getUser } from './api.js';
```

##### 2. 重命名导入
用 `as` 关键字修改导入后的名称，解决命名冲突问题。
```javascript
import { add as addNumber } from './math.js';
```

##### 3. 默认导入
对应默认导出，不需要大括号，名称可以完全自定义。
```javascript
import request from './request.js';
```

##### 4. 整体命名空间导入
将模块所有导出内容挂载到一个对象上，统一访问。
```javascript
import * as mathUtils from './math.js';
mathUtils.add(1, 2);
mathUtils.reduce(5, 3);
```

##### 5. 副作用导入
只执行模块代码，不导入任何具体内容，常用于引入全局样式、全局初始化逻辑。
```javascript
import './global.css';
import './init.js';
```

##### 6. 动态导入（`import()`）
函数形式的动态导入，返回一个 Promise，可以在运行时按需加载模块，常用于路由懒加载、按需加载重型模块。
```javascript
// 点击按钮时才加载模块
button.addEventListener('click', async () => {
  const heavyModule = await import('./heavy-module.js');
  heavyModule.run();
});
```

#### TypeScript 扩展：类型导入导出
TS 在 ESM 基础上，增加了专门的类型导入语法，用于导入接口、类型别名等纯类型内容：
```typescript
// 导出类型
export interface User {
  id: number;
  username: string;
}
export type UserRole = 'admin' | 'user';

// 专门导入类型，编译后会被完全移除，不产生运行时代码
import type { User, UserRole } from './types';
```
- **设计目的**：清晰区分「值导入」和「类型导入」，减少打包体积，规避部分编译边界问题。
- TS 也支持普通 import 导入类型，但 `import type` 是更规范的写法，也是生产级项目的标准实践。

#### 易错点
1. **混淆命名导出与默认导入**：命名导入必须加花括号，默认导入不加；搞反语法会直接报导入错误。
2. **本地模块路径遗漏前缀**：导入本地文件必须写相对路径前缀 `./`、`../`，不写前缀会被识别为 `node_modules` 中的第三方包。
3. **模块单例特性**：同一个模块被多次导入，只会执行一次模块代码，后续导入复用同一个导出实例，不会重复初始化。
4. **静态导入必须在顶层**：普通 `import` 语句只能写在文件顶层，不能写在 `if`、函数内部；条件加载必须用动态 `import()`。
5. **循环引用问题**：A 导入 B，B 又导入 A，会导致模块执行异常，设计模块依赖关系时应避免循环引用。

