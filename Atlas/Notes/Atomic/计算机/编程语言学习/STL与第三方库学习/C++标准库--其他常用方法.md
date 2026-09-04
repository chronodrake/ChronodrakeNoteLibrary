---
topic: "其他常用方法"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 其他常用方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

- `flush()`：强制刷新输出缓冲区（将数据立即写入文件，无需等待缓冲区满）。  
  语法：`流对象.flush();`  
  示例：`outFile << "临时数据"; outFile.flush();`  

- `ignore(streamsize n = 1, int delim = EOF)`：跳过 `n` 个字符或直到遇到 `delim`（默认跳过1个字符）。  
  语法：`流对象.ignore(n, delim);`  
  示例：`inFile.ignore(5); // 跳过5个字符`
