# ROS实战

## 基础命令

- 开启节点`roscore`
- 使用`catkin_init_workspace`初始化工作空间

- `catkin_create_pkg [软件包的名字] [依赖项]` 



## catkin项目构建环境

`catkin_create_pkg my_package rospy`

创建功能包：catkin_create_pkg [包名称] [包依赖]

catkin工作空间

```
catkin_ws/           # 工作空间根目录
├── src/             # 源代码空间（唯一需要手动创建的目录）
│   ├── CMakeLists.txt -> /opt/ros/noetic/share/catkin/cmake/toplevel.cmake
│   ├── beginner_tutorials/  # 你的功能包1
│   └── other_package/       # 你的功能包2
├── build/           # 构建空间（自动生成）
├── devel/           # 开发空间（自动生成）
└── install/         # 安装空间（可选，执行 catkin_make install 生成）
```

- 需要在根目录创建功能包

## Python端脚本

python的话题发布脚本

```python 
import rospy
from geometry_msgs.msg import Twist

if __name__ == "main":
  	rospy.init_node('my_cmd_publisher', anonymous=True)
    # 初始化该节点，参数为节点名称&是否可以同名
    pub = rospy.Publisher('/turtle1/cmd_vel', Twist, queue_size=10)
    # 初始化话题发布器，参数为话题名称，数据类型和缓冲区大小
    rate = rospy.Rate(10) # 10hz
    # 定义发布频率
    
    while not rospy.is_shutdown()：
    	vel_msg = Twist()
      # 初始化该数据类型（字典）
      vel_msg.linear.x = 1
     	# 设置改数据类型的属性
    	pub.publish(vel_msg)
      # 话题发布器发布该话题
      
      rate.sleep()
      # 延迟
```

python的话题订阅脚本

```python
import rospy
from turtlesim.msg import Pose

def callback(msg):
  print("x:{}")
```

