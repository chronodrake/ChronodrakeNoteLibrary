---
topic: "抽象基类（必须继承 ABC）"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 抽象基类（必须继承 ABC）

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

class Animal(ABC):
    # 用 @abstractmethod 装饰器标记抽象方法
    @abstractmethod
    def make_sound(self):
        # 即使写了实现，子类也必须重写（通常这里仍会加 raise 兜底）
        raise NotImplementedError("子类必须实现 make_sound 方法！")
