# Java碎片式学习

## 前言

Java对我来说是一个非常强大优雅的语言（现印象）

但是可惜的是我不打算系统地学习它

而是会零散地学一些其特色概念并运用

在ai的帮助下

现将一些东西整理成笔记并持续更新



## 数据类型学习

### Integer 

- **从Haskell范畴中借来的类型**（编程语言的事情怎么能叫借呢），这里叫**不可变类**

- 这个类型可以理解为整数的集合

​	在 Java 中，**`Integer` 是不可变类（Immutable Class）**，这意味着它的对象一旦创建，其内部的值就无法被修改。因此，**`Integer` 不需要深拷贝**—— 直接复制引用（浅拷贝）就足够安全，因为多个引用指向同一个 `Integer` 对象时，彼此不会互相影响。



## 接口学习

### Deque 接口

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

### List 接口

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

### Map接口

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

### Iterator 接口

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



## OOP学习

### `final`关键字

#### final 修饰类

- 核心作用：**被 final 修饰的类，不可被继承，没有子类**。

- 关键说明：

  1. 一旦类被 final 修饰，所有试图继承它的操作都会直接编译报错。
  2. Java 典型的 final 类：`String`、`Integer`等基础包装类、`Math`工具类，目的是保证类的行为不可被篡改，保障基础能力的安全性与一致性。
  3. 隐含规则：final 类中的所有成员方法，都会被隐式加上 final 修饰（类无法被继承，方法自然无法被重写），但成员变量不会自动获得 final 特性。


------

#### final 修饰方法

- 核心作用：**被 final 修饰的实例方法，不可被子类重写（Override）**。

- 关键说明：

  1. 仅限制重写，不限制重载：final 方法可以在同一个类中被重载（方法名相同、参数列表不同），无任何冲突。
  2. 无意义场景：`private` 方法本身对子类不可见、无法被重写，因此给 private 方法加 final 没有实际意义。
  3. 用途：锁定父类中核心、稳定的业务逻辑，不希望子类修改，保证父类逻辑的一致性；早期 JVM 会对 final 方法做内联优化，现代 JVM 已大幅弱化该收益。


------

#### final 修饰变量

核心总规则：**final 修饰的变量，只能被赋值一次，赋值后其值 / 引用地址不可再修改**。根据变量类型，有严格的初始化规则和注意事项。

##### 修饰成员变量

- 强制要求：**必须显式初始化，无默认值**，未完成初始化会直接编译报错（普通成员变量有默认初始值，final 变量没有）。

- 合法的初始化时机：

  - 实例 final 变量：定义时直接赋值，或在类的构造方法中完成赋值。

  - 静态 final 变量：又称全局常量，习惯全大写命名，只能在定义时直接赋值，或在静态代码块中完成赋值。

    示例：

    ```java
    public static final int MAX_PAGE_SIZE = 100;
    ```
  

#####  修饰局部变量

- 规则：可以先声明、后赋值，但全程只能赋值一次，赋值后不可修改。
- 经典使用场景：Java 8 及以上版本中，匿名内部类、Lambda 表达式中引用的局部变量，必须是 final 修饰，或「effectively final」（实际未被修改，编译器隐式判定）。

#####  修饰方法形参

- 核心作用：约束方法内部无法修改传入的参数值，仅可读取，避免误改入参导致的业务问题。

final 修饰**引用类型变量**时，约束的是**变量的引用地址不可变**，而非引用指向的对象的内容不可变！

```
final List<String> list = new ArrayList<>();
list.add("test"); // 合法，修改的是对象的内容，引用地址未变
list = new ArrayList<>(); // 编译报错，试图修改引用地址
```

------

#### 一些约束

1. **final 与 abstract 完全互斥**：abstract 的核心是「待实现、待继承 / 重写」，final 的核心是「不可继承 / 重写」，二者同时使用会直接编译报错。
2. **线程安全特性**：JMM（Java 内存模型）规定，final 修饰的成员变量，能保证多线程环境下的安全发布，避免指令重排导致的「未初始化完全的对象逸出」问题，是不可变类线程安全的核心保障。
3. **使用原则**：不要为了所谓的 “性能提升” 强行加 final，现代 JVM 对非 final 方法也能做深度优化。优先基于语义使用：当你希望类不可被继承、方法不可被重写、变量赋值后不可修改时，再使用 final。

## FP学习

### FP的实现

#### 函数式接口

只有**一个抽象方法**的接口（可含默认方法 / 静态方法），是 FP 的「载体」

**接口名** 			**抽象方法** 			**作用** 			**示例场景**

Consumer<T>	   accept(T t)		      接收参数	         无返回值	   遍历（消费元素）

Predicate<T>	     test(T t)			   接收参数	        返回布尔值        过滤元素

"Function<T,R>"	apply(T t)			接收 T 类型，	返回 R 类型	转换元素（键 / 值）

Supplier<T>	       get()				无参数		    返回 T 类型	生成新对象

#### Lambda 表达式

简化函数式接口的实现，语法：`(参数) -> { 逻辑 }`（单行逻辑可省略 `{}` 和 `return`）

例：`(k, v) -> System.out.println(k + ":" + v)` 是 `BiConsumer<String, Integer>` 的 Lambda 实现。

#### Stream 流

##### 概念定义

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



##### 概念实现

###### 创建流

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



###### 转化、过滤流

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



###### 终止流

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



###### 并行计算中的流操作

通过 `parallelStream()` 或 `stream().parallel()` 可创建并行流，底层基于 **Fork/Join 框架** 自动将任务拆分成多个子任务，多线程并行执行，最后合并结果。

适用于：

- 大数据量（如元素数 > 10000）；
- 计算密集型任务（如复杂的数学计算）；
- 无状态操作（每个元素的处理不依赖其他元素）**即：我们这里的函数参数都是纯函数**

**涉及并行需要注意线程安全口牙！**

