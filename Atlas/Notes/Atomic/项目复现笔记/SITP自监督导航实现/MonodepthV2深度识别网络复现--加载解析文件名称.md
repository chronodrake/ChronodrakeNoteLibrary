---
topic: "加载解析文件名称"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 加载解析文件名称

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python
    def get_folder_path_pose_prior(self, filename):
        """
        解析文件名（用于位姿先验场景）
        文件名格式假设："folder frame_index side"
        Args:
            filename (str): 文件名/行字符串
        Returns:
            tuple: (frame_index, folder, side)
        """
        line = filename.split()  # 按空格分割
        folder = line[0]         # 第一部分：文件夹

        # 提取帧索引（第二部分）
        frame_index = int(line[1])
        side = line[2]           # 第三部分：视角
       
        return frame_index, folder, side
```

- 解析文件名，获取帧索引、文件夹、视角
