---
topic: "持续时间（Durations）"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 持续时间（Durations）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

持续时间表示两个时间点之间的**时间间隔**。

`std::chrono::duration`是模板类，表示两个时间点之间的间隔，定义为：

```cpp
template<class Rep, class Period = std::ratio<1>>
class duration;
```

- `Rep`：计数的类型（如`int`、`double`）。
- `Period`：时间单位（`std::ratio`类型，默认 1 秒）。
