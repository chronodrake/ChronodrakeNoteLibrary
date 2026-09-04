---
topic: "重写虚方法：根据文件名称得到文件属性"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 重写虚方法：根据文件名称得到文件属性

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python
    def get_folder_path(self, filename):
        """
        解析文件名（基类MonoDataset的核心调用方法）
        文件名格式假设："folder frame_index side"（3部分）或其他
        Args:
            filename (str): 文件名/行字符串
        Returns:
            tuple: (frame_index, folder, side, fw_)
                - fw_: 文件夹名称的最后一部分（作为方向标识）
        """
        line = filename.split()
        folder = line[0]  # 第一部分：文件夹路径

        # 从文件夹路径中提取最后一级作为方向标识fw_
        fw_ = folder.split('/')[-1]
        
        # 提取帧索引（如果有3部分则取第二部分，否则默认为0）
        if len(line) == 3:
            frame_index = int(line[1])
        else:
            frame_index = 0

        # 提取视角（如果有3部分则取第三部分，否则为None）
        if len(line) == 3:
            side = line[2]
        else:
            side = None
            
        return frame_index, folder, side, fw_
```

- 解析monodepthv2网络的文件名称
- 返回帧索引，文件夹，方向（双目），前后帧（单目）
