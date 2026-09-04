---
topic: "解决中文显示"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 解决中文显示

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

plt.rcParams["font.family"] = ["SimHei", "WenQuanYi Micro Hei", "Heiti TC"]
plt.rcParams["axes.unicode_minus"] = False
```

2. 系统配置文件更改
   1. 找到配置文件路径

运行下面代码查看配置文件位置：

```python
import matplotlib
print(matplotlib.matplotlib_fname())
```

​	2.   修改 `matplotlibrc` 文件

打开文件后，找到并修改这两行：

```ini
font.family : sans-serif
font.sans-serif : SimHei, DejaVu Sans, Arial  # 加入中文字体
axes.unicode_minus : False  # 关闭负号乱码
```

​	3.    清除缓存

```python
import matplotlib
print(matplotlib.get_cachedir())
```

删除这个文件夹里的所有文件，重启 Python 即可永久生效。

**PS：matplotlib可以原生支持内联LaTex公式，只需要`r"$公式$"`**即可
