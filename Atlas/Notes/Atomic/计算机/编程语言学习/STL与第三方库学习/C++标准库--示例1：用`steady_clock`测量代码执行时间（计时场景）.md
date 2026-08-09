---
topic: "示例1：用`steady_clock`测量代码执行时间（计时场景）"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 示例1：用`steady_clock`测量代码执行时间（计时场景）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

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
