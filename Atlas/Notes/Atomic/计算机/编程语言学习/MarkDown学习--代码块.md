---
topic: "代码块"
source: "[[迁移/原始笔记/计算机/编程语言学习/MarkDown学习]]"
source_path: "计算机/编程语言学习/MarkDown学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/MarkDown学习]]"
---
# 代码块

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/MarkDown学习]]

使用三个反引号开启一个代码块，或使用制表符[^TAB]

[^TAB]:按一次四个空格

**同时在后面加入对应的语言开启语法高亮**：

```cpp
#include<iostream>
using std::cout;
using std::endl;
int main(){
    cout<<"Hello World！"<<endl;
    return 0;
}
```

```javascript {.line-numbers}
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(10));
```

```javascript showLineNumbers
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(x => x * 2);
const sum = doubled.reduce((a, b) => a + b, 0);
console.log(`总和: ${sum}`);
```
