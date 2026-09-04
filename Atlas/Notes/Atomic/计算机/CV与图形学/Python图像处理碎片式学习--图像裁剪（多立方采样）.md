---
topic: "图像裁剪（多立方采样）"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 图像裁剪（多立方采样）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
        # 多尺度resize变换字典（为每个尺度预定义resize）
        self.resize = {}
        for i in range(self.num_scales):
            s = 2 ** i  # 尺度系数（0:1x,1:1/2x,2:1/4x,3:1/8x）
            self.resize[i] = transforms.Resize((self.height // s, self.width // s),
                                         interpolation=self.interp)
```

- 建立一个储存变换函数的字典，多立方采样图片（使用transform函数构造器）
- `Resize`是transform里面的装饰器
