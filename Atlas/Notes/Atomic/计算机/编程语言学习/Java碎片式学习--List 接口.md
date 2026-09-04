---
topic: "List 接口"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# List 接口

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

List 是 Java 集合框架中最常用的接口之一，作为 `Collection` 的子接口，它代表**有序（按插入顺序保存）、可重复、带索引**的元素集合。

- List 是一个接口，有多个经典实现类，底层数据结构不同，适用场景差异明显：
  - **ArrayList**：基于**动态数组**，查询快（通过索引直接定位），中间增删慢（需移动元素）；线程不安全，允许 `null` 元素，是日常开发的首选。
  - **LinkedList**：基于**双向链表**，头尾增删极快，查询慢（需遍历链表）；线程不安全，允许 `null` 元素，适合频繁在首尾操作元素的场景。
  - **Vector**：基于数组，线程安全（方法默认加 `synchronized`），但效率低，已很少使用。
- `List<E>` 是其顶层接口，`E` 为元素的泛型类型，常用实现类是 `ArrayList`。

```java
        List<String> fruitList = new ArrayList<>();
```

- 存取方法：
  - **add 方法**：可在末尾直接添加元素，也可在指定索引插入元素（后续元素后移）；允许 `null` 元素。
  - **get 方法**：通过**索引（从 0 开始）**获取元素，是 List 区别于 Set 的核心方法。
  - **set 方法**：替换指定索引的元素，返回被替换的旧值。
  - **remove 方法**：可按索引删除（返回被删元素），也可按对象删除（删除第一个匹配元素）。

- 判断是否存在的方法：
```java
boolean contains(Object o); // 判断是否包含某元素
int indexOf(Object o);      // 返回元素第一次出现的索引，不存在返回 -1
int lastIndexOf(Object o);  // 返回元素最后一次出现的索引
```

- List 是“有序元素的集合”，因自带索引，遍历方式比 Map 更灵活：
  - **普通 for 循环**：利用索引遍历，适合需要操作索引的场景。
  - **增强 for 循环**：最常用的遍历方式，代码简洁。
  - **迭代器（Iterator）**：遍历过程中可安全删除元素。

```java
        // 1. 普通 for 循环（利用索引）
        System.out.println("【普通 for 遍历】");
        for (int i = 0; i < fruitList.size(); i++) {
            String fruit = fruitList.get(i);
            System.out.println(fruit);
        }

        // 2. 增强 for 循环
        System.out.println("\n【增强 for 遍历】");
        for (String fruit : fruitList) {
            System.out.println(fruit);
        }

        // 3. 迭代器（可安全删除元素）
        System.out.println("\n【迭代器遍历】");
        Iterator<String> iterator = fruitList.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println(fruit);
        }
```

- List 的 `foreach` 遍历

FP 写法：`List.forEach()`（基于 `Consumer`）

```java
        // FP 写法 1：Lambda 表达式
        System.out.println("\n【FP 遍历（Lambda）】");
        fruitList.forEach(fruit -> System.out.println(fruit));

        // FP 写法 2：方法引用
        fruitList.forEach(System.out::println);
```

- List 的 filter 过滤

List 继承自 `Collection`，可直接调用 `stream()` 方法转为流，再进行 FP 操作。

```java
        List<String> fpFilterList = fruitList.stream()
                .filter(fruit -> fruit.length() > 3) // 过滤条件：元素长度>3
                .collect(Collectors.toList());        // 收集为新的 List
```
