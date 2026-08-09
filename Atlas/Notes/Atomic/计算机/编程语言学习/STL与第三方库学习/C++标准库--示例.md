---
topic: "示例"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 示例

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

```cpp  
// 以“写+清空”模式打开文本文件（默认模式，可省略mode）  
ofstream out("test.txt");  
// 以“读+二进制”模式打开文件  
ifstream in("data.bin", ios::in | ios::binary);  
// 以“读写+追加”模式打开文件  
fstream io("log.txt", ios::in | ios::out | ios::app);  
```
