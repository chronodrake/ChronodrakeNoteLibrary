---
topic: "Deque 接口"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# Deque 接口

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

Deque（Double Ended Queue，双端队列）是 Java 集合框架中 `Queue` 接口的子接口，代表**有序、可重复、支持在头部和尾部同时进行插入/删除操作**的线性集合。

- Deque 是一个接口，有多个经典实现类，底层数据结构和适用场景不同：
  - **ArrayDeque**：基于**可变循环数组**，头尾增删效率极高（无链表节点开销），查询性能优于 LinkedList；线程不安全，不允许 `null` 元素，是作为**栈、队列或双端队列**的首选实现。
  - **LinkedList**：基于**双向链表**，同时实现了 `List` 和 `Deque` 接口，头尾增删快，查询慢；线程不安全，允许 `null` 元素，适合需要同时使用 `List` 和 `Deque` 方法的场景。
  - **ConcurrentLinkedDeque**：基于**并发双向链表**，线程安全（无锁 CAS 实现），适合多线程并发场景。
- `Deque<E>` 是其顶层接口，`E` 为元素的泛型类型，常用实现类是 `ArrayDeque`。

```java
        Deque<String> fruitDeque = new ArrayDeque<>();
```

- 核心存取方法（区分“头部”和“尾部”，且分“抛异常”和“返回特殊值”两类）：
  - **插入操作**：
    - `void addFirst(E e)` / `void addLast(E e)`：在头部/尾部插入元素，容量满时抛 `IllegalStateException`。
    - `boolean offerFirst(E e)` / `boolean offerLast(E e)`：在头部/尾部插入元素，容量满时返回 `false`（推荐优先使用）。
  - **删除操作**：
    - `E removeFirst()` / `E removeLast()`：删除并返回头部/尾部元素，队列空时抛 `NoSuchElementException`。
    - `E pollFirst()` / `E pollLast()`：删除并返回头部/尾部元素，队列空时返回 `null`（推荐优先使用）。
  - **获取操作（不删除）**：
    - `E getFirst()` / `E getLast()`：获取头部/尾部元素，队列空时抛 `NoSuchElementException`。
    - `E peekFirst()` / `E peekLast()`：获取头部/尾部元素，队列空时返回 `null`（推荐优先使用）。

- 特殊场景：作为“队列”或“栈”使用
  - **作为 FIFO 队列**：调用 `Queue` 接口的方法，等价于 `addLast` + `pollFirst`。
    ```java
    Deque<String> queue = new ArrayDeque<>();
    queue.offer("苹果"); // 入队（尾部）
    String first = queue.poll(); // 出队（头部）
    ```
  - **作为 LIFO 栈**：Deque 是官方推荐的栈替代类（优于旧的 `Stack` 类），调用 `push`（等价 `addFirst`）、`pop`（等价 `removeFirst`）、`peek`（等价 `peekFirst`）。
    ```java
    Deque<String> stack = new ArrayDeque<>();
    stack.push("香蕉"); // 入栈（头部）
    String top = stack.pop(); // 出栈（头部）
    ```

- 遍历方法：
  - **增强 for 循环**：按从头部到尾部的顺序遍历。
  - **迭代器（Iterator）**：同样按头部到尾部顺序遍历，可安全删除元素。

```java
        // 1. 增强 for 循环
        System.out.println("【增强 for 遍历】");
        for (String fruit : fruitDeque) {
            System.out.println(fruit);
        }

        // 2. 迭代器
        System.out.println("\n【迭代器遍历】");
        Iterator<String> iterator = fruitDeque.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println(fruit);
        }
```

- Deque 的 `foreach` 遍历

FP 写法：`Deque.forEach()`（基于 `Consumer`）

```java
        // FP 写法 1：Lambda 表达式
        System.out.println("\n【FP 遍历（Lambda）】");
        fruitDeque.forEach(fruit -> System.out.println(fruit));

        // FP 写法 2：方法引用
        fruitDeque.forEach(System.out::println);
```

- Deque 的 filter 过滤

Deque 继承自 `Collection`，可直接调用 `stream()` 方法转为流，再进行 FP 操作。

```java
        Deque<String> fpFilterDeque = fruitDeque.stream()
                .filter(fruit -> fruit.startsWith("苹")) // 过滤条件：以“苹”开头
                .collect(Collectors.toCollection(ArrayDeque::new)); // 收集为新的 Deque
```
