---
topic: "6. 维度结构运算"
source: "[[迁移/原始笔记/计算机/编程语言学习/MATLAB 高维数据处理方式]]"
source_path: "计算机/编程语言学习/MATLAB 高维数据处理方式.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/MATLAB 高维数据处理方式]]"
---
# 6. 维度结构运算

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/MATLAB 高维数据处理方式]]

调整数组维度结构的运算，不改变元素值，仅改变排列方式：
- `reshape`：重塑维度，总元素数不变
- `flip(A, dim)`：沿指定维度翻转数组
- `circshift(A, shift, dim)`：沿指定维度循环移位
- `permute`/`ipermute`：维度置换与逆置换
- `squeeze`：压缩尺寸为1的维度

---
