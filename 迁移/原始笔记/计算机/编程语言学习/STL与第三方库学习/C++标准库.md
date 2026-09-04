# C++标准库

## `<chrono>`标准库

C++11 引入了 `<chrono>` 库，这是一个用于处理时间和日期的库。它提供了一套丰富的工具来测量时间间隔、执行时间点的计算以及处理日期和时间。`<chrono>` 库是 C++ 标准库中处理时间相关操作的核心部分。

### 基本对象

C++11 引入的`<chrono>`库是用于时间处理的核心库，提供了类型安全的时间操作机制，主要包含**时钟（clocks）**、**时间点（time_point）**、**时长（duration）** 三大组件。

#### 时钟类（Clocks）

**<mark>时钟是时间点和持续时间的来源</mark>**。C++ 提供了几种不同的时钟，例如系统时钟、高分辨率时钟等。

<u>**时钟是`<chrono>`的核心**</u>，用于获取当前时间（时间点），并定义了时间的计量方式。C++ 标准定义了 4 种基础时钟（C++20 后扩展为更多），每种时钟都有固定的**成员类型**和**静态成员函数**。

##### 1. 时钟的通用成员类型（所有时钟都具备）

- `rep`：用于存储时间计数的整数类型（如`int64_t`）。
- `period`：时间单位的比例（`std::ratio`类型），表示 1 个计数单位对应的秒数（如`std::milli`表示 1/1000 秒，即毫秒）。
- `duration`：时长类型，即`std::chrono::duration<rep, period>`（见下文 “时长”）。
- `time_point`：时间点类型，即`std::chrono::time_point<当前时钟>`（见下文 “时间点”）。
##### 2. 标准时钟及其特性

  ###### （1）`std::chrono::system_clock`

  - **特性**：关联系统实时时间（日历时间），可被手动调整（如 NTP 同步、用户修改系统时间），可能出现时间回溯。

  - **用途**：获取当前日历时间（年 / 月 / 日 / 时 / 分 / 秒）。

  - 额外静态方法

    - `static std::time_t to_time_t(const time_point& tp)`：将`system_clock`的时间点转换为 C 风格的`std::time_t`（便于格式化输出）。
- `static time_point from_time_t(std::time_t t)`：将`std::time_t`转换为`system_clock`的时间点。

  ###### （2）`std::chrono::steady_clock`

  - **特性**：单调递增时钟（时间永不回溯），其`now()`返回的时间点只会增加，不受系统时间调整影响。
  - **用途**：测量时间间隔（如性能测试、计时任务），是最可靠的 “间隔测量” 时钟。
  - **注意**：无日历时间关联，无法转换为`std::time_t`。

  ###### （3）`std::chrono::high_resolution_clock`

  - **特性**：精度最高的时钟（通常是`steady_clock`或`system_clock`的别名，取决于编译器实现）。
  - **用途**：需要最高精度计时的场景（如微秒级测量）。

  ###### （4）C++20 新增时钟（扩展）

  - `std::chrono::utc_clock`：协调世界时（UTC）时钟，无时区偏移。
  - `std::chrono::file_clock`：用于文件时间戳（如`std::filesystem`中的文件创建 / 修改时间）。

  ##### 3. 所有时钟的核心静态方法

  - `static time_point now()`：返回当前时钟的时间点（核心方法，用于获取 “现在” 的时间）。

#### 持续时间（Durations）

持续时间表示两个时间点之间的**时间间隔**。

`std::chrono::duration`是模板类，表示两个时间点之间的间隔，定义为：

```cpp
template<class Rep, class Period = std::ratio<1>>
class duration;
```

- `Rep`：计数的类型（如`int`、`double`）。
- `Period`：时间单位（`std::ratio`类型，默认 1 秒）。

##### 1. 预定义的常用时长类型（简化使用）

`<chrono>`提供了常用单位的别名，无需手动指定`Period`：

- `nanoseconds`：`duration<int64_t, std::nano>`（1e-9 秒）
- `microseconds`：`duration<int64_t, std::micro>`（1e-6 秒）
- `milliseconds`：`duration<int64_t, std::milli>`（1e-3 秒）
- `seconds`：`duration<int64_t, std::ratio<1>>`（1 秒）
- `minutes`：`duration<int64_t, std::ratio<60>>`（60 秒）
- `hours`：`duration<int64_t, std::ratio<3600>>`（3600 秒）

##### 2. 时长的核心方法

- `Rep count() const`：返回时长的计数（如`milliseconds(500).count()`返回`500`）。
- 算术运算：支持`+`、`-`、`*`、`/`（如`seconds(3) + milliseconds(500) = milliseconds(3500)`）。

