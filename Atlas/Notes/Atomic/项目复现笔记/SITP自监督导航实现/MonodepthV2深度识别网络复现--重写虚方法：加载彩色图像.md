---
topic: "重写虚方法：加载彩色图像"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 重写虚方法：加载彩色图像

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python 
    def get_color(self, folder, frame_index, side, do_flip, resize = False):
        """
        加载彩色图像（基类MonoDataset的核心调用方法）
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角标识
            do_flip (bool): 是否水平翻转
            resize (bool): 是否需要resize
        Returns:
            PIL.Image: 处理后的RGB彩色图像
        """
        # 获取图像完整路径
        path = self.get_image_path(folder, frame_index, side)
        
        # 检查文件是否存在
        if not os.path.isfile(path):
            return print('no file{%s}'.format(path))
        
        # 使用基类的RGB加载器加载图像
        color = self.loader(path)
        
        # 同get_gray：先裁剪底部64像素，再resize
        if resize: 
            color = self.resizeTransform(color.crop((0, 0, color.size[0], color.size[1]-64)))
        
        # 水平翻转
        if do_flip:
            color = color.transpose(pil.FLIP_LEFT_RIGHT)

        return color
```

- 根据索引和文件名称获取图像的具体路径
- 使用父类的RGB加载器加载图像
- 对图像进行缩放和翻转处理
