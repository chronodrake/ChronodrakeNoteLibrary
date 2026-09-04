---
topic: "语法"
source: "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
source_path: "计算机/编程语言学习/STL与第三方库学习/C++标准库.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]"
---
# 语法

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/STL与第三方库学习/C++标准库]]

- 通过 `open()` 方法打开：  
  ```cpp  
  void open(const char* filename, ios_base::openmode mode);  
  ```
- 通过构造函数打开（更简洁）：  
  ```cpp  
  // ifstream示例  
  ifstream inFile("filename", mode);  
  // ofstream示例  
  ofstream outFile("filename", mode);  
  // fstream示例  
  fstream ioFile("filename", mode);  
  ```
