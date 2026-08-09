---
topic: "代码实现对应（BackprojectDepth）"
source: "[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]"
source_path: "计算机/CV与图形学/计算机视觉学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]"
---
# 代码实现对应（BackprojectDepth）

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/计算机视觉学习]]

```python
import numpy as np
import torch
import torch.nn as nn

class BackprojectDepth(nn.Module):
    """2D深度图→3D点云的逆投影层"""
    def __init__(self, batch_size, height, width):
        super(BackprojectDepth, self).__init__()
        self.batch_size = batch_size
        self.height = height
        self.width = width

        # 1. 预生成全图像素坐标网格(u,v)
        meshgrid = np.meshgrid(range(self.width), range(self.height), indexing='xy')
        self.id_coords = np.stack(meshgrid, axis=0).astype(np.float32)
        self.id_coords = nn.Parameter(torch.from_numpy(self.id_coords), requires_grad=False)

        # 2. 预生成齐次坐标的全1向量
        self.ones = nn.Parameter(torch.ones(self.batch_size, 1, self.height * self.width), requires_grad=False)

        # 3. 预构建全图像素齐次坐标矩阵 (batch_size, 3, height*width)
        self.pix_coords = torch.unsqueeze(torch.stack(
            [self.id_coords[0].view(-1), self.id_coords[1].view(-1)], 0), 0)
        self.pix_coords = self.pix_coords.repeat(batch_size, 1, 1)
        self.pix_coords = nn.Parameter(torch.cat([self.pix_coords, self.ones], 1), requires_grad=False)

    def forward(self, depth, inv_K):
        """
        :param depth: 输入深度图，shape=(batch_size, 1, height, width)
        :param inv_K: 相机内参矩阵的逆，shape=(batch_size, 4, 4)/(batch_size, 3, 3)
        :return: 相机坐标系下的3D点云齐次坐标，shape=(batch_size, 4, height*width)
        """
        # 1. 逆内参变换，得到归一化相机坐标
        cam_points = torch.matmul(inv_K[:, :3, :3], self.pix_coords)
        # 2. 乘以深度值，得到真实3D坐标
        cam_points = depth.view(self.batch_size, 1, -1) * cam_points
        # 3. 补全齐次坐标
        cam_points = torch.cat([cam_points, self.ones], 1)

        return cam_points
```
