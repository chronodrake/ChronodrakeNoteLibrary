---
topic: "核心特性"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 核心特性

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- 基于 Promise 封装，天然支持链式调用与 async/await 语法
- 采用流式响应设计，可分块读取大数据，支持 JSON、文本、二进制等多种格式解析
- 严格遵循 HTTP 标准语义，完整支持请求头、请求体、跨域、缓存、认证等所有 HTTP 能力
- 配合 `AbortController` 原生支持请求取消，可灵活实现超时控制
- 默认不自动携带 Cookie、不自动处理业务错误，行为高度可配置、可预测
