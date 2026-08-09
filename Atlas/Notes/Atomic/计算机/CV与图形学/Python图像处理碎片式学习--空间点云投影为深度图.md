---
topic: "空间点云投影为深度图"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 空间点云投影为深度图

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
import torch
import torch.nn as nn


class Project3D(nn.Module):
    """
    3D点云投影层：将相机坐标系下的3D点云（或世界坐标系下经外参变换后的点云）
    投影到2D图像平面，生成像素坐标网格（用于后续的空间变换/重投影）
    核心原理：针孔相机模型的正向投影 p = K * [R | t] * P
    其中：P是3D点齐次坐标，[R|t]是外参矩阵，K是内参矩阵，p是2D像素齐次坐标
    """
    def __init__(self, batch_size, height, width, eps=1e-7):
        """
        初始化投影层
        :param batch_size: 批次大小
        :param height: 目标图像高度
        :param width: 目标图像宽度
        :param eps: 极小值，防止除零错误（数值稳定性）
        """
        super(Project3D, self).__init__()

        # 保存基础参数
        self.batch_size = batch_size
        self.height = height
        self.width = width
        self.eps = eps  # 防止除以0的极小值（如深度为0的情况）

    def forward(self, points, K, T):
        """
        前向传播：执行3D点到2D像素的投影
        :param points: 3D点云（齐次坐标），形状为 (batch_size, 4, height*width)
                       每个点的形式为 [X, Y, Z, 1]^T（相机坐标系或世界坐标系）
        :param K: 相机内参矩阵，形状为 (batch_size, 4, 4) 或 (batch_size, 3, 3)
                  通常为4x4齐次形式，代码中会自动适配
        :param T: 外参矩阵（变换矩阵），形状为 (batch_size, 4, 4)
                  表示从"点云所在坐标系"到"目标相机坐标系"的变换（旋转+平移）
                  若点云已在目标相机坐标系下，T为单位矩阵
        :return: 归一化的像素坐标网格，形状为 (batch_size, height, width, 2)
                 最后一维为 (u_norm, v_norm)，范围在 [-1, 1] 之间（适配PyTorch的grid_sample）
        """
        # --------------------------
        # 步骤1：计算投影矩阵 P = K * T
        # --------------------------
        # K是内参矩阵 (batch_size, 4, 4)，T是外参矩阵 (batch_size, 4, 4)
        # 矩阵乘法后 P 形状为 (batch_size, 4, 4)
        # 取前3行 [:, :3, :]，因为3D点是4维齐次坐标，投影后只需3维齐次像素坐标
        P = torch.matmul(K, T)[:, :3, :]

        # --------------------------
        # 步骤2：通过投影矩阵将3D点投影到2D齐次像素坐标
        # --------------------------
        # P形状 (batch_size, 3, 4)，points形状 (batch_size, 4, H*W)
        # 矩阵乘法后 cam_points 形状为 (batch_size, 3, H*W)
        # 每个点的形式为 [u*Z, v*Z, Z]^T（齐次坐标，Z是深度值）
        cam_points = torch.matmul(P, points)

        # --------------------------
        # 步骤3：透视除法：除以深度Z，得到真实像素坐标 (u, v)
        # --------------------------
        # cam_points[:, 2, :] 是深度Z，形状为 (batch_size, H*W)
        # unsqueeze(1) 后变为 (batch_size, 1, H*W)，以便广播除法
        # + self.eps 防止Z=0导致除零错误
        # 除法后 pix_coords 形状为 (batch_size, 2, H*W)，每个点为 [u, v]
        pix_coords = cam_points[:, :2, :] / (cam_points[:, 2, :].unsqueeze(1) + self.eps)

        # --------------------------
        # 步骤4：重塑形状为图像格式 (batch_size, 2, height, width)
        # --------------------------
        # 从 (batch_size, 2, H*W) 重塑为 (batch_size, 2, H, W)
        # 第1维是u（宽度方向），第2维是v（高度方向）
        pix_coords = pix_coords.view(self.batch_size, 2, self.height, self.width)

        # --------------------------
        # 步骤5：调整维度顺序为 (batch_size, height, width, 2)
        # --------------------------
        # PyTorch的F.grid_sample要求输入网格的形状为 (B, H, W, 2)
        # 因此用permute将维度从 (B, 2, H, W) 调整为 (B, H, W, 2)
        pix_coords = pix_coords.permute(0, 2, 3, 1)

        # --------------------------
        # 步骤6：将像素坐标从 [0, W-1] 和 [0, H-1] 归一化到 [-1, 1]
        # --------------------------
        # 这是PyTorch grid_sample的要求：(-1,-1)对应左上角，(1,1)对应右下角
        # 第一步：归一化到 [0, 1]
        pix_coords[..., 0] /= self.width - 1  # u坐标归一化
        pix_coords[..., 1] /= self.height - 1 # v坐标归一化
        # 第二步：从 [0, 1] 映射到 [-1, 1]
        pix_coords = (pix_coords - 0.5) * 2

        return pix_coords
```
