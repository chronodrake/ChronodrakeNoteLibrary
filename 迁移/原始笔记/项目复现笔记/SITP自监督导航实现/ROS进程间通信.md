# ROS进程间通信

## rcply库

### 规约

rcply库是对ROS的ipc通信的底层封装

### 概念

- **ROS2 进程间通信（IPC）**：ROS2 基于**DDS（数据分发服务）** 实现的无中心化分布式通信框架，是机器人模块解耦的核心基础。每个功能模块以**节点（Node）** 为单位运行在独立进程中，节点之间无需中心化转发，直接通过 DDS 实现同机 / 跨机的双向通信，天生适配高频流数据、多模块并行的场景。

- **rclpy**：ROS Client Library for Python，是 ROS2 官方的 Python 客户端库，把底层 DDS、rcl C 核心库的复杂逻辑封装成极简的 Python API，让你无需关注 socket、共享内存、序列化等底层细节，仅用几行代码就能实现稳定的进程间通信。

### ROS2 IPC 核心通信模式

#### 话题（Topic）：发布 - 订阅模式

**特性**

- 异步单向通信，一对多 / 多对多，无阻塞，天生适配**高频连续流数据**；
- 发布者和订阅者完全解耦，无需感知对方的存在，DDS 自动完成节点发现和数据转发；
- 支持 QoS 服务质量配置，精准控制通信行为。

#### 服务（Service）：请求 - 响应模式

**特性**

- 同步 / 异步双向通信，一对一，严格的 “请求 - 响应” 闭环；
- 适合触发式、有明确返回结果的操作，不适合高频流数据。

#### 动作（Action）：带反馈的异步任务模式

**特性**

- 基于话题 + 服务封装，支持任务取消、抢占、进度反馈、最终结果返回；
- 适合长时间运行、可中断的任务。

- 所有的包都放置在特定的工作区域，定位为工作空间
- roscore是通信的中枢
- rosrun

### 具体实现与工作管线

#### 相关概念

<table><thead><tr><th>名词</th><th>作用</th><th>类比</th></tr></thead><tbody><tr><td><strong>节点（Node）</strong></td><td>功能的载体，所有通信都在节点上进行</td><td>一个独立的 “小程序”</td></tr><tr><td><strong>话题（Topic）</strong></td><td>异步单向数据流，发布者发数据，订阅者收数据</td><td>“广播电台”：电台发节目，收音机听节目</td></tr><tr><td><strong>服务（Service）</strong></td><td>同步双向通信，客户端发请求，服务端回响应</td><td>“打电话”：你问问题，对方必须回答</td></tr><tr><td><strong>动作（Action）</strong></td><td>带反馈的异步任务，可取消、可看进度</td><td>“点外卖”：下单后能看配送进度，也能取消</td></tr><tr><td><strong>消息（Message）</strong></td><td>通信的数据结构，定义了传什么内容</td><td>“快递包裹的格式”</td></tr><tr><td><strong>回调函数（Callback）</strong></td><td>收到数据 / 请求后自动触发的函数</td><td>“快递到了自动给你打电话”</td></tr><tr><td><strong>执行器（Executor）</strong></td><td>调度回调函数的运行，默认单线程</td><td>“任务调度器”</td></tr></tbody></table>

#### rcply程序的生命周期

```python
import rclpy
from rclpy.node import Node

# 1. 定义自定义节点类（继承自rclpy.Node）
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

#### 通信模式一：话题

- **模式**：发布 - 订阅（Publish-Subscribe）

- **方向**：单向，发布者只管发，订阅者只管收，不需要对方回复

- **实时性**：异步无阻塞，天生适合**高频连续流数据**（比如图像帧序列、传感器数据）

- **解耦性**：发布者和订阅者完全不知道对方的存在，DDS 自动匹配

经典的订阅-发布的设计模式，是函数响应式编程的核心

##### 发布者实现

```python
import rclpy
from rclpy.node import Node
# 导入标准消息类型（比如你的图像用sensor_msgs.msg.Image）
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

# 后面是通用的main函数，和前面模板一样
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

##### 订阅者实现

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

# 通用main函数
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

#### 通信模式二：服务

**模式**：请求 - 响应（Request-Response）

**方向**：双向，客户端发一个请求，服务端必须回一个响应

**实时性**：同步（默认），客户端会等服务端返回结果，适合**触发式、有明确结果的短任务**（比如 “启动模型”“设置参数”）

**解耦性**：比话题弱，客户端需要知道服务端的存在

##### 服务端实现

```python
import rclpy
from rclpy.node import Node
# 导入标准服务类型（自定义服务也可以，这里用示例）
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

# 通用main函数
def main(args=None):
    rclpy.init(args=args)
    node = ServiceServerNode()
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

- 建立服务器
- 定义收到请求的回调与响应的回调

##### 客户端实现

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

# 通用main函数
def main(args=None):
    rclpy.init(args=args)
    node = ServiceClientNode()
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

- 得到请求的对象
- 异步发送请求
- 重写接受响应的回调函数



#### 通信模式三：动作

- **模式**：目标 - 反馈 - 结果（Goal-Feedback-Result）
- **方向**：双向，基于话题 + 服务封装
- **实时性**：异步，适合**长时间运行、可取消、需要看进度的任务**（比如 “批量处理 1000 张图片”“导航到目标点”）
- **核心优势**：能中途取消任务，能实时收到进度反馈

##### 动作的结构

- **动作服务端**：接收目标，执行任务，定期发反馈，最后返回结果
- **动作客户端**：发送目标，接收反馈，可取消任务

```python 
# 动作服务端核心结构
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

# 动作客户端核心结构
class ActionClientNode(Node):
    def __init__(self):
        super().__init__("action_client_node")
        self._action_client = ActionClient(self, MyAction, "my_action_name")
        # 发送目标、接收反馈、取消任务...
```

##### 通信模式的选择

<table><thead><tr><th>需求</th><th>选哪种通信模式</th><th>理由</th></tr></thead><tbody><tr><td>高频连续流数据（如图像帧、传感器数据）</td><td><strong>话题（Topic）</strong></td><td>异步无阻塞，单向传输，解耦性最强，适合流数据</td></tr><tr><td>触发式短任务，需要明确结果（如 “启动模型”“设置参数”）</td><td><strong>服务（Service）</strong></td><td>同步双向，请求 - 响应闭环，逻辑简单</td></tr><tr><td>长时间运行的任务，需要看进度、可取消（如 “批量处理视频”）</td><td><strong>动作（Action）</strong></td><td>带反馈、可取消，专门为长任务设计</td></tr></tbody></table>

