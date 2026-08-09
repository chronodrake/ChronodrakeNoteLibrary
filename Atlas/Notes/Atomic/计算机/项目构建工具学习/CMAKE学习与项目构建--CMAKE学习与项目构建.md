---
topic: "CMAKE学习与项目构建"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/CMAKE学习与项目构建]]"
source_path: "计算机/项目构建工具学习/CMAKE学习与项目构建.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/CMAKE学习与项目构建]]"
---
# CMAKE学习与项目构建

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/CMAKE学习与项目构建]]

```cmake
#需求的最低cmake程序版本
cmake_mininum_required(VERSION 3.12)

#本工程的名字
project(OpenGL)

#本工程支持的C++版本(最小版本)
set(CMAKE_CXX_STANDARD 17)

#将funs文件夹也纳入编译系统
add_subdirectort(funcs)

#搜索当前目录的（.）所有的CPP加入到SRCS(sources)变量中
aux_source_directory(. SRCS)

#本工程所有CPP文件的编译链接，生成exe
add_executable(glStudy ${SRCS})


#把需要拷贝的资源文件路径放到ASSETS变量中
file(GLOB ASSETS "./assets" "thirdParty/test.dll")

#将添加的资源文件复制到编译后程序的目录下
file(COPY ${ASSETS} DESTINATION ${CMAKE_BINARY_DIR})

#告诉IDE要在这个路径下寻找第三方静态库与头文件
include_directories(
	SYSTEM ${CMAKE_CURRENT_SOURCE_DIR}/thirdParty/include
)

link_directories(
	SYSTEM ${CMAKE_CURRENT_SOURCE_DIR}/thirdParty/lib
)

#将funcs.lib链接入glStudy中
target_link_libraries(glStudy funcs)

```

```cmake
#递归（全局递归）将本文件夹下的所有cpp放到FUNCS中
file(GLOB_RECURSE FUNCS ./ *.cpp)

#将FUNCS中的所有cpp编译为funcs.lib这个lib库
add_library(funcs ${FUNCS})
```
