---
topic: "客户端实现"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS进程间通信.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]"
---
# 客户端实现

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS进程间通信]]

```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class ServiceClientNode(Node):
    def __init__(self):
        super().__init__("service_client_node")
        
        # 1. 创建客户端：2个核心参数
        self.client = self.create_client(
            srv_type=AddTwoInts,               # 【1】服务类型：必须和服务端一致
            srv_name="add_two_ints_service"    # 【2】服务名：必须和服务端一致
        )
        
        # 2. 等待服务端上线（避免服务端没启动就发请求报错）
        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().warn("等待服务端上线...")
        
        # 3. 发送请求
        self.send_request(3, 5)  # 示例：求3+5

    def send_request(self, a, b):
        # 构造请求
        request = AddTwoInts.Request()
        request.a = a
        request.b = b
        
        # 异步发送请求（不阻塞），并绑定响应回调
        self.future = self.client.call_async(request)
        self.future.add_done_callback(self.response_callback)

    def response_callback(self, future):
        # 收到响应后的处理
        try:
            response = future.result()
            self.get_logger().info(f"收到服务端响应: sum={response.sum}")
        except Exception as e:
            self.get_logger().error(f"服务调用失败: {e}")
        finally:
            # 收到响应后关闭节点
            rclpy.shutdown()
