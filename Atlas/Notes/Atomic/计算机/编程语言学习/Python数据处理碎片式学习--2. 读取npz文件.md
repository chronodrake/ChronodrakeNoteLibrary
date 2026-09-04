---
topic: "2. 读取npz文件"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 2. 读取npz文件

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

with np.load("my_data.npz") as npz_file:
    # 查看所有数组名
    print("包含的数组：", npz_file.files)
    # 读取指定数组
    feature = npz_file["feature"]
    label = npz_file["label"]
```
