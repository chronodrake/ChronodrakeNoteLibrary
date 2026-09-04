---
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
date: 2026-08-08
---
# ROS进程间通信 · 主题地图

> [!source] 完整原文：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

## 原子笔记

- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--规约]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--概念]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--话题（Topic）：发布 - 订阅模式]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--服务（Service）：请求 - 响应模式]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--动作（Action）：带反馈的异步任务模式]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--相关概念]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--rcply程序的生命周期]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--1. 定义自定义节点类（继承自rclpy.Node）]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通信模式一：话题]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--发布者实现]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--导入标准消息类型（比如你的图像用sensor_msgs.msg.Image）]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--后面是通用的main函数，和前面模板一样]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--订阅者实现]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通用main函数]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通信模式二：服务]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--服务端实现]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--导入标准服务类型（自定义服务也可以，这里用示例）]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通用main函数--18]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--客户端实现]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通用main函数--20]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通信模式三：动作]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--动作的结构]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--动作服务端核心结构]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--动作客户端核心结构]]
- [[Atlas/Notes/Atomic/项目复现笔记/SITP自监督导航实现/ROS进程间通信--通信模式的选择]]
