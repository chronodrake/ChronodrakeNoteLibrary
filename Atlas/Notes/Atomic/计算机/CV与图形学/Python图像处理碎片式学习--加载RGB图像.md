---
topic: "加载RGB图像"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 加载RGB图像

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
def pil_loader(path):
    """
    加载RGB图像的PIL工具函数
    解决Pillow的ResourceWarning问题（通过显式打开文件而非直接路径）
    Args:
        path (str): 图像文件路径
    Returns:
        PIL.Image: 转换为RGB模式的PIL图像对象
    """
    # 以文件流方式打开路径，避免ResourceWarning（参考Pillow官方issue #835）
    with open(path, 'rb') as f:
        with Image.open(f) as img:
            return img.convert('RGB')
```
