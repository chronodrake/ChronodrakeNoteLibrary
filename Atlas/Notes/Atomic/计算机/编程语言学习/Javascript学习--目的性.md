---
topic: "目的性"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 目的性

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
