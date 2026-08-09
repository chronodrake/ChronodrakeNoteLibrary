---
topic: "导入标准服务类型（自定义服务也可以，这里用示例）"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 导入标准服务类型（自定义服务也可以，这里用示例）

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

from example_interfaces.srv import AddTwoInts  # 示例：两个数相加

class ServiceServerNode(Node):
    def __init__(self):
        super().__init__("service_server_node")
        
        # 1. 创建服务端：3个核心参数
        self.service = self.create_service(
            srv_type=AddTwoInts,               # 【1】服务类型：定义了请求和响应的格式
            srv_name="add_two_ints_service",   # 【2】服务名：全局唯一，客户端和服务端必须一致
            callback=self.service_callback      # 【3】回调函数：收到请求后自动触发
        )
        self.get_logger().info("服务端已启动，等待请求...")

    def service_callback(self, request, response):
        # 2. 处理请求，填充响应
        # request是客户端发来的请求数据，response是要返回给客户端的结果
        self.get_logger().info(f"收到请求: a={request.a}, b={request.b}")
        response.sum = request.a + request.b  # 填充响应
        self.get_logger().info(f"返回结果: sum={response.sum}")
        return response  # 必须返回response
