# OpenCV学习

## 环境配置

### 环境变量

环境变量类似系统级别的**“通讯录”**，记录着软件/工具的**安装路径**，让系统在任何文件夹下都能找到并调用这些工具

<mark>***这样，在运行某些需要动态库的程序的时候，会自动结合系统的环境变量去寻找***</mark>

**同时，在终端中，输入对应的程序可以自动识别添加环境变量的软件的版本和接口**

#### 更改环境变量

既然是变量，那就可以修改

##### Windows更改环境变量

入口：**右键 “此电脑”→“属性”→“高级系统设置”→“环境变量”**

<img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008211701705.png" alt="image-20251008211701705" style="zoom:33%;" />

<img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008211814300.png" alt="image-20251008211814300" style="zoom:33%;" />

- **用户变量**：只对当前用户生效
- **系统变量**：对所有账户生效，配置完成后需要重启电脑

**添加变量：找到*Path*变量：变量→编辑→“新建”，粘贴目标路径（比如 OpenCV 的`bin`文件夹路径）→确定**

### IDE编译环境配置

#### VS Studio编译环境配置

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

##### OpenCV具体配置方法

- **步骤 1：配置 “包含目录”（让 VS 找到头文件）**

  1. 在属性窗口左侧，展开 **“配置属性”** → **“VC++ 目录”** → 双击右侧 **“包含目录”**。

  2. 点击 “编辑” 窗口中的“新建”  （文件夹图标），粘贴以下两个路径（根据你的 OpenCV 安装路径调整）：

   - `D:\OpenCV\build\include`
   - `D:\OpenCV\build\include\opencv2`

3. 点击 “确定” 关闭编辑窗口。

- **步骤 2：配置 “库目录”（让 VS 找到.lib 库文件）**

  1. 仍在 “VC++ 目录” 下，双击右侧 **“库目录”**。

  2. 点击 “新建”，粘贴 OpenCV 的` lib` 文件夹路径：

  3. 点击 “确定” 关闭编辑窗口。

- **步骤 3：配置 “附加依赖项”（指定要链接的.lib 文件）**

1. 在属性窗口左侧，展开 **“链接器”** → **“输入”** → 双击右侧 **“附加依赖项”**。

2. 根据 “配置” 模式粘贴对应的.lib 文件名（文件名需与你的 OpenCV 版本匹配，如 4.9.0 版本对应以下名称）：

   - **Debug 模式**：粘贴 `opencv_world490d.lib`（末尾的 “d” 代表 Debug 版本）

   - Release 模式：粘贴`opencv_world490.lib`（无 “d”，代表 Release 版本）（若不确定.lib 文件名，可打开`D:\OpenCV\build\x64\vc17\lib` 

     文件夹，复制对应模式的文件名）。
   
  3. 点击 “确定” 关闭编辑窗口，再点击项目属性窗口的 “确定” 保存所有配置。

**<mark>同时可以使用导出属性表封装好对应的属性方便使用</mark>**

- **编译成功后如未配置环境变量需要在release版本文件夹下放置dll动态库文件**

#### VS code编译环境配置

VS Code 配置 OpenCV 的逻辑和 VS 类似（核心都是让编译器找到头文件、链接库文件），但 VS Code 是**轻量级编辑器**，没有内置编译器和可视化配置界面，需要手动通过配置文件指定工具链路径和依赖，步骤更偏 “手动”。

