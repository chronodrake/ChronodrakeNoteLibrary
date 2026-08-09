---
topic: "代码实现对应（Project3D）"
source: "[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]"
source_path: "计算机/CV与图形学/计算机视觉学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]"
---
# 代码实现对应（Project3D）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]

```python
import torch
import torch.nn as nn

class Project3D(nn.Module):
    """3D点云→2D像素的正向投影层"""
    def __init__(self, batch_size, height, width, eps=1e-7):
        super(Project3D, self).__init__()
        self.batch_size = batch_size
        self.height = height
        self.width = width
        self.eps = eps  # 防止除零错误的极小值

    def forward(self, points, K, T):
        """
        :param points: 3D点云齐次坐标，shape=(batch_size, 4, height*width)
        :param K: 相机内参矩阵，shape=(batch_size, 4, 4)
        :param T: 相机外参矩阵，shape=(batch_size, 4, 4)
        :return: 归一化像素坐标网格，shape=(batch_size, height, width, 2)，范围[-1,1]
        """
        # 1. 合并内参+外参，得到3×4投影矩阵
        P = torch.matmul(K, T)[:, :3, :]
        # 2. 投影矩阵×3D点云，得到像素齐次坐标
        cam_points = torch.matmul(P, points)
        # 3. 透视除法，得到真实像素坐标(u,v)
        pix_coords = cam_points[:, :2, :] / (cam_points[:, 2, :].unsqueeze(1) + self.eps)
        # 4. 重塑为图像格式，调整维度顺序
        pix_coords = pix_coords.view(self.batch_size, 2, self.height, self.width)
        pix_coords = pix_coords.permute(0, 2, 3, 1)
        # 5. 像素坐标归一化到[-1,1]
        pix_coords[..., 0] /= self.width - 1
        pix_coords[..., 1] /= self.height - 1
        pix_coords = (pix_coords - 0.5) * 2
        
        return pix_coords
```
