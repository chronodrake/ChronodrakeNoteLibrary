---
topic: "动作客户端核心结构"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 动作客户端核心结构

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

class ActionClientNode(Node):
    def __init__(self):
        super().__init__("action_client_node")
        self._action_client = ActionClient(self, MyAction, "my_action_name")
        # 发送目标、接收反馈、取消任务...
```
