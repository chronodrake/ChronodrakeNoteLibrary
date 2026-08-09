---
topic: "错误处理机制"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 错误处理机制

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
