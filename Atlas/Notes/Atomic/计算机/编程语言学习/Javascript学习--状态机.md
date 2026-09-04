---
topic: "状态机"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# 状态机

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

- Promise 有且仅有三种状态

<div class="table-body-JE6MJT"><div class="mdbox-table-root table-container-s7xaQF" messageid="47482801566366466" pluginconfig="[object Object]" data-scroll-inline-overflow="false" data-scroll-inline-at-start="true" data-scroll-inline-start-overflow="false" data-scroll-inline-at-end="true" data-scroll-inline-end-overflow="false"><div class="table-scroll-container-OfUx5s mdbox-table-scroll-container"><div class="container-g0k90b"><table><thead><tr><th align="left">状态</th><th align="left">含义</th><th align="left">触发条件</th></tr></thead><tbody><tr><td align="left"><strong class="container-nB6Z1e">pending（进行中）</strong></td><td align="left">异步操作正在执行，还没有结果</td><td align="left">Promise 刚创建时的初始状态</td></tr><tr><td align="left"><strong class="container-nB6Z1e">fulfilled（已成功）</strong></td><td align="left">异步操作成功完成，有了结果值</td><td align="left">调用 <code>resolve(value)</code></td></tr><tr><td align="left"><strong class="container-nB6Z1e">rejected（已失败）</strong></td><td align="left">异步操作失败，有了失败原因</td><td align="left">调用 <code>reject(reason)</code> 或代码抛出异常</td></tr></tbody></table></div></div></div></div></div>

Promise 的状态改变是**单向、一次性**的：

- 只能从 `pending` → `fulfilled`，或者 `pending` → `rejected`
- 状态一旦改变，就永远凝固，不会再发生任何变化
- 后续无论再调用多少次 resolve/reject，都不会生效
