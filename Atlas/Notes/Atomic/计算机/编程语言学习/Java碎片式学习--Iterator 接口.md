---
topic: "Iterator 接口"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# Iterator 接口

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

Iterator（迭代器）是 Java 集合框架的**核心工具接口**，属于“迭代器模式”的经典实现，用于**统一、安全地遍历 Collection（List、Set、Queue 等）集合元素**，屏蔽了不同集合内部数据结构（数组、链表、哈希表等）的差异。

- Iterator 是一个独立的工具接口，**不是集合本身**，它通过“游标”机制遍历集合：
  - 核心作用：替代传统的“索引遍历”（仅 List 有索引），实现对所有 Collection 集合的通用遍历；
  - 核心优势：遍历过程中可**安全删除元素**（避免 `ConcurrentModificationException`）；
  - 与 `Iterable` 的关系：`Collection` 接口继承了 `Iterable` 接口，`Iterable` 定义了 `iterator()` 方法，所有 Collection 实现类都必须实现该方法，返回一个专属的 Iterator 实例。
- `Iterator<E>` 是其顶层接口，`E` 为遍历元素的泛型类型。

```java
        // 获取 Iterator 实例（以 List 为例）
        List<String> fruitList = new ArrayList<>();
        fruitList.add("苹果");
        fruitList.add("香蕉");
        Iterator<String> iterator = fruitList.iterator();
```

- 核心方法：
  - **`boolean hasNext()`**：判断是否还有下一个元素，有则返回 `true`，无则返回 `false`（遍历的“判断条件”）。
  - **`E next()`**：返回下一个元素，并将游标向后移动一位（遍历的“获取动作”）；若没有下一个元素，抛 `NoSuchElementException`。
  - **`void remove()`**：删除游标刚刚经过的元素（即上一次 `next()` 返回的元素）；必须在 `next()` 之后调用，且每调用一次 `next()` 只能调用一次 `remove()`，否则抛 `IllegalStateException`。
  - **`void forEachRemaining(Consumer<? super E> action)`**（Java 8+）：函数式编程方法，对剩余所有元素执行指定操作（基于 `Consumer`）。

- 基础遍历示例：
```java
        System.out.println("【Iterator 基础遍历】");
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println(fruit);
        }
```

- 遍历中安全删除元素（核心优势场景）：
```java
        System.out.println("\n【Iterator 安全删除元素】");
        Iterator<String> deleteIterator = fruitList.iterator();
        while (deleteIterator.hasNext()) {
            String fruit = deleteIterator.next();
            if ("香蕉".equals(fruit)) {
                deleteIterator.remove(); // 安全删除，不会抛并发修改异常
            }
        }
        System.out.println("删除后的 List：" + fruitList);
```

- 函数式编程遍历（`forEachRemaining`）：
```java
        System.out.println("\n【Iterator FP 遍历（forEachRemaining）】");
        Iterator<String> fpIterator = fruitList.iterator();
        // Lambda 表达式写法
        fpIterator.forEachRemaining(fruit -> System.out.println(fruit));
        // 方法引用写法
        // fpIterator.forEachRemaining(System.out::println);
```

- 补充：`ListIterator`（Iterator 的子接口，专属 List）
  - 扩展功能：支持**双向遍历**（`hasPrevious()`、`previous()`）、**添加元素**（`add(E e)`）、**修改元素**（`set(E e)`）、获取索引（`nextIndex()`、`previousIndex()`）。
  - 使用示例：
```java
        System.out.println("\n【ListIterator 双向遍历】");
        ListIterator<String> listIterator = fruitList.listIterator();
        // 正向遍历
        System.out.println("正向：");
        while (listIterator.hasNext()) {
            System.out.println(listIterator.next());
        }
        // 反向遍历
        System.out.println("反向：");
        while (listIterator.hasPrevious()) {
            System.out.println(listIterator.previous());
        }
```