##### 3. 时长转换：`duration_cast`

不同单位的时长转换需用`std::chrono::duration_cast`（类型安全的转换）：

```cpp
auto ms = std::chrono::milliseconds(1500);
auto s = std::chrono::duration_cast<std::chrono::seconds>(ms); // 转换为1秒（截断）
```

#### 时间点（Time Points）

时间点表示一个特定的时间点，通常与某个特定的时钟相关联。

`std::chrono::time_point`是模板类，表示某个时钟下的特定 “瞬间”，定义为：

```cpp
template<class Clock, class Duration = typename Clock::duration>
class time_point;
```

- `Clock`：关联的时钟（如`system_clock`）。
- `Duration`：时间点的精度（默认使用时钟的`duration`）。

##### 1. 时间点的核心方法

- ```
  Duration time_since_epoch() const
  ```

  ：返回从时钟 “纪元”（epoch，通常是 1970-01-01 00:00:00 UTC）到该时间点的时长。

  ```
  system_clock::now().time_since_epoch()
  ```

  表示从 1970 年到现在的总时长。

- 算术运算：支持与`duration`的`+`、`-`（如`tp + seconds(10)` 表示 10 秒后的时间点）。

- 比较运算：支持`==`、`!=`、`<`、`>`等（比较两个时间点的先后）。

##### 2. 时间点转换：`time_point_cast`

转换时间点的精度（基于关联时钟）：

```cpp
auto tp = system_clock::now(); // 假设精度为微秒
auto tp_ms = time_point_cast<milliseconds>(tp); // 转换为毫秒精度
```

### 基本语法

#### 头文件包含

``` cpp
#include<chrono>
```


#### 核心方法语法整理
| 组件                 | 方法/操作        | 语法示例                          | 说明                                                   |
| -------------------- | ---------------- | --------------------------------- | ------------------------------------------------------ |
| 时钟（Clock）        | 获取当前时间点   | `Clock::now()`                    | 返回`Clock::time_point`类型（如`system_clock::now()`） |
| 时间点（time_point） | 计算与纪元的间隔 | `tp.time_since_epoch()`           | 返回`Duration`类型（从时钟纪元到`tp`的时长）           |
| 时间点               | 与时长加减       | `tp + dur` 或 `tp - dur`          | 返回新的`time_point`（`dur`为`Duration`类型）          |
| 时间点               | 两个时间点相减   | `tp2 - tp1`                       | 返回`Duration`类型（时间间隔）                         |
| 时长（duration）     | 获取计数         | `dur.count()`                     | 返回`Rep`类型（如`milliseconds(500).count()`返回500）  |
| 时长                 | 单位转换         | `duration_cast<目标时长>(源时长)` | 类型安全转换（如`duration_cast<seconds>(ms)`）         |
| system_clock         | 转换为C风格时间  | `system_clock::to_time_t(tp)`     | 将`system_clock`的时间点转为`std::time_t`              |


#### 综合示例
##### 示例1：用`steady_clock`测量代码执行时间（计时场景）
`steady_clock`是单调时钟，适合测量时间间隔（如函数执行耗时）。

```cpp
#include <iostream>
#include <chrono> // 包含chrono库
#include <thread> // 用于sleep_for（模拟耗时操作）

using namespace std;
using namespace chrono; // 简化命名空间

int main() {
    // 1. 获取起始时间点（steady_clock的now()方法）
    steady_clock::time_point start = steady_clock::now();

    // 2. 模拟耗时操作（休眠500毫秒）
    this_thread::sleep_for(milliseconds(500)); // 用duration指定休眠时长

    // 3. 获取结束时间点
    steady_clock::time_point end = steady_clock::now();

    // 4. 计算时间间隔（时间点相减得到duration）
    steady_clock::duration elapsed = end - start;

    // 5. 转换单位并输出（毫秒->秒，保留小数）
    // 注意：用double作为计数类型时可直接转换（无需duration_cast截断）
    double elapsed_seconds = duration<double>(elapsed).count();
    cout << "耗时: " << elapsed_seconds << " 秒" << endl;

    // 也可以转换为整数毫秒（截断）
    auto elapsed_ms = duration_cast<milliseconds>(elapsed).count();
    cout << "耗时: " << elapsed_ms << " 毫秒" << endl;

    return 0;
}
```

**输出（接近）**：  
```
耗时: 0.500123 秒  
耗时: 500 毫秒  
```


##### 示例2：用`system_clock`获取当前日历时间（日期时间场景）
`system_clock`关联系统时间，可转换为年月日时分秒格式。

