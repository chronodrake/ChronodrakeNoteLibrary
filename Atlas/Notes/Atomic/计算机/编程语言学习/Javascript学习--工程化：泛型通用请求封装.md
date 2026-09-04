---
topic: "工程化：泛型通用请求封装"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 工程化：泛型通用请求封装

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
