---
topic: "捕获异常对象并获取详情"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 捕获异常对象并获取详情

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

用 `as 变量名` 可以获取异常对象本身，从而打印错误详情：

```python
try:
    open("不存在的文件.txt")
except FileNotFoundError as e:
    print(f"文件未找到：{e}")  # 输出：文件未找到：[Errno 2] No such file or directory: '不存在的文件.txt'
```

`else` 块**仅在 `try` 块没有抛出任何异常时执行**，适合放置 “只有成功执行 `try` 后才需要运行” 的代码：

```python
try:
    num = int(input("输入整数: "))
except ValueError:
    print("输入无效！")
else:
    print(f"输入的整数是 {num}，平方是 {num**2}")  # 仅输入有效时执行
```

`finally` 块**无论 `try` 块是否抛出异常，甚至 `except`/`else` 中有 `return` 语句，都会执行**，通常用于**资源清理**（如关闭文件、释放数据库连接等）：

```python
file = None
try:
    file = open("test.txt", "r")
    content = file.read()
    print(content)
except FileNotFoundError:
    print("文件不存在")
finally:
    if file:
        file.close()  # 无论是否出错，都会关闭文件
```
