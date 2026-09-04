---
topic: "GET 请求"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# GET 请求

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
