---
topic: "数据增强处理"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 数据增强处理

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
        self.transforms_aug = transforms.Compose([
                # 颜色抖动（亮度/对比度/饱和度/色调）
                transforms.ColorJitter(self.brightness, self.contrast, self.saturation, self.hue),
                # 随机水平翻转（概率0.5）
                transforms.RandomHorizontalFlip(p=0.5),
        ])
```

- 这里使用`torchvision` 的`ColorJitter`的方法对图像进行微调
- `RandomHorizontalFlip`随机水平翻转
