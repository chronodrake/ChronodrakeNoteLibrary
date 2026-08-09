---
topic: "VS Studio编译环境配置"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# VS Studio编译环境配置

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

1. **编译器的配置：**

   安装时选择“使用C++的桌面开发”，**可以自动安装微软的MSVC编译器和Windows SDK**[^微软软件开发工具包]

   [^微软软件开发工具包]:Windows SDK（Software Development Kit，软件开发工具包）是微软官方提供的一套用于开发、测试和部署 Windows 平台应用程序的工具、库、文档和示例代码的集合。它为开发者提供了访问 Windows 操作系统核心功能的接口，是构建适配 Windows（如 Windows 10/11）应用的基础。

2. **运行依赖的配置**

   - 新建项目时选 “控制台应用”（C++），默认会生成 **Debug/Release **两种模式（Debug 用于调试，Release 用于发布）

   此时会自动包含SDK里面的一些**库和头文件**，是🥰***微软大人***🥰帮我们配置好的

   - **使用外部库的配置方法**：

     1. VS Studio的VC++目录项目属性构造

        <img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008220123066.png" alt="image-20251008220123066" style="zoom:33%;" />

        - **可执行文件目录 **

          **作用**：指定 **编译器、链接器等工具程序** 的存放路径（如 `cl.exe` 编译工具、`link.exe` 链接工具） 

          **场景**：这里用了 `$(VC_ExecutablePath_x64)` 和 `$(CommonExecutablePath)` 这两个 **VS 预定义宏**[^Visual Studio 在项目配置中预先定义的 “变量”]，会自动指向 MSVC（VS 自带的 C++ 编译器）的工具路径，确保 VS 能找到编译/链接所需的可执行程序。  

          [^Visual Studio 在项目配置中预先定义的 “变量”]:预定义宏是 **VS 项目级 / 解决方案级** 的变量，仅在 Visual Studio 内部（如项目属性、CMake 配置）生效。环境变量是 **操作系统级** 的变量，对所有程序（包括命令行、第三方软件）生效

        - **包含目录 **

          **作用**：告诉 **编译器** 去哪里找 **头文件（.h）**。

          **场景**：这里配置了 `F:\OpenCV\opencv\build\include` 等路径，这样当代码中写 `#include <opencv2/opencv.hpp>` 时，编译器能在这些目录下找到 OpenCV 的头文件，否则会报“找不到头文件”错误。  

        - **外部包含目录 **

          **作用**：类似“包含目录”，但更偏向 **外部第三方库** 的头文件（非 VS 自带库）。 

          **场景**：这里 `$(VC_IncludePath)` 指向 MSVC 自带的头文件（如 C 标准库 `<stdio.h>`）；`$(WindowsSDK_IncludePath)` 指向 **Windows SDK** 的头文件（如 Windows API `<windows.h>`），确保系统级头文件能被找到。 

        - **引用目录 **

          **作用**：主要用于 **.NET 项目**（如 C#）引用组件，或特殊的“引用式依赖”场景。 

          **现状**：C++ 原生项目（如 OpenCV 配置）用得极少，这里 `$(VC_ReferencesPath_x64)` 是 VS 预定义的引用路径宏，一般保持默认即可。 
        - **库目录 **

          **作用**：告诉 **链接器** 去哪里找 **库文件（.lib）**。 

          **场景**：这里配置了 `F:\OpenCV\opencv\build\x64\vc16\lib`，这样链接器能找到 OpenCV 的 `.lib` 文件（如 `opencv_world490d.lib`），否则会报“无法解析外部符号”（因为链接器找不到函数的实现库）。`$(LibraryPath)` 是 VS 预定义宏，指向系统和 MSVC 自带的库路径（如 C 标准库的 `.lib`）。  

        - **Windows 运行库目录 **

          **作用**：指定 **Windows 运行时库** 的路径（程序运行时依赖的基础函数库）。 - 

          **场景**：`$(WindowsSDK_MetadataPath)` 指向 Windows SDK 的“元数据”路径，确保程序能调用 Windows 系统的基础功能（如内存管理、窗口创建等）。

        - **源目录 **

          **作用**：为 **IntelliSense（代码智能提示、语法检查）** 提供“搜索源文件”的路径。

          **场景**：当写代码时，VS 的自动补全、语法高亮等功能，会到这些目录找相关源文件，让提示更准确。`$(VC_SourcePath)` 是 VS 预定义宏，指向项目自身的源文件路径。
        
        - **排除目录**
        
          **作用**：指定 **需要排除的目录**（构建时、IntelliSense 扫描时，不会处理这些目录的文件）。 -
        
          **好处**：减少不必要的文件扫描，提高 VS 运行效率。`$(CommonExcludePath)` 等是 VS 预定义的“默认排除路径”宏。
     
     2.简单编译过程
     
        - 编译阶段（找头文件）→ 主要用 **包含目录、外部包含目录**； 
     
        - 链接阶段（找.lib）→ 主要用 **库目录**；
     
        - 工具链（编译器/链接器位置）→ 用 **可执行文件目录**； 
     
        - 代码提示（IntelliSense）→ 用 **源目录**。
     
          
     

<mark>OpenCV 配置中，核心是改 **“包含目录”（让编译器找 OpenCV 头文件）** 和 **“库目录”（让链接器找 OpenCV .lib）**</mark>
