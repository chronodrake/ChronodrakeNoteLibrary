---
topic: "深度图生成空间点云"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 深度图生成空间点云

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
import numpy as np
import torch
import torch.nn as nn


class BackprojectDepth(nn.Module):
    """
    深度反投影层：将2D深度图转换为3D相机坐标系下的点云（齐次坐标形式）
    核心原理：基于针孔相机模型的逆投影过程 p = K * P → P = K⁻¹ * p * Z
    其中：p是2D像素齐次坐标(u,v,1)，K是内参矩阵，P是3D点齐次坐标(X,Y,Z,1)，Z是深度值
    """
    def __init__(self, batch_size, height, width):
        """
        初始化反投影层，预计算像素坐标网格等固定常量
        :param batch_size: 批次大小
        :param height: 深度图高度
        :param width: 深度图宽度
        """
        super(BackprojectDepth, self).__init__()

        # 保存基础参数
        self.batch_size = batch_size
        self.height = height
        self.width = width

        # --------------------------
        # 1. 生成像素坐标网格 (u, v)
        # --------------------------
        # np.meshgrid生成二维坐标网格：
        # - indexing='xy' 表示x轴对应宽度方向（列），y轴对应高度方向（行）
        # - x_grid形状为(H, W)，每个元素是对应位置的u坐标（0到W-1）
        # - y_grid形状为(H, W)，每个元素是对应位置的v坐标（0到H-1）
        meshgrid = np.meshgrid(range(self.width), range(self.height), indexing='xy')
        
        # 将x_grid和y_grid堆叠为(2, H, W)的数组，第0维是u，第1维是v
        self.id_coords = np.stack(meshgrid, axis=0).astype(np.float32)
        
        # 转为PyTorch张量，并封装为nn.Parameter（requires_grad=False表示不参与训练，仅作为固定常量）
        # 封装为Parameter的好处：模型调用.to(device)时会自动移动到对应设备
        self.id_coords = nn.Parameter(torch.from_numpy(self.id_coords),
                                      requires_grad=False)

        # --------------------------
        # 2. 生成齐次坐标的最后一维（全1）
        # --------------------------
        # 形状为(batch_size, 1, H*W)，用于后续拼接成齐次坐标(u, v, 1)
        self.ones = nn.Parameter(torch.ones(self.batch_size, 1, self.height * self.width),
                                 requires_grad=False)

        # --------------------------
        # 3. 构建齐次像素坐标矩阵 pix_coords
        # --------------------------
        # 步骤1：将u和v展平为一维向量，然后堆叠为(2, H*W)
        # - self.id_coords[0].view(-1)：u坐标展平为(H*W,)
        # - self.id_coords[1].view(-1)：v坐标展平为(H*W,)
        # - stack后形状：(2, H*W)
        pix_coords = torch.unsqueeze(torch.stack(
            [self.id_coords[0].view(-1), self.id_coords[1].view(-1)], 0), 0)
        
        # 步骤2：扩展batch维度，从(1, 2, H*W)复制为(batch_size, 2, H*W)
        pix_coords = pix_coords.repeat(batch_size, 1, 1)
        
        # 步骤3：拼接全1向量，得到齐次像素坐标 (batch_size, 3, H*W)
        # 每个像素的坐标形式为 [u, v, 1]^T
        self.pix_coords = nn.Parameter(torch.cat([pix_coords, self.ones], 1),
                                       requires_grad=False)

    def forward(self, depth, inv_K):
        """
        前向传播：执行深度反投影
        :param depth: 深度图，形状为 (batch_size, 1, height, width)
        :param inv_K: 相机内参矩阵的逆，形状为 (batch_size, 4, 4) 或 (batch_size, 3, 3)
                      代码中取前3行3列，因此实际使用 (batch_size, 3, 3)
        :return: 相机坐标系下的3D点云（齐次坐标），形状为 (batch_size, 4, height*width)
                 每个点的形式为 [X, Y, Z, 1]^T
        """
        # --------------------------
        # 步骤1：通过逆内参矩阵将像素坐标转换为归一化相机坐标
        # --------------------------
        # inv_K[:, :3, :3] 取逆内参的前3行3列，形状 (batch_size, 3, 3)
        # self.pix_coords 形状 (batch_size, 3, H*W)
        # 矩阵乘法后得到：cam_points = K⁻¹ * pix_coords
        # 此时cam_points的形状为 (batch_size, 3, H*W)，每个点为 [X/Z, Y/Z, 1]^T（归一化坐标）
        cam_points = torch.matmul(inv_K[:, :3, :3], self.pix_coords)

        # --------------------------
        # 步骤2：乘以深度值Z，得到真实3D坐标
        # --------------------------
        # depth.view(self.batch_size, 1, -1) 将深度图展平为 (batch_size, 1, H*W)
        # 逐元素相乘：[X/Z, Y/Z, 1]^T * Z → [X, Y, Z]^T
        cam_points = depth.view(self.batch_size, 1, -1) * cam_points

        # --------------------------
        # 步骤3：拼接全1向量，转换为齐次坐标
        # --------------------------
        # 拼接后形状为 (batch_size, 4, H*W)，每个点为 [X, Y, Z, 1]^T
        cam_points = torch.cat([cam_points, self.ones], 1)

        return cam_points
```

-
