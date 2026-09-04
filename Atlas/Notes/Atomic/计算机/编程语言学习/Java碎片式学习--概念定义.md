---
topic: "概念定义"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# 概念定义

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

- 个人的定义：Stream是一种时空连续体的表征形式，表征一个状态空间的时空连续变化

- 集合的「处理管道」，支持过滤、映射、聚合等操作

- Java 8 引入的 **Stream 流** 是处理集合（Collection）、数组等数据源的**函数式编程工具**，核心是将 “对数据的操作” 转化为 “管道式的流处理”，大幅简化代码、提升可读性，且天然支持并行处理。

  - **Stream 不是数据结构**：它不存储数据，而是对**数据源（集合、数组、I/O 通道等）** 的 “操作视图”，类似 “管道”—— 数据在管道中流动，经过一系列操作后输出结果。

  - **Stream 是函数式的**：所有操作都依赖 Lambda 表达式或方法引用，不修改原数据源（除非显式收集结果）。

  - **Stream 是延迟执行的**：中间操作（如过滤、转换）不会立即执行，只有遇到**终止操作**（如收集、遍历）时才会触发整个流程。

- Stream的特性：

  - 不修改原数据源：**Stream 操作只会生成新的流或结果，**不会改变原数据源**（比如原 List/Map 保持不变）**
  - 延迟执行（懒加载）：中间操作（如 `filter`、`map`）只是 “记录操作规则”，不会立即执行；只有遇到终止操作（如 `collect`、`forEach`）时，才会按顺序执行所有中间操作 + 终止操作。

  ```java
  List<Integer> list = Arrays.asList(1, 2, 3, 4);
  // 中间操作：filter + map（此时不会执行）
  Stream<Integer> stream = list.stream()
          .filter(n -> {
              System.out.println("filter: " + n);
              return n > 2;
          })
          .map(n -> {
              System.out.println("map: " + n);
              return n * 2;
          });
  
  // 终止操作：collect（此时才触发执行）
  List<Integer> result = stream.collect(Collectors.toList());
  // 输出：
  // filter: 1
  // filter: 2
  // filter: 3
  // map: 3
  // filter: 4
  // map: 4
  ```

  - 只能消费一次：Stream 流被终止操作消费后，**无法再次使用**（会抛出 `IllegalStateException`）。

  ```java
  Stream<Integer> stream = Arrays.asList(1, 2, 3).stream();
  stream.forEach(System.out::println); // 第一次消费，正常
  stream.count(); // 第二次消费，报错：java.lang.IllegalStateException: stream has already been operated upon or closed
  ```

  - 支持并行处理：`parallelStream()` 可创建并行流，底层基于 **Fork/Join 框架** 自动拆分任务、多线程执行，适合大数据量场景
