---
topic: "启动线程"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 启动线程

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

t_producer = threading.Thread(target=producer)
t_consumer = threading.Thread(target=consumer, daemon=True)
t_producer.start()
t_consumer.start()
t_producer.join()
q.join()  # 等待队列中所有任务处理完毕
print("所有数据处理完毕")
```

- **这里的生产者-消费者模型类似生物学中对生态系统的生产者-消费者建模，只不过生物学中在生命系统间流动的能量，这里流动的是信息、任务**
