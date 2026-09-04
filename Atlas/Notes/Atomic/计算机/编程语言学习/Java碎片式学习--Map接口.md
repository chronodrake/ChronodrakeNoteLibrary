---
topic: "Map接口"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# Map接口

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

Map是一个非常重要的接口，以致于先学Map

- Map是一个接口，也就是有很多具体实现，hash表是其中非常好的一种
- 基于哈希函数有
  - Hashtable：线程不安全，但是效率高，允许null，适合单线程
  - HashMap：线程安全，不允许null，低，几乎不用
  - ConcurrentHashMap：线程安全，键null不允许，效率可以，多线程并发使用
- Map<K,V>是其顶层接口，HashMap是其实现类，通过泛型指定键（K）和值（V）

```java
        Map<String, Integer> fruitMap = new HashMap<>();
```

- 存取方法：

  - **put 方法**：核心是 “键唯一”，若插入重复键，新值会覆盖旧值；允许`null`键（仅 1 个）和`null`值。

  - **get/getOrDefault**：`get(key)`根据键查值，键不存在返回`null`；`getOrDefault(key, 默认值)`更安全，避免空指针异常
- 判断是否存在的方法：

```java
boolean containsKey(Object key);
```

- Map是键值对的集合，但是单个键值对需要用`Map.entry<K,V>`查找，需要将其转成`entry`的集合
  - 关于`entry`：
    - **`Entry`（全称 `Map.Entry`）**：是 `Map` 接口的**静态内部接口**（一种引用类型），代表 Map 中的「单个键值对」；
    - **`entrySet()`**：是 `Map` 接口定义的**成员方法（实例方法）**，返回值是 `Set<Map.Entry<K,V>>` 类型，作用是获取 Map 中「所有键值对（Entry 对象）」的集合
    - `Map` 是 “键值对的集合”，但单个键值对（比如 `{"苹果":5}`）需要一个类型来封装，这个类型就是 `Map.Entry`—— 它是 `Map` 接口里嵌套定义的**静态内部接口**（所以可以直接用 `Map.Entry<K,V>` 声明变量，无需先创建 Map 对象）
    - `Map.Entry` 是接口，本身不能实例化，Map 的实现类（如 HashMap、TreeMap）会提供它的具体实现
      - For example:`static class Node<K,V> implements Map.Entry<K,V>`


```java
        for (Map.Entry<String, Integer> entry : fruitMap.entrySet()) {
            String key = entry.getKey();
            Integer value = entry.getValue();
            System.out.println(key + "：" + value);
        }
```

- Map的`foreach`遍历

FP 写法：`Map.forEach()`（基于 `BiConsumer`）

```java
        // FP 写法 1：Lambda 表达式
        System.out.println("\n【FP 遍历（Lambda）】");
        fruitMap.forEach((key, value) -> System.out.println(key + "：" + value));

        // FP 写法 2：方法引用
        fruitMap.forEach(MapFPForEach::printFruit);

    // 自定义方法
    private static void printFruit(String key, Integer value) {
        System.out.println(key + "：" + value);
    }
```

- Map的filter过滤

  Map 本身没有直接的 `stream()` 方法，需先通过 `entrySet().stream()` 转为 `Stream<Map.Entry<K,V>>`，再进行 FP 操作

```Java
        Map<String, Integer> fpFilterMap = fruitMap.entrySet().stream()
                .filter(entry -> entry.getValue() > 5) // 过滤条件：值>5
                .collect(Collectors.toMap(
                        Map.Entry::getKey,   // 新Map的键：原键
                        Map.Entry::getValue  // 新Map的值：原值
                ));
```

- Map的安全访问

```java 
freqToMap.computeIfAbsent(1, k -> new LinkedHashMap<>()).put(key, value);
```

如果这里的键`1`对应的值为空，则执行后面的lambda表达式，填入哈希表，这样子可以防止空值

- Map的对键的操作，安全调整键的内容

```java
keyToFreq.merge(key, 1, Integer::sum);
```

这是 Java 8 引入的 `Map.merge()` 方法结合 **方法引用** 的经典用法，核心作用是**简化「键存在则更新值、不存在则插入默认值」的逻辑**，最常用于**统计频率 / 计数**场景。

**第一个参数 `key`**：要操作的 Map 键。

**第二个参数 **：「默认值」—— 如果 `key` 不存在于 Map 中，就直接把 `1` 作为 `key` 的值存入。

**第三个参数 `Integer::sum`**：「重映射函数」—— 如果 `key` 已存在，就用这个函数计算**旧值**和 新值（即第二个参数） 的结果，更新到 Map 中。
