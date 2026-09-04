---
topic: "后面是通用的main函数，和前面模板一样"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 后面是通用的main函数，和前面模板一样

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

def main(args=None):
    rclpy.init(args=args)
    node = TopicPublisherNode()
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

- 定义发布者属性、计时器属性
- 重写计时回调函数
