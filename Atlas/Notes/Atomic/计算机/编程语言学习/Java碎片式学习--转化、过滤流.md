---
topic: "转化、过滤流"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# 转化、过滤流

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

中间操作会返回一个**新的 Stream**，可以链式调用（0 个或多个），不会立即执行（懒操作）

<table><thead><tr><th>方法</th><th>作用</th><th>示例</th></tr></thead><tbody><tr><td><code>filter(Predicate&lt;T&gt;)</code></td><td>过滤元素，保留返回 <code>true</code> 的</td><td><code>stream.filter(n -&gt; n &gt; 2)</code></td></tr><tr><td><code>map(Function&lt;T,R&gt;)</code></td><td>转换元素类型（T→R）</td><td><code>stream.map(String::toUpperCase)</code></td></tr><tr><td><code>flatMap(Function&lt;T,Stream&lt;R&gt;&gt;)</code></td><td>扁平化流（将流中的每个元素转成流，再合并）</td><td><code>stream.flatMap(s -&gt; Arrays.stream(s.split("")))</code></td></tr><tr><td><code>sorted()</code> / <code>sorted(Comparator&lt;T&gt;)</code></td><td>排序（自然排序 / 自定义比较器）</td><td><code>stream.sorted(Integer::compareTo)</code></td></tr><tr><td><code>distinct()</code></td><td>去重（基于 <code>equals()</code> 和 <code>hashCode()</code>）</td><td><code>stream.distinct()</code></td></tr><tr><td><code>limit(long n)</code></td><td>截取前 n 个元素</td><td><code>stream.limit(3)</code></td></tr><tr><td><code>skip(long n)</code></td><td>跳过前 n 个元素</td><td><code>stream.skip(2)</code></td></tr></tbody></table>

```java
Map<String, Integer> fruitMap = new HashMap<>();
fruitMap.put("apple", 5);
fruitMap.put("banana", 3);
fruitMap.put("orange", 7);
fruitMap.put("grape", 9);

// 中间操作链式调用：过滤值>5 → 键转大写 → 按值排序
Stream<Map.Entry<String, Integer>> stream = fruitMap.entrySet().stream()
        .filter(entry -> entry.getValue() > 5) // 过滤：值>5
        .map(entry -> new AbstractMap.SimpleEntry<>( // 转换：键转大写
                entry.getKey().toUpperCase(),
                entry.getValue()
        ))
        .sorted(Map.Entry.comparingByValue()); // 排序：按值升序
```
