---
topic: "1. 定义自定义节点类（继承自rclpy.Node）"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 1. 定义自定义节点类（继承自rclpy.Node）

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

class MyTemplateNode(Node):
    def __init__(self):
        # 初始化父类，给节点起一个全局唯一的名字
        super().__init__("my_template_node")
        # 【这里写初始化代码】：创建发布者、订阅者、服务等
        self.get_logger().info("节点初始化完成！")  # 打印日志

def main(args=None):
    # 2. 初始化rclpy上下文（必须在最前面）
    rclpy.init(args=args)
    
    # 3. 实例化自定义节点
    node = MyTemplateNode()
    
    try:
        # 4. 阻塞运行节点，监听并执行回调函数（核心循环）
        rclpy.spin(node)
    except KeyboardInterrupt:
        # 捕获Ctrl+C退出信号
        node.get_logger().info("收到退出信号，正在关闭...")
    finally:
        # 5. 安全销毁节点并关闭rclpy（必须在最后）
        node.destroy_node()
        rclpy.try_shutdown()

if __name__ == "__main__":
    main()
```

- 继承节点父类
- 构造函数传参给节点起名字
- 初始化订阅者，发布者，服务等等

- 阻塞运行节点，在循环中监听和发送消息实现异步通信

**这里使用工厂模式去生成各种定制化的对象**
