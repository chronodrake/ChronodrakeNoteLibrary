---
topic: "获取图像的虚方法"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 获取图像的虚方法

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python
    def get_folder_path(self, filename):
        """
        子类必须实现：解析文件名获取帧索引、文件夹、视角、方向
        Args:
            filename (str): 文件名/行（来自filenames列表）
        Returns:
            tuple: (frame_index, folder, side, fw)
        """
        raise NotImplementedError
    
    def get_color(self, folder, frame_index, side, do_flip):
        """
        子类必须实现：加载指定帧的彩色图像
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角（l/r）
            do_flip (bool): 是否水平翻转
        Returns:
            PIL.Image: 加载并处理后的图像
        """
        raise NotImplementedError
```

- 这里必须重写解析文件名获取帧索引和文件夹路径，视角（双目），方向（单目视频流前后帧）的虚方法
- 这里必须重写获得彩色图像的虚方法
