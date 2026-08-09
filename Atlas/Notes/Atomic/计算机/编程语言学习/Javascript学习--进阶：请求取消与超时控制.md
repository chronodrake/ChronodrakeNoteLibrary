---
topic: "进阶：请求取消与超时控制"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 进阶：请求取消与超时控制

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
