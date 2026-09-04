---
topic: "重写虚方法：构建彩色/灰度图像的完整路径"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 重写虚方法：构建彩色/灰度图像的完整路径

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python
    def get_image_path(self, folder, frame_index, side):
        """
        构建彩色/灰度图像的完整路径（实现父类抽象方法）
        路径格式：data_path/folder/frame_index.img_ext
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角标识（本类未使用，保留接口）
        Returns:
            str: 图像完整路径
        """
        # 帧索引格式化为10位数字（如123→0000000123）+ 扩展名
        f_str = "{:010d}{}".format(frame_index, self.img_ext)
        
        # 构建路径：data_path/folder/f_str
        # （注释掉的旧代码是用于KITTI-like格式，本类简化为直接在folder下）
        # image_path = os.path.join(
        #     self.data_path, folder, "image_0{}/data".format(self.side_map[side]), f_str)
        
        image_path = os.path.join(
            self.data_path, folder, f_str)

        return image_path
```

- 构建图像完整路径
