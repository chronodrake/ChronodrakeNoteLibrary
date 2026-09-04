---
topic: "导入标准消息类型（比如你的图像用sensor_msgs.msg.Image）"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 导入标准消息类型（比如你的图像用sensor_msgs.msg.Image）

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

from std_msgs.msg import String  # 这里用最简单的String做演示

class TopicPublisherNode(Node):
    def __init__(self):
        super().__init__("topic_publisher_node")
        
        # 1. 创建发布者：3个核心参数
        self.publisher = self.create_publisher(
            msg_type=String,          # 【1】消息类型：要传什么格式的数据
            topic="my_topic_name",    # 【2】话题名：全局唯一的“频道名”，发布者和订阅者必须完全一致
            qos_profile=10            # 【3】QoS配置：简单场景用数字（队列深度），复杂场景用QoSProfile
        )
        
        # 2. 定时发布数据（比如图像采集按FPS定时发）
        self.timer = self.create_timer(
            timer_period_sec=0.5,     # 每0.5秒发一次（对应FPS）
            callback=self.timer_callback
        )
        self.counter = 0

    def timer_callback(self):
        # 3. 构造消息并发布
        msg = String()
        msg.data = f"这是第 {self.counter} 条流数据"
        self.publisher.publish(msg)  # 发布消息
        self.get_logger().info(f"已发布: {msg.data}")
        self.counter += 1
