---
topic: "POST 请求"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# POST 请求

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
