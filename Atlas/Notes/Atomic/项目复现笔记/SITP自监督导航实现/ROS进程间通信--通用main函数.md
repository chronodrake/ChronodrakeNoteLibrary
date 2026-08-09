---
topic: "通用main函数"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 通用main函数

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

def main(args=None):
    rclpy.init(args=args)
    node = TopicSubscriberNode()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        node.get_logger().info("退出中...")
    finally:
        node.destroy_node()
        rclpy.try_shutdown()

if __name__ == "__main__":
    main()
```

- 创建订阅者
- 创建接受后的回调函数