```cpp
#include <iostream>
#include <chrono>
#include <ctime> // 包含C风格时间函数（localtime等）

using namespace std;
using namespace chrono;

int main() {
    // 1. 获取当前系统时间点（system_clock的now()方法）
    system_clock::time_point now_tp = system_clock::now();

    // 2. 转换为C风格time_t（便于格式化）
    time_t now_c = system_clock::to_time_t(now_tp);

    // 3. 格式化输出本地时间（年月日时分秒）
    tm* local_tm = localtime(&now_c); // 转为本地时区时间结构
    cout << "当前本地时间: " 
         << local_tm->tm_year + 1900 << "年"  // tm_year是从1900开始的偏移
         << local_tm->tm_mon + 1 << "月"      // tm_mon是0-11
         << local_tm->tm_mday << "日 "
         << local_tm->tm_hour << ":"
         << local_tm->tm_min << ":"
         << local_tm->tm_sec << endl;

    // 4. 计算从纪元（1970-01-01 00:00:00 UTC）到现在的总秒数
    seconds since_epoch = duration_cast<seconds>(now_tp.time_since_epoch());
    cout << "从纪元到现在的总秒数: " << since_epoch.count() << endl;

    return 0;
}
```

**输出（示例）**：  
```
当前本地时间: 2025年10月12日 15:30:45  
从纪元到现在的总秒数: 1750000000  
```


#### 关键说明
1. **时钟选择**：计时用`steady_clock`（防时间回溯），日历时间用`system_clock`。  
2. **单位转换**：不同时长单位转换必须用`duration_cast`（整数类型），或直接用`duration<double>`（小数类型，自动转换）。  
3. **时间点运算**：时间点±时长=新时间点，两个时间点相减=时长（间隔）。  
4. **格式化输出**：`system_clock`需通过`to_time_t`转为C风格时间，再用`localtime`/`gmtime`格式化。  

通过这两个例子，可以清晰看到时钟、时间点、时长的协同工作方式，覆盖了chrono库的核心用法。

## `fstream`标准库

在 C++ 中，` <fstream>` 是标准库中用于文件输入输出操作的类。它提供了一种方便的方式来读写文件。

`fstream`是`iostream`库的一部分，支持文本和二进制文件的读写。

`fstream`类是`iostream`库中的一个类，它继承自`istream`和`ostream`类，这意味着它既可以用于输入也可以用于输出。

### `fstream`库概述与核心类  
`fstream`库是C++标准库中用于文件操作的核心库，提供了对文件的输入（读取）、输出（写入）及双向操作的能力。使用前需包含头文件 `<fstream>`，并通常需要引入命名空间 `std`（或使用 `std::` 前缀）。  

核心类包括：  
- `ifstream`：输入文件流，专门用于从文件读取数据（继承自 `istream`）。  
- `ofstream`：输出文件流，专门用于向文件写入数据（继承自 `ostream`）。  
- `fstream`：双向文件流，可同时进行读写操作（继承自 `iostream`）。  


### 文件打开操作（open()方法）  
文件操作前需先“打开”文件，`ifstream`/`ofstream`/`fstream` 均通过 `open()` 方法或构造函数实现打开。  

#### 语法  
- 通过 `open()` 方法打开：  
  ```cpp  
  void open(const char* filename, ios_base::openmode mode);  
  ```
- 通过构造函数打开（更简洁）：  
  ```cpp  
  // ifstream示例  
  ifstream inFile("filename", mode);  
  // ofstream示例  
  ofstream outFile("filename", mode);  
  // fstream示例  
  fstream ioFile("filename", mode);  
  ```

#### 参数说明  
- `filename`：字符串，指定文件路径（绝对路径或相对路径）。  
- `mode`：打开模式（可组合使用，用 `|` 连接），常用模式如下：  

  | 模式          | 含义                                          | 适用类               |
  | ------------- | --------------------------------------------- | -------------------- |
  | `ios::in`     | 以读方式打开（文件需存在）                    | `ifstream`/`fstream` |
  | `ios::out`    | 以写方式打开（文件不存在则创建）              | `ofstream`/`fstream` |
  | `ios::app`    | 写操作时数据追加到文件末尾                    | `ofstream`/`fstream` |
  | `ios::trunc`  | 打开时清空文件原有内容（默认配合 `ios::out`） | `ofstream`/`fstream` |
  | `ios::binary` | 以二进制模式操作（默认是文本模式）            | 所有类               |
  | `ios::ate`    | 打开后定位到文件末尾                          | 所有类               |

#### 示例  
```cpp  
// 以“写+清空”模式打开文本文件（默认模式，可省略mode）  
ofstream out("test.txt");  
// 以“读+二进制”模式打开文件  
ifstream in("data.bin", ios::in | ios::binary);  
// 以“读写+追加”模式打开文件  
fstream io("log.txt", ios::in | ios::out | ios::app);  
```


