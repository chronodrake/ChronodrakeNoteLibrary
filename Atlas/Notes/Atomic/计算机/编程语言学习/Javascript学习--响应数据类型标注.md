---
topic: "响应数据类型标注"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 响应数据类型标注

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
