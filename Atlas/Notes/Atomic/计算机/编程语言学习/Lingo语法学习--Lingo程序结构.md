---
topic: "Lingo程序结构"
source: "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
source_path: "计算机/编程语言学习/Lingo语法学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]"
---
# Lingo程序结构

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Lingo语法学习]]

***完整***的Lingo包含以下结构

```
model:
    ! 1. 集合定义
    sets:
        集合名 ...;
    endsets

    ! 2. 数据赋值
    data:
        属性 = ...;
    enddata

    ! 3. 目标函数（max 或 min）
    [目标名] max/min = 表达式;

    ! 4. 约束条件
    @for(集合名: 约束表达式);
    ...

    ! 5. 可选：计算或输出（calc段）
    calc:
        ...
    endcalc
end
```

***<mark>每一段都要进行严格的标识</mark>***