### 文件读写操作  
根据流类型（输入/输出/双向），可使用不同方法读写文件，分为文本模式和二进制模式。  


#### 1. 文本模式读写（默认）  
- **输出（写入）**：  
  - `<<` 运算符：向文件写入数据（类似 `cout`）。  
    语法：`流对象 << 数据;`  
    示例：`outFile << "Hello" << 123 << endl;`  

  - `put(char c)`：写入单个字符。  
    语法：`流对象.put(c);`  
    示例：`outFile.put('A');`  


- **输入（读取）**：  
  - `>>` 运算符：从文件读取数据（类似 `cin`，遇空格/换行终止）。  
    语法：`流对象 >> 变量;`  
    示例：`int x; inFile >> x;`  

  - `get(char& c)`：读取单个字符（包括空格/换行）。  
    语法：`流对象.get(c);`  
    示例：`char c; inFile.get(c);`  

  - `getline(char* buf, streamsize n)`：读取一行字符（最多 `n-1` 个，遇换行终止）。  
    语法：`流对象.getline(buf, n);`  
    示例：`char buf[100]; inFile.getline(buf, 100);`  


#### 2. 二进制模式读写  
需配合 `ios::binary` 模式，直接操作字节数据。  
- `write(const char* buf, streamsize n)`：写入 `n` 个字节。  
  语法：`流对象.write((const char*)&数据, sizeof(数据));`  
  示例：`int num = 100; outFile.write((const char*)&num, sizeof(num));`  

- `read(char* buf, streamsize n)`：读取 `n` 个字节。  
  语法：`流对象.read((char*)&变量, sizeof(变量));`  
  示例：`int num; inFile.read((char*)&num, sizeof(num));`  


### 文件关闭操作（close()方法）  
文件操作完成后需关闭，释放系统资源（否则可能导致数据未写入磁盘）。  

#### 语法  
```cpp  
void close();  
```

#### 示例  
```cpp  
ofstream out("test.txt");  
// 写入操作...  
out.close(); // 关闭文件  
```


### 文件状态检查方法  
通过以下方法判断文件流的状态，返回 `bool` 值：  

| 方法     | 含义                             |
| -------- | -------------------------------- |
| `good()` | 流状态正常（无错误）             |
| `eof()`  | 已到达文件末尾（end of file）    |
| `fail()` | 操作失败（如打开不存在的读文件） |
| `bad()`  | 严重错误（如硬件故障）           |

#### 示例  
```cpp  
ifstream in("test.txt");  
if (!in.good()) { // 检查是否正常打开  
  cout << "文件打开失败" << endl;  
}  
while (!in.eof()) { // 未到文件末尾则循环读取  
  string s;  
  in >> s;  
}  
```


### 文件定位与指针操作  
文件流有“读指针”（`get` 指针）和“写指针”（`put` 指针），用于定位读写位置（支持随机访问）。  


#### 1. 获取当前指针位置  
- `tellg()`：返回读指针当前位置（相对于文件开头的字节数）。  
  语法：`streampos tellg();`  
  示例：`cout << "当前读位置：" << inFile.tellg() << endl;`  

- `tellp()`：返回写指针当前位置。  
  语法：`streampos tellp();`  
  示例：`cout << "当前写位置：" << outFile.tellp() << endl;`  


#### 2. 移动指针位置  
- `seekg(streampos pos)`：将读指针移动到 `pos` 字节处（从文件开头）。  
- `seekg(streamoff off, ios_base::seekdir dir)`：相对位置移动读指针。  
- `seekp(...)`：移动写指针（参数同上）。  

参数 `dir` 可选值：  
- `ios::beg`：从文件开头（默认）。  
- `ios::cur`：从当前位置。  
- `ios::end`：从文件末尾。  

#### 示例  
```cpp  
fstream io("data.txt", ios::in | ios::out);  
io.seekg(5); // 读指针移到第5字节（从开头）  
io.seekp(-3, ios::cur); // 写指针从当前位置向前移3字节  
io.seekg(0, ios::end); // 读指针移到文件末尾（获取文件大小）  
int fileSize = io.tellg();  
```


### 其他常用方法  
- `flush()`：强制刷新输出缓冲区（将数据立即写入文件，无需等待缓冲区满）。  
  语法：`流对象.flush();`  
  示例：`outFile << "临时数据"; outFile.flush();`  

- `ignore(streamsize n = 1, int delim = EOF)`：跳过 `n` 个字符或直到遇到 `delim`（默认跳过1个字符）。  
  语法：`流对象.ignore(n, delim);`  
  示例：`inFile.ignore(5); // 跳过5个字符`
