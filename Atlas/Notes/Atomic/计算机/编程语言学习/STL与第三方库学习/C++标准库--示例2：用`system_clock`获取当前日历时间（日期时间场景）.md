---
topic: "示例2：用`system_clock`获取当前日历时间（日期时间场景）"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 示例2：用`system_clock`获取当前日历时间（日期时间场景）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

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
