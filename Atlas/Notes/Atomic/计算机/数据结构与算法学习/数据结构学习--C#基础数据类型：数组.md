---
topic: "C#基础数据类型：数组"
source: "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
source_path: "计算机/数据结构与算法学习/数据结构学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
---
# C#基础数据类型：数组

> [!source] 原始来源：[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]

不同于C++的数组不new就开在栈上，数组一定开在堆内存上，由GC机制自动回收，减少内存泄漏风险

int[]（数组）是基础数据结构，是所有集合容器的「底层基石」（大部分容器最终都会用数组存储数据），即使它实现了IEnumerable等集合接口，也不会被归为 “容器 / 集合类”，更不是 List 的子类 / 实现类。

`List<int>`是`System.Collections.Generic`命名空间下的**泛型集合容器**，它的**底层实现就是`int[]`**（List 是对数组的**封装增强**），二者的关系是「底层实现」和「上层工具」：

- `int[]`：基础结构，**固定大小**，无内置的增 / 删 / 扩容方法，仅提供`Length`（长度）、`Sort()`、`CopyTo()`等基础方法；
- `List<int>`：封装后的容器，**动态大小**，提供`Add()`/`Remove()`/`Insert()`/`Resize()`等便捷操作，当内部数组存满时，会自动创建更大的新数组并复制数据（透明扩容）。

可以将动态数组与List链表之间相互转换

```cs
// int[] 转 List<int>
int[] intArr = new int[] {1,2,3};
List<int> intList = intArr.ToList();

// List<int> 转 int[]
int[] newIntArr = intList.ToArray();
```

CS也抄了JavaScript的var，可以做块级作用域的内存管理

    ```cs
            int[] arr = Enumerable.Repeat(1, length).ToArray();
    ```

使用超糖方法对静态数组赋初值

C#堆语法

```cs
Enqueue(TElement, TPriority)	入队：添加元素并指定优先级，内部自动调整堆结构
Dequeue()	出队：移除并返回堆顶元素（优先级最小的元素），内部自动调整堆结构
Peek()	查看堆顶元素（不移除），返回优先级最小的元素
Count	获取队列中当前的元素个数
Clear()	清空队列
```
