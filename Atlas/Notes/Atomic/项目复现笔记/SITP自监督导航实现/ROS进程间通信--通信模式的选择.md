---
topic: "通信模式的选择"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 通信模式的选择

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

<table><thead><tr><th>需求</th><th>选哪种通信模式</th><th>理由</th></tr></thead><tbody><tr><td>高频连续流数据（如图像帧、传感器数据）</td><td><strong>话题（Topic）</strong></td><td>异步无阻塞，单向传输，解耦性最强，适合流数据</td></tr><tr><td>触发式短任务，需要明确结果（如 “启动模型”“设置参数”）</td><td><strong>服务（Service）</strong></td><td>同步双向，请求 - 响应闭环，逻辑简单</td></tr><tr><td>长时间运行的任务，需要看进度、可取消（如 “批量处理视频”）</td><td><strong>动作（Action）</strong></td><td>带反馈、可取消，专门为长任务设计</td></tr></tbody></table>
