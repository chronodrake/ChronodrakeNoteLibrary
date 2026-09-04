---
topic: "函数式接口"
source: "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
source_path: "计算机/编程语言学习/Java碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]"
---
# 函数式接口

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Java碎片式学习]]

只有**一个抽象方法**的接口（可含默认方法 / 静态方法），是 FP 的「载体」

**接口名** 			**抽象方法** 			**作用** 			**示例场景**

Consumer<T>	   accept(T t)		      接收参数	         无返回值	   遍历（消费元素）

Predicate<T>	     test(T t)			   接收参数	        返回布尔值        过滤元素

"Function<T,R>"	apply(T t)			接收 T 类型，	返回 R 类型	转换元素（键 / 值）

Supplier<T>	       get()				无参数		    返回 T 类型	生成新对象
