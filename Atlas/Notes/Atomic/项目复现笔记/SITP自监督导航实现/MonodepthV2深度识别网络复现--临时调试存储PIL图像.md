---
topic: "临时调试存储PIL图像"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 临时调试存储PIL图像

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python

    def save_images(self, inputs, frame_index, folder="log_dataset_debug"):
        """
        调试用：保存增强后的时序图像及差值图像
        Args:
            inputs (dict): 数据字典
            frame_index (int): 帧索引（用于文件名）
            folder (str): 保存文件夹（默认log_dataset_debug）
        """
        # 拼接时序图像和差值图像：前一帧、当前帧、后一帧、帧间差值
        depth_3d = torch.cat([inputs[('color_aug', -1, 0)], 
                              inputs[('color_aug', 0, 0)], 
                              inputs[('color_aug', 1, 0)], 
                              inputs[('color_aug', 0, 0)]-inputs[('color_aug', -1, 0)], 
                              inputs[('color_aug', 1, 0)]-inputs[('color_aug', 0, 0)], 
                              inputs[('color_aug', 1, 0)]-inputs[('color_aug', -1, 0)]], 2)
        # 张量转PIL并保存
        img = self.to_PIL(depth_3d)
        img.save(os.path.join(folder, "{}_check.jpg".format(str(frame_index)))) 
        return
```
