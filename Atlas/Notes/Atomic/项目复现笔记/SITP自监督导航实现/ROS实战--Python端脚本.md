---
topic: "Python端脚本"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS实战.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]"
---
# Python端脚本

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]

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