##### 前置条件（必装工具）

  1. **VS Code**：官网下载安装，安装时勾选 “添加到 PATH”（方便命令行调用）。

  2. **C/C++ 扩展**：打开 VS Code → 左侧 “扩展” → 搜索 “C/C++”（微软官方插件，用于语法高亮、智能提示、编译配置）。

  3. 编译器（MinGW-w64）

   ：VS Code 本身不自带编译器，需安装 GCC 编译器（推荐 MinGW-w64）：

   - 下载地址：[MinGW-w64 官网](https://www.mingw-w64.org/) 或 [SourceForge 镜像](https://sourceforge.net/projects/mingw-w64/files/)（选 `x86_64-posix-seh` 版本，适配 64 位系统）。
   - 安装后将其 `bin` 目录（如 `D:\mingw64\bin`）添加到**系统环境变量 Path**（确保命令行输入 `g++ --version` 能显示版本，验证安装成功）。

  4. OpenCV 库（MinGW 版本）

   - 注意：官网默认的 OpenCV 是 MSVC 编译的，和 MinGW 不兼容！需下载**MinGW 预编译版**（如 [SourceForge 上的 opencv-minGW 版本](https://sourceforge.net/projects/opencvlibrary/files/)），或自己用 CMake 编译。
   - 假设安装路径：`D:\opencv-mingw`，核心目录：`include`（头文件）、`x64\mingw\lib`（库文件 `.a`）、`x64\mingw\bin`（动态库 `.dll`）。

##### 配置步骤（分文件详解）

###### 1. 新建项目文件夹

在任意位置新建文件夹（如 `D:\OpenCV_VSCode`），用于存放代码和配置文件。

###### 2. 配置 `c_cpp_properties.json`（告诉 VS Code 头文件和编译器位置）

- 作用：提供语法提示、头文件路径解析（类似 VS 的 “包含目录”）。

- 操作：

  1. 在项目文件夹中新建 `src` 文件夹，创建 `main.cpp`（后续写测试代码）。
  2. 按 `Ctrl+Shift+P` 调出命令面板 → 输入 `C/C++: 编辑配置 (UI)` → 打开配置界面。
  3. 关键配置：
     - **编译器路径**：选 MinGW 的 `g++.exe` 路径（如 `D:\mingw64\bin\g++.exe`）。
     - **包含路径**：添加 OpenCV 的头文件路径（如 `D:\opencv-mingw\build\include`、`D:\opencv-mingw\build\include\opencv2`）。
     - **C++ 标准**：选 `c++17` 或更高（OpenCV 部分功能依赖）。
  4. 配置完成后，VS Code 会在项目文件夹下生成 `.vscode\c_cpp_properties.json`，内容大致如下（可手动修改）：

  ```json
  {
    "configurations": [
      {
        "name": "Win32",
        "includePath": [
          "${workspaceFolder}/**",
          "D:/opencv-mingw/build/include",
          "D:/opencv-mingw/build/include/opencv2"
        ],
        "defines": ["_DEBUG", "UNICODE", "_UNICODE"],
        "compilerPath": "D:/mingw64/bin/g++.exe",
        "cStandard": "c17",
        "cppStandard": "c++17",
        "intelliSenseMode": "windows-gcc-x64"
      }
    ],
    "version": 4
  }
  ```
  
  

###### 3. 配置 `tasks.json`（编译和链接命令，类似 VS 的 “库目录” 和 “附加依赖项”）

- 作用：定义 “构建任务”（调用 g++ 编译代码，链接 OpenCV 库）。

- 操作：

  1. 按 `Ctrl+Shift+P` → 输入 `Tasks: 配置默认生成任务` → 选 `g++.exe 生成活动文件`。
  2. VS Code 会生成 `.vscode\tasks.json`，修改其中的 `args` 部分（编译和链接参数）：

  ```json
  {
    "version": "2.0.0",
    "tasks": [
      {
        "type": "cppbuild",
        "label": "C/C++: g++.exe 生成活动文件", // 任务名称，后续调试会用到
        "command": "D:/mingw64/bin/g++.exe", // 编译器路径
        "args": [
          "-fdiagnostics-color=always",
          "-g", // 生成调试信息
          "${file}", // 当前编辑的文件（可改为"${workspaceFolder}/src/*.cpp"编译所有cpp）
          "-o", // 输出可执行文件
          "${fileDirname}/${fileBasenameNoExtension}.exe",
          // 以下是 OpenCV 配置：头文件路径（-I）、库路径（-L）、链接库（-l）
          "-I", "D:/opencv-mingw/build/include",
          "-I", "D:/opencv-mingw/build/include/opencv2",
          "-L", "D:/opencv-mingw/build/x64/mingw/lib", // 库文件(.a)路径
          "-lopencv_world490", // 链接 OpenCV 库（文件名去掉lib前缀，如libopencv_world490.a → 写 -lopencv_world490）
          "-Wl,-Bstatic", // 静态链接部分库（可选，减少运行时依赖）
          "-Wl,-Bdynamic"
        ],
        "options": {
          "cwd": "${fileDirname}"
        },
        "problemMatcher": ["$gcc"],
        "group": {
          "kind": "build",
          "isDefault": true
        },
        "detail": "编译器: D:/mingw64/bin/g++.exe"
      }
    ]
  }
  ```
  
  - 关键参数说明：
    - `-I 路径`：指定头文件目录（类似 VS 的 “包含目录”）。
    - `-L 路径`：指定库文件目录（类似 VS 的 “库目录”）。
    - `-l库名`：指定要链接的库（类似 VS 的 “附加依赖项”，注意去掉 `lib` 前缀和 `.a` 后缀）。

###### 4. 配置 `launch.json`（调试配置，可选但推荐）

- 作用：让 VS Code 能单步调试程序（类似 VS 的 “本地 Windows 调试器”）。

- 操作：

  1. 打开 `main.cpp` → 左侧 “运行和调试” → 点击 “创建 launch.json 文件” → 选 `C++ (GDB/LLDB)` → 选 `g++.exe 生成和调试活动文件`。
  2. 修改生成的 `.vscode\launch.json`：

  ```json
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "g++.exe - 生成和调试活动文件",
        "type": "cppdbg",
        "request": "launch",
        "program": "${fileDirname}/${fileBasenameNoExtension}.exe", // 要调试的程序路径
        "args": [],
        "stopAtEntry": false,
        "cwd": "${fileDirname}",
        "environment": [],
        "externalConsole": false, // 调试时用内置控制台
        "MIMode": "gdb",
        "setupCommands": [
          {
            "description": "为 gdb 启用整齐打印",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
          },
          {
            "description": "将反汇编风格设置为 Intel",
            "text": "-gdb-set disassembly-flavor intel",
            "ignoreFailures": true
          }
        ],
        "preLaunchTask": "C/C++: g++.exe 生成活动文件", // 调试前先执行构建任务（即tasks.json中的label）
        "miDebuggerPath": "D:/mingw64/bin/gdb.exe", // gdb调试器路径
        "setupCommands": [
          {
            "description": "Enable pretty-printing for gdb",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
          }
        ],
        "logging": {
          "moduleLoad": false,
          "trace": true
        }
      }
    ]
  }
  ```
  

###### 5. 配置 OpenCV 动态库路径（避免运行时缺 DLL）

- 方法 1：将 OpenCV 的 `bin` 目录（如 `D:\opencv-mingw\build\x64\mingw\bin`）添加到**系统环境变量 Path**（推荐，一劳永逸）。
- 方法 2：将 `bin` 目录下的所有 `.dll` 文件（如 `opencv_world490.dll`）复制到你的可执行文件（`.exe`）同级目录（临时测试用）。

##### 测试配置是否成功

在 `src/main.cpp` 中写测试代码：

```cpp
#include <opencv2/opencv.hpp>
using namespace cv;

int main() {
    Mat img = imread("D:/test.jpg"); // 替换为你的图片路径
    if (img.empty()) {
        printf("图片未找到！");
        return -1;
    }
    imshow("测试", img);
    waitKey(0);
    return 0;
}
```

- 按 `Ctrl+Shift+B` 执行构建（或点击 “终端→运行生成任务”），生成 `.exe`。
- 按 `F5` 调试运行，若弹出图片窗口，说明配置成功。

###### 常见问题

1. **编译报错 “undefined reference to ...”**：
   - 原因：`tasks.json` 中 `-L` 路径错误，或 `-l` 库名写错（如少写版本号、大小写错误）。
   - 解决：检查 OpenCV 的 `lib` 目录下的 `.a` 文件名（如 `libopencv_world490.a` → 库名是 `opencv_world490`）。
2. **运行时提示 “找不到 opencv_world490.dll”**：
   - 原因：动态库路径未加入环境变量，或未复制 DLL 到 exe 目录。
   - 解决：重新配置环境变量，重启 VS Code 后重试。
3. **语法提示失效**：
   - 原因：`c_cpp_properties.json` 的 `includePath` 未正确添加 OpenCV 头文件路径。
   - 解决：检查路径是否有拼写错误，确保包含 `opencv2` 子目录。

VS Code 配置的核心是通过 3 个 json 文件 “手动告诉” 编辑器和编译器：头文件在哪、库文件在哪、用什么工具编译 —— 相比 VS 的可视化界面，更考验对编译流程的理解，但灵活性更高



## OpenCV基础图像操作

### 读取、保存、显示图像

OpenCV的基本图像类型是**Mat图像矩阵**.

在OpenCV中，`cv::Mat`是用于存储图像（或矩阵）数据的核心类，替代了早期的`IplImage`，具有自动内存管理（无需手动释放内存）、高效数据共享等特点。以下是`Mat`类的**基本属性**的详细介绍：

`Mat`的核心属性用于描述图像的尺寸、数据类型、内存布局等，是操作图像的基础。  

| 属性/特征                | 说明                                                         | 示例/补充                                                    |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **行数（rows）**         | 图像的高度（垂直方向像素数），成员变量（`int`类型）。        | `Mat img(480, 640, CV_8UC3);` 中 `img.rows = 480`（高480像素）。 |
| **列数（cols）**         | 图像的宽度（水平方向像素数），成员变量（`int`类型）。        | 上述示例中 `img.cols = 640`（宽640像素）。                   |
| **尺寸（size）**         | 由`rows`和`cols`组成的`cv::Size`对象（`width=cols, height=rows`），通过`size()`方法获取。 | `cv::Size s = img.size();` 中 `s.width=640`，`s.height=480`。 |
| **通道数（channels）**   | 每个像素包含的颜色通道数，通过`channels()`方法获取（`int`类型）。 | 灰度图为1，BGR彩色图为3，带Alpha通道的图为4。                |
| **数据类型（type）**     | 像素数据的类型（包含位深和通道数），通过`type()`方法获取（`int`类型）。 | 如 `CV_8UC3`（8位无符号整数，3通道）、`CV_32FC1`（32位浮点数，1通道）。 |
| **位深（depth）**        | 每个通道的像素位数，通过`depth()`方法获取（`int`类型，对应预定义常量）。 | `CV_8U`（0）、`CV_16S`（2）、`CV_32F`（5）等（见下方“数据类型说明”）。 |
| **步长（step）**         | 每行像素占用的总字节数（含所有通道），成员变量（`size_t`类型数组）。 | `step[0]` 是每行总字节；`step[1]` 是单个像素的字节（如`CV_8UC3`中`step[1]=3`）。 |
| **数据指针（data）**     | 指向图像像素数据的首地址（`uchar*`类型），直接操作内存时使用。 | 需谨慎使用，避免越界访问；若`data==nullptr`，说明图像未分配内存。 |
| **引用计数（refcount）** | 内部维护的引用计数器，用于管理内存共享（无需手动操作）。     | 多个`Mat`赋值时共享数据（`refcount++`），最后一个销毁时释放内存。 |

**数据类型说明（`type`和`depth`）： ** 
`Mat`的`type`由**位深**和**通道数**组成，格式为 `CV_{位深}{类型}{通道数}`：  

- 位深：`8U`（8位无符号）、`16S`（16位有符号）、`32F`（32位浮点）、`64F`（64位浮点）等；  
- 类型：`U`（无符号）、`S`（有符号）、`F`（浮点）；  
- 通道数：1~4（超过4需用`CV_8UC(n)`）。  

例如：  
- `CV_8UC1`：8位无符号单通道（灰度图）；  
- `CV_32FC3`：32位浮点三通道（如用于存储归一化的彩色图）。  

**实际的大小：宽度×通道数**（图形矩阵会额外添加宽度）

#### 初始化图像：zeros方法

返回值：**全为0的Mat图像矩阵**，传入实参：（尺寸，图形类型）

此外，可以通过`ones`方法初始化一个值为1的矩阵（但是需要注意多通道图形矩阵只能让第一个通道为1）

![image-20251017181849371](OpenCV学习.assets/image-20251017181849371.png)

**此外，opencv还重载了等于赋值运算符（给一个图形矩阵Mat赋值一个数就是让他的首个通道的某个具体数值变成对应的数值）**

可以使用`Scalar`方法给多个通道赋值，类似于给所有像素的所有通道加值

同时Opencv库给Mat类重载了很多运算符，可以尽管试试，编译失败再说

例如：

```cpp
img = cv::Scalar(127, 127, 127);
img = img + cv::Scalar(50,50,50);//相当于增加图片亮度
```



 #### 读取图像：imread方法

返回值：**Mat图像矩阵**，传入实参：（图像文件路径，读取方式）*不输入实参读取方式默认是彩色图片*

例子：

```cpp
cv::Mat img = cv::imread("image.jpg",cv::IMREAD_COLOR);
```

另：Mat类对象的`empty`方法，返回布尔值展示图形矩阵是否为空（未读取到）

```cpp
if (img.empty()) {
	std::cout << "错误，无法加载图像！" << std::endl;
	return 0;
}
```

#### 展示图像：imshow方法

功能：**开一个窗口**，展示某个图形矩阵对应的图像，大小对应这个图形矩阵的大小

传入实参：（“展示窗口的名称”，展示的图像矩阵）

例子：

```cpp
cv::imshow("Display Image", img);
```

##### 配套函数：使用nameWindow管理窗口

定义显示窗口类型

```cpp
namedWindow("Display Image" + showing_count, cv::WINDOW_FREERATIO);//将窗口类型设置为自由拖放的窗口
```

#### 保存图像：imwrite方法

功能：将对应的**图像矩阵**写入文件

返回值：布尔值表示是否成功储存。传入实参：（写入文件的路径，要写入的图形矩阵）

例子：

```cpp
cv::imwrite("new image", img);
```

### 基本图像处理

#### 图像色彩空间转换：cvtColor方法  
**功能**：将图像从一种色彩空间转换为另一种（如BGR转灰度、BGR转RGB等），**OpenCV默认图像格式为BGR（蓝绿红）**。  
**返回值**：`void`（直接修改输出图像矩阵）  
**传入实参**：  

- `InputArray src`：输入图像矩阵（如`Mat`类型，多通道或单通道）；  
- `OutputArray dst`：输出图像矩阵（转换后的结果，需提前定义或自动分配内存）；  
- `int code`：色彩空间转换代码（必须指定，常见值：`COLOR_BGR2GRAY`（BGR转灰度）、`COLOR_BGR2RGB`（BGR转RGB）、`COLOR_BGR2HSV`（BGR转HSV）等）；  
- `int dstCn`（可选）：目标图像的通道数，默认`0`（自动根据`src`和`code`计算）。  

**例子**：  
```cpp
cv::Mat bgr_img = cv::imread("image.jpg"); // 读取默认BGR格式图像
cv::Mat gray_img;
// 将BGR图像转为灰度图
cv::cvtColor(bgr_img, gray_img, cv::COLOR_BGR2GRAY); 
```


#### 图像尺寸调整：resize方法  
**功能**：按指定尺寸或缩放因子调整图像大小（拉伸、缩小）。  
**返回值**：`void`（直接修改输出图像矩阵）  
**传入实参**：  
- `InputArray src`：输入图像矩阵；  
- `OutputArray dst`：输出图像矩阵（调整后的结果）；  
- `Size dsize`：目标尺寸（`cv::Size(width, height)`，宽x高），若为`Size(0,0)`则通过`fx`和`fy`计算；  
- `double fx`（可选）：水平方向缩放因子（`dsize`为`0`时生效）；  
- `double fy`（可选）：垂直方向缩放因子（`dsize`为`0`时生效）；  
- `int interpolation`（可选）：插值方法（默认`INTER_LINEAR`），常用值：  
  - `INTER_NEAREST`：最近邻插值（速度快，精度低）；  
  - `INTER_LINEAR`：双线性插值（默认，平衡速度和精度）；  
  - `INTER_CUBIC`：双三次插值（精度高，速度慢，适合放大）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat resized_img;
// 缩放到宽300、高200
cv::resize(img, resized_img, cv::Size(300, 200), 0, 0, cv::INTER_LINEAR); 
// 或按0.5倍缩放（宽高均为原图一半）
cv::resize(img, resized_img, cv::Size(0,0), 0.5, 0.5, cv::INTER_CUBIC); 
```


#### 感兴趣区域（ROI）提取 （~~其实就是裁剪~~）
**功能**：从图像中裁剪出指定矩形区域（无需调用特定函数，通过`Mat`类对象的区域索引实现）。  
**核心操作**：通过`cv::Rect`（矩形）或`cv::Range`（行列范围）定义区域，直接从原图截取。  
**传入实参（本质是索引参数）**：  

- `cv::Rect(x, y, width, height)`：矩形区域，`x`/`y`为左上角坐标（以图像左上角为原点），`width`/`height`为区域宽高；  
- `cv::Range(start, end)`：行/列范围（`start`包含，`end`不包含），可单独用于行或列裁剪。  

**例子**：  
```cpp
cv::Mat img = cv::imread("image.jpg");
// 提取左上角(10, 20)开始，宽200、高150的区域
cv::Rect roi_rect(10, 20, 200, 150); 
cv::Mat roi = img(roi_rect); 

// 提取第50-150行（共100行）、第0-300列的区域
cv::Mat roi_rows = img(cv::Range(50, 150), cv::Range(0, 300)); 
```

**<u>这里Mat类的对象具有一个区域索引的重载构造方法，可以通过投入一个rect类的实参，返回一个被裁剪过的Mat类</u>**

#### 图像通道分离与合并：split和merge方法  

##### split（通道分离）  
**功能**：将多通道图像（如BGR三通道）拆分为多个单通道图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArray m`：输入多通道图像（如`Mat`，通道数≥2）；  
- `OutputArrayOfArrays mv`：输出单通道图像的向量（`std::vector<cv::Mat>`，大小与输入通道数一致）。  

**例子**：  
```cpp
cv::Mat bgr_img = cv::imread("image.jpg"); // BGR三通道
std::vector<cv::Mat> channels(3); // 存储3个单通道
cv::split(bgr_img, channels); // 分离：channels[0]=B通道，channels[1]=G通道，channels[2]=R通道
```


##### merge（通道合并）  
**功能**：将多个单通道图像合并为一个多通道图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArrayOfArrays mv`：输入单通道图像的向量（需同尺寸、同类型）；  
- `OutputArray dst`：输出多通道图像（通道数等于向量大小）。  

**例子**：  

```cpp
std::vector<cv::Mat> channels(3); 
// 假设已通过split获取B、G、R通道，此处交换R和B通道（转为RGB）
cv::merge({channels[2], channels[1], channels[0]}, dst_rgb); // 输出为RGB三通道
```


#### 等待键盘输入：waitKey方法  
**功能**：暂停程序执行，等待用户按键输入（配合`imshow`使用，否则窗口会一闪而过）。  
**返回值**：`int`（按下键的ASCII码，若无按键且超时则返回`-1`）  
**传入实参**：  

- `int delay`：延迟时间（单位：毫秒），`0`或负数表示无限等待，直到按键被按下。  

**例子**：  

```cpp
cv::imshow("Window", img); 
int key = cv::waitKey(0); // 无限等待按键
if (key == 27) { // 27是ESC键的ASCII码
    std::cout << "ESC键被按下，关闭窗口" << std::endl;
}
```


#### 销毁窗口：destroyAllWindows方法  
**功能**：关闭所有通过`imshow`创建的显示窗口，释放资源。  
**返回值**：`void`  
**传入实参**：无  

**例子**：  
```cpp
cv::imshow("Window1", img1);
cv::imshow("Window2", img2);
cv::waitKey(0); 
cv::destroyAllWindows(); // 关闭所有窗口
```

#### 图像复制：clone和copyTo方法  

<mark>正常的重载等于号赋值为浅克隆！只是一个类似于引用的东西，改变之后会改变原图像</mark>

##### clone（克隆）  

**功能**：创建图像的完整副本（包括数据和元信息），与原图完全独立。  
**返回值**：`Mat`（复制后的新图像矩阵）  
**传入实参**：无（通过`Mat`对象调用）  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat img_copy = img.clone(); // 完全复制，修改img_copy不影响img
```


##### copyTo（复制到目标）  
**功能**：将图像复制到目标矩阵，可指定掩码（仅复制掩码非零区域）。  
**返回值**：`void`  
**传入实参**：  

- `OutputArray dst`：目标图像矩阵（尺寸需与原图一致，或自动调整）；  
- `InputArray mask`（可选）：掩码矩阵[^图像阈值化处理]（单通道，非零区域才会被复制）。  

[^图像阈值化处理]:使用threshold方法，将矩阵中高于或低于目标值的化为0或255。

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat img_copy;
img.copyTo(img_copy); // 无掩码，等价于clone

// 带掩码示例（仅复制亮度>100的区域）
cv::Mat gray, mask;
cv::cvtColor(img, gray, cv::COLOR_BGR2GRAY);
cv::threshold(gray, mask, 100, 255, cv::THRESH_BINARY); // 掩码：亮区域为255（非零）
cv::Mat masked_copy;
img.copyTo(masked_copy, mask); // 仅复制mask中非零区域
```


#### 图像翻转：flip方法  
**功能**：水平、垂直或同时翻转图像。  
**返回值**：`void`  
**传入实参**：  

- `InputArray src`：输入图像矩阵；  
- `OutputArray dst`：输出翻转后的图像矩阵；  
- `int flipCode`：翻转模式：  
  - `0`：垂直翻转（上下颠倒）；  
  - `1`：水平翻转（左右颠倒）；  
  - `-1`：同时垂直和水平翻转（旋转180°）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
cv::Mat flip_horizontal, flip_vertical, flip_both;
cv::flip(img, flip_horizontal, 1); // 水平翻转
cv::flip(img, flip_vertical, 0);   // 垂直翻转
cv::flip(img, flip_both, -1);      // 同时翻转
```

#### 像素归一化：normalize方法  

**功能**：将数组（图像矩阵）归一化到指定范围或按特定范数标准化。  
**返回值**：`void`  
**传入实参**：  

- `InputArray src`：输入数组（图像矩阵）；  
- `OutputArray dst`：输出归一化后的数组；  
- `double alpha`：归一化下界（NORM_MINMAX模式）或缩放因子（其他模式）；  
- `double beta`：归一化上界（仅NORM_MINMAX模式有效，其他模式忽略）；  
- `int norm_type`：归一化类型：  
  - `NORM_MINMAX`：将数组值缩放到`[alpha, beta]`范围；  
  - `NORM_L1`：按L1范数（绝对值和）归一化；  
  - `NORM_L2`：按L2范数（平方和开方）归一化；  
  - `NORM_INF`：按无穷范数（最大值）归一化；  
- `int dtype`：输出数组数据类型（`-1`表示与输入类型相同）；  
- `InputArray mask`：可选掩码，仅对掩码覆盖区域进行归一化（默认空矩阵）。  

**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg", cv::IMREAD_GRAYSCALE);
cv::Mat norm_minmax_255, norm_minmax_1, norm_l2;

// 归一化到[0, 255]范围（适用于8位图像）
cv::normalize(img, norm_minmax_255, 0, 255, cv::NORM_MINMAX, CV_8U);

// 归一化到[0, 1.0]范围（浮点型输出）
cv::normalize(img, norm_minmax_1, 0, 1.0, cv::NORM_MINMAX, CV_32F);

// 按L2范数归一化（缩放因子alpha=1）
cv::normalize(img, norm_l2, 1, 0, cv::NORM_L2);
```

#### 获得旋转矩阵：getRotationMatrix2D方法  

**功能**：计算图像绕指定中心点旋转指定角度的仿射变换矩阵（2x3矩阵），支持旋转后缩放。  
**返回值**：`cv::Mat`（返回2行3列的浮点型仿射变换矩阵）  
**传入实参**：  

- `cv::Point2f center`：旋转中心点坐标（格式为(x, y)，通常为图像的中心像素坐标）；  
- `double angle`：旋转角度（单位为度），正值表示逆时针旋转，负值表示顺时针旋转；  
- `double scale`：旋转后图像的缩放因子（1.0表示不缩放，>1.0放大，<1.0缩小）。  


**例子**：  

```cpp
cv::Mat img = cv::imread("image.jpg");
int h = img.rows;  // 图像高度
int w = img.cols;  // 图像宽度

// 1. 绕图像中心逆时针旋转30度，不缩放（scale=1.0）
cv::Mat rot_mat1 = cv::getRotationMatrix2D(cv::Point2f(w/2, h/2), 30, 1.0);

// 2. 绕左上角(0,0)顺时针旋转45度，缩小至0.5倍
cv::Mat rot_mat2 = cv::getRotationMatrix2D(cv::Point2f(0, 0), -45, 0.5);
```


**对应的矩阵形式**：  

getRotationMatrix2D返回的2x3仿射矩阵形式如下（其中θ为旋转角度的弧度值，由输入的angle转换而来）：  

```
[ scale×cosθ   ,  -scale×sinθ   ,  (1 - scale×cosθ)×center.x + scale×sinθ×center.y ]
[ scale×sinθ   ,   scale×cosθ   ,  (1 - scale×cosθ)×center.y - scale×sinθ×center.x ]
```

- 矩阵前2列是旋转+缩放的核心变换部分，决定像素的旋转方向和缩放比例；  
- 第3列是平移补偿部分，确保旋转中心不变（避免旋转后图像偏移）。  

当旋转中心为原点(0,0)且scale=1.0时，矩阵简化为：  

```
[ cosθ  ,  -sinθ  ,  0 ]
[ sinθ  ,   cosθ  ,  0 ]
```

为了实现旋转+缩放的效果，需要对原矩阵进行处理
