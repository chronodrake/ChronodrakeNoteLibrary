---
topic: "请求参数类型约束"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 请求参数类型约束

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
