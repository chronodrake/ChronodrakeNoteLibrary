---
topic: "加载灰度图像"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 加载灰度图像

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
def pil_loaded_gray(path):
    """
    加载灰度图像的PIL工具函数
    Args:
        path (str): 图像文件路径
    Returns:
        PIL.Image: 转换为灰度模式('L')的PIL图像对象
    """
    with open(path, 'rb') as f:
        # 以二进制模式打开文件，避免ResourceWarning，转换为灰度图后返回
        with Image.open(f).convert('L') as img:
            return img
```

- 这里我们以文件流形式（以二进制读取该文件），并用PIL读取深度图
