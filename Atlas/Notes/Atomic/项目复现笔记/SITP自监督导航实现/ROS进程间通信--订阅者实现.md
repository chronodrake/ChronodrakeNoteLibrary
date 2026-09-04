---
topic: "订阅者实现"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 订阅者实现

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class TopicSubscriberNode(Node):
    def __init__(self):
        super().__init__("topic_subscriber_node")
        
        # 1. 创建订阅者：4个核心参数
        self.subscriber = self.create_subscription(
            msg_type=String,          # 【1】消息类型：必须和发布者完全一致
            topic="my_topic_name",    # 【2】话题名：必须和发布者完全一致
            callback=self.data_callback,  # 【3】回调函数：收到数据后自动触发这个函数
            qos_profile=10            # 【4】QoS配置：必须和发布者兼容
        )

    def data_callback(self, msg):
        # 2. 在回调函数里处理数据
        self.get_logger().info(f"收到数据: {msg.data}")
        # 【这里写你的处理逻辑】：比如把msg.data拿去做推理
