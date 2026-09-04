---
topic: "创建流"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# 创建流

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

- 可以使用一些容器的接口的成员方法实现，例如集合接口（实现有Map、List等等）
- 或者使用Stream类的静态方法
- 可以用iterate方法创建无限流
- 可以通过I/O通道创建流

<table><thead><tr><th>方式</th><th>代码示例</th><th>说明</th></tr></thead><tbody><tr><td>集合创建</td><td><code>list.stream()</code> / <code>list.parallelStream()</code></td><td>最常用，Collection 接口的默认方法</td></tr><tr><td>数组创建</td><td><code>Arrays.stream(arr)</code></td><td>支持 int []、double []、Object [] 等</td></tr><tr><td>静态方法创建</td><td><code>Stream.of(1, 2, 3)</code> / <code>Stream.of("a", "b")</code></td><td>直接传入多个元素</td></tr><tr><td>无限流创建</td><td><code>Stream.iterate(0, n -&gt; n + 2)</code> / <code>Stream.generate(Math::random)</code></td><td>需配合 <code>limit()</code> 限制数量，否则无限循环</td></tr><tr><td>I/O 通道创建</td><td><code>Files.lines(Paths.get("file.txt"))</code></td><td>读取文件每行作为流元素</td></tr></tbody></table>

```java
// 1. 集合创建流
List<String> list = Arrays.asList("apple", "banana", "orange");
Stream<String> listStream = list.stream();

// 2. 数组创建流
int[] arr = {1, 2, 3};
IntStream arrStream = Arrays.stream(arr);

// 3. Stream.of() 创建流
Stream<Integer> ofStream = Stream.of(1, 2, 3);

// 4. 无限流（配合limit限制）
Stream<Integer> iterateStream = Stream.iterate(0, n -> n + 2).limit(5); // 0,2,4,6,8
Stream<Double> generateStream = Stream.generate(Math::random).limit(3); // 3个随机数
```
