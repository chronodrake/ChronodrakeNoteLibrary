---
topic: "动作服务端核心结构"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 动作服务端核心结构

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

class ActionServerNode(Node):
    def __init__(self):
        super().__init__("action_server_node")
        self._action_server = ActionServer(
            self,
            MyAction,  # 动作类型
            "my_action_name",
            self.execute_callback
        )

    def execute_callback(self, goal_handle):
        # 执行任务，定期发反馈
        feedback = MyAction.Feedback()
        result = MyAction.Result()
        # ... 任务逻辑 ...
        goal_handle.succeed()
        return result
