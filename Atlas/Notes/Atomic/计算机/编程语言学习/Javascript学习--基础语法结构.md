---
topic: "基础语法结构"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 基础语法结构

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

`fetch` 接收两个参数，返回值为 `Promise<Response>`，完全遵循 Promise 的状态规则与链式机制：
```javascript
fetch(url, options?)
  .then(response => { /* 处理响应对象 */ })
  .catch(error => { /* 仅捕获网络层错误 */ })
```
- `url`：目标请求地址，字符串类型
- `options`：可选配置对象，控制请求方法、头信息、请求体、跨域模式等
- 关键特性：**仅当网络连接失败、跨域被拦截、请求被取消时，Promise 才会进入 rejected 状态；HTTP 4xx/5xx 状态码均视为请求成功，不会触发 catch**
