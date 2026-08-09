---
topic: "终止流"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# 终止流

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

终止操作会**触发整个流的执行**，执行后流关闭，无法再使用

<table><thead><tr><th>方法</th><th>作用</th><th>返回类型</th></tr></thead><tbody><tr><td><code>collect(Collector&lt;T,A,R&gt;)</code></td><td>收集流元素到集合 / Map 等</td><td>R（如 List/Map）</td></tr><tr><td><code>forEach(Consumer&lt;T&gt;)</code></td><td>遍历流元素</td><td>void</td></tr><tr><td><code>count()</code></td><td>统计元素数量</td><td>long</td></tr><tr><td><code>max(Comparator&lt;T&gt;)</code> / <code>min(Comparator&lt;T&gt;)</code></td><td>求最大 / 最小值</td><td>Optional&lt;T&gt;</td></tr><tr><td><code>reduce(BinaryOperator&lt;T&gt;)</code></td><td>归约（将元素合并成一个值）</td><td>Optional&lt;T&gt;</td></tr><tr><td><code>anyMatch(Predicate&lt;T&gt;)</code> / <code>allMatch(Predicate&lt;T&gt;)</code> / <code>noneMatch(Predicate&lt;T&gt;)</code></td><td>判断是否有 / 全部 / 没有元素满足条件</td><td>boolean</td></tr><tr><td><code>findFirst()</code> / <code>findAny()</code></td><td>查找第一个 / 任意一个元素</td><td>Optional&lt;T&gt;</td></tr></tbody></table>

```java
// 承接上面的中间操作，终止操作：收集到List
List<Map.Entry<String, Integer>> result = stream.collect(Collectors.toList());
System.out.println(result); // 输出：[ORANGE=7, GRAPE=9]

// 其他终止操作示例
long count = fruitMap.entrySet().stream().count(); // 统计元素数量：4
Optional<Map.Entry<String, Integer>> maxEntry = fruitMap.entrySet().stream()
        .max(Map.Entry.comparingByValue()); // 求最大值：grape=9
boolean hasLarge = fruitMap.values().stream().anyMatch(v -> v > 8); // 是否有值>8：true
```



**btw关于collect方法：**

- `collect()` 是 Java 8 Stream 流的**终止操作（终端操作）**（执行后流会关闭，无法再操作），核心作用是：**将 Stream 中的元素 “收集” 起来，转换成集合（Map/List/Set）、数值、字符串等任意你想要的数据结构**。

重载方法1：

```java
<R> R collect(Supplier<R> supplier,  // 1. 创建结果容器（比如new HashMap()）
              BiConsumer<R, ? super T> accumulator,  // 2. 累加元素到容器
              BiConsumer<R, R> combiner);  // 3. 并行流时合并多个容器（串行流用不上）
```

重载方法2：

```java
<R, A> R collect(Collector<? super T, A, R> collector);
```

- `Collectors.toMap()` 是 `java.util.stream.Collectors` 工具类提供的静态方法，专门生成一个 `Collector`，用于把 Stream 中的元素收集成 `Map<K, V>`。

<table><thead><tr><th>重载形式</th><th>参数说明</th><th>适用场景</th></tr></thead><tbody><tr><td><code>toMap(Function&lt;? super T, ? extends K&gt; keyMapper, Function&lt;? super T, ? extends V&gt; valueMapper)</code></td><td>① <code>keyMapper</code>：生成 Map 的<strong>键</strong>的规则<div class="container-Uxvbjy md-box-line-break wrapper-GYqxgQ undefined"></div>② <code>valueMapper</code>：生成 Map 的<strong>值</strong>的规则</td><td>无重复键的场景</td></tr><tr><td><code>toMap(keyMapper, valueMapper, BinaryOperator&lt;V&gt; mergeFunction)</code></td><td>新增③ <code>mergeFunction</code>：重复键时的<strong>合并规则</strong></td><td>有重复键的场景（避免报错）</td></tr><tr><td><code>toMap(keyMapper, valueMapper, mergeFunction, Supplier&lt;M&gt; mapSupplier)</code></td><td>新增④ <code>mapSupplier</code>：指定返回的 Map 类型（比如 TreeMap）</td><td>需要自定义 Map 实现类的场景</td></tr></tbody></table>



很多终止操作（如 `max`、`min`、`findFirst`）返回 `Optional<T>`，它是 Java 8 引入的**空安全容器**，用于避免 `NullPointerException`

<table><thead><tr><th>方法</th><th>作用</th><th>示例</th></tr></thead><tbody><tr><td><code>orElse(T other)</code></td><td>有值则返回，否则返回默认值</td><td><code>maxEntry.orElse(null)</code></td></tr><tr><td><code>orElseGet(Supplier&lt;T&gt;)</code></td><td>有值则返回，否则由 Supplier 生成</td><td><code>maxEntry.orElseGet(() -&gt; new AbstractMap.SimpleEntry&lt;&gt;("default", 0))</code></td></tr><tr><td><code>ifPresent(Consumer&lt;T&gt;)</code></td><td>有值则执行 Consumer，否则不执行</td><td><code>maxEntry.ifPresent(e -&gt; System.out.println(e.getKey()))</code></td></tr><tr><td><code>get()</code></td><td>有值则返回，否则抛异常（不推荐）</td><td><code>maxEntry.get()</code></td></tr></tbody></table>

```java
Optional<Map.Entry<String, Integer>> maxEntry = fruitMap.entrySet().stream()
        .max(Map.Entry.comparingByValue());

// 安全取值：有值则打印，否则打印默认
maxEntry.ifPresent(e -> System.out.println("最大值：" + e));
// 或返回默认值
Map.Entry<String, Integer> safeEntry = maxEntry.orElse(new AbstractMap.SimpleEntry<>("default", 0));
```
