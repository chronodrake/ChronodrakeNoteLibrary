---
topic: "catkin项目构建环境"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]"
source_path: "项目复现笔记/SITP自监督导航实现/ROS实战.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]"
---
# catkin项目构建环境

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/ROS实战]]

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
