---
topic: "核心方法语法整理"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 核心方法语法整理

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

| 组件                 | 方法/操作        | 语法示例                          | 说明                                                   |
| -------------------- | ---------------- | --------------------------------- | ------------------------------------------------------ |
| 时钟（Clock）        | 获取当前时间点   | `Clock::now()`                    | 返回`Clock::time_point`类型（如`system_clock::now()`） |
| 时间点（time_point） | 计算与纪元的间隔 | `tp.time_since_epoch()`           | 返回`Duration`类型（从时钟纪元到`tp`的时长）           |
| 时间点               | 与时长加减       | `tp + dur` 或 `tp - dur`          | 返回新的`time_point`（`dur`为`Duration`类型）          |
| 时间点               | 两个时间点相减   | `tp2 - tp1`                       | 返回`Duration`类型（时间间隔）                         |
| 时长（duration）     | 获取计数         | `dur.count()`                     | 返回`Rep`类型（如`milliseconds(500).count()`返回500）  |
| 时长                 | 单位转换         | `duration_cast<目标时长>(源时长)` | 类型安全转换（如`duration_cast<seconds>(ms)`）         |
| system_clock         | 转换为C风格时间  | `system_clock::to_time_t(tp)`     | 将`system_clock`的时间点转为`std::time_t`              |
