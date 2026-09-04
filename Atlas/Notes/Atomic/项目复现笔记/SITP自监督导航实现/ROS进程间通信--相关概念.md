---
topic: "相关概念"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 相关概念

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

<table><thead><tr><th>名词</th><th>作用</th><th>类比</th></tr></thead><tbody><tr><td><strong>节点（Node）</strong></td><td>功能的载体，所有通信都在节点上进行</td><td>一个独立的 “小程序”</td></tr><tr><td><strong>话题（Topic）</strong></td><td>异步单向数据流，发布者发数据，订阅者收数据</td><td>“广播电台”：电台发节目，收音机听节目</td></tr><tr><td><strong>服务（Service）</strong></td><td>同步双向通信，客户端发请求，服务端回响应</td><td>“打电话”：你问问题，对方必须回答</td></tr><tr><td><strong>动作（Action）</strong></td><td>带反馈的异步任务，可取消、可看进度</td><td>“点外卖”：下单后能看配送进度，也能取消</td></tr><tr><td><strong>消息（Message）</strong></td><td>通信的数据结构，定义了传什么内容</td><td>“快递包裹的格式”</td></tr><tr><td><strong>回调函数（Callback）</strong></td><td>收到数据 / 请求后自动触发的函数</td><td>“快递到了自动给你打电话”</td></tr><tr><td><strong>执行器（Executor）</strong></td><td>调度回调函数的运行，默认单线程</td><td>“任务调度器”</td></tr></tbody></table>
