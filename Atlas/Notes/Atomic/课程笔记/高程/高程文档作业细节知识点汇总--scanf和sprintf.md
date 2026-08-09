---
topic: "scanf和sprintf"
source: "[[迁移/原始笔记/课程笔记/高程/高程文档作业细节知识点汇总]]"
source_path: "课程笔记/高程/高程文档作业细节知识点汇总.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/课程笔记/高程/高程文档作业细节知识点汇总]]"
---
# scanf和sprintf

> [!source] 原始来源：[[迁移/原始笔记/课程笔记/高程/高程文档作业细节知识点汇总]]

★ 将格式化输出的内容放入字符串中

  int sprintf(字符数组，"格式串", 输出表列);

  ● 返回值是输出字符的个数(同printf)

  ● 字符数组要有足够空间容纳输出的数据(否则越界错)

  ● 格式串同printf

  ● VS下需加 #define _CRT_SECURE_NO_WARNINGS

 

★ 从字符串中进行格式化输入

  int sscanf(字符数组，"格式串", 输入地址表列);

  ● 返回值是正确读入的输入数据的个数(同scanf)

  ● 格式串同scanf

  ● VS下需加 #define _CRT_SECURE_NO_WARNINGS
