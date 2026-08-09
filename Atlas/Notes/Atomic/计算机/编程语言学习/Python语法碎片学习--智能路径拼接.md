---
topic: "智能路径拼接"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 智能路径拼接

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- 通过 `os.path.dirname` + `os.path.join` 实现**跨平台的安全路径拼接**

```python
 fpath = os.path.join(os.path.dirname(__file__), "splits", self.opt.split, "phantom_all_{}_fw.txt")
```

- `os.path.join`可以实现文件路径的智能拼接：自动略去分隔符，适配不同系统 

- 魔法属性`__file__`可以获得当前运行Python脚本的路径（包含文件）
  - 可以使用`{}`+`format`格式化更改字符串

- 字符串方法：`str.format()`自动替换字符串的内容，实现字符串的格式化输出（可以加控制字符）
