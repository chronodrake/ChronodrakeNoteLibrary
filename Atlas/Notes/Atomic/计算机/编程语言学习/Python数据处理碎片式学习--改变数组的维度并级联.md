---
topic: "改变数组的维度并级联"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 改变数组的维度并级联

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

- 可以使用`data[:,np.newaxis]`更改数组维度
  - 对数组进行重新访问可以实现数组维度的更改
  - 我们可以在访问数组的使用使用newaxis对象
- 可以使用`np.concatenate`进行轴向的级联，按照从0到高从外到内

```python
result = np.concatenate((data, data_mean[:, np.newaxis]), axis=1)
```
