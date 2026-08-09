---
topic: "时间点（Time Points）"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 时间点（Time Points）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

时间点表示一个特定的时间点，通常与某个特定的时钟相关联。

`std::chrono::time_point`是模板类，表示某个时钟下的特定 “瞬间”，定义为：

```cpp
template<class Clock, class Duration = typename Clock::duration>
class time_point;
```

- `Clock`：关联的时钟（如`system_clock`）。
- `Duration`：时间点的精度（默认使用时钟的`duration`）。
