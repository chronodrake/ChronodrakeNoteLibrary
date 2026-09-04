---
topic: "Response 响应对象"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# Response 响应对象

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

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
