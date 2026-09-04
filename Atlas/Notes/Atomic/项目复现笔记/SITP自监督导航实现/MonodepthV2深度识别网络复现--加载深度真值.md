---
topic: "加载深度真值"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 加载深度真值

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

```python
    def get_depth(self, folder, frame_index, side, do_flip):
        """
        加载深度真值（实现父类抽象方法）
        深度文件格式：scene_points{frame_index-1}.tiff
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角标识
            do_flip (bool): 是否水平翻转
        Returns:
            np.array: 深度真值数组（单通道）
        """
        # 深度文件名：scene_points + 6位(frame_index-1) + .tiff
        # 注意：这里帧索引减1，可能是数据集的特殊标注规则
        f_str = "scene_points{:06d}.tiff".format(frame_index-1)

        # 构建深度路径：data_path/folder/image_0{side}/data/groundtruth/f_str
        depth_path = os.path.join(
            self.data_path,
            folder,
            "image_0{}/data/groundtruth".format(self.side_map[side]),
            f_str)

        # 使用OpenCV读取tiff深度图（3通道，实际深度在第0通道）
        depth_gt = cv2.imread(depth_path, 3)
        depth_gt = depth_gt[:, :, 0]  # 提取第0通道（深度数据）
        
        # 裁剪到1024行高度（保留顶部1024行）
        depth_gt = depth_gt[0:1024, :]
        
        # 如果需要水平翻转
        if do_flip:
            depth_gt = np.fliplr(depth_gt)

        return depth_gt
```
