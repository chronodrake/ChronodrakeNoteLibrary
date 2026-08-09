---
topic: "打开文件与智能分割字符串"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 打开文件与智能分割字符串

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

```python
def readlines(filename):
    """
    读取文本文件，返回去除换行符的行列表
    :param filename: 文件路径
    :return: 行内容列表
    """
    with open(filename, 'r') as f:
        # read().splitlines() 比 f.readlines() 更方便，因为会自动去掉 \n
        lines = f.read().splitlines()
    return lines
```

- **`with open(...) as f`**：Python 的上下文管理器，自动处理文件的打开和关闭，避免忘记关闭文件导致资源泄漏
- **`f.read().splitlines()`**：
  - `f.read()`：一次性读取文件全部内容为一个字符串；
  - `.splitlines()`：按换行符（`\n` 或 `\r\n`）分割字符串，并自动去掉每行末尾的换行符。
  - 对比：如果用 `f.readlines()`，返回的列表中每个元素会保留末尾的 `\n`，需要额外处理。
