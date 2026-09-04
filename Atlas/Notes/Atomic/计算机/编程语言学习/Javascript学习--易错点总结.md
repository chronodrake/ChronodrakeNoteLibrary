---
topic: "易错点总结"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 易错点总结

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

1. **错误认知偏差**：误以为 HTTP 4xx/5xx 会触发 catch，实际上只有网络层故障才会 reject，必须手动通过 `response.ok` 判断业务成功
2. **请求体格式不匹配**：发送 JSON 时忘记 `JSON.stringify`，或设置了错误的 Content-Type，导致后端无法解析参数
3. **跨域 Cookie 丢失**：跨域请求需要携带 Cookie 时，必须设置 `credentials: 'include'`，否则浏览器不会自动携带
4. **类型断言过度信任**：TS 类型断言仅在编译期生效，不要假设后端返回一定符合类型定义，关键场景需补充运行时校验
5. **串行请求浪费性能**：多个无依赖的接口请求不要连续 await（串行），应使用 `Promise.all` 并行执行，大幅降低总耗时
6. **AbortController 复用问题**：一个 AbortSignal 只能使用一次，取消后不可复用，下次请求需要创建新的 controller 实例
