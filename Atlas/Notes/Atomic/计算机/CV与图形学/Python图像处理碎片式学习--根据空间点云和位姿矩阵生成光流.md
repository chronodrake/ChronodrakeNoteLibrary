---
topic: "根据空间点云和位姿矩阵生成光流"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 根据空间点云和位姿矩阵生成光流

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
class optical_flow(nn.Module):
    """
    基于 3D 几何的光流计算模块
    输入：3D点云、相机内参K、相对位姿T
    输出：对应的光流场 (Batch, 2, Height, Width)
    """

    def __init__(self, size, batch_size, height, width, eps=1e-7):
        """
        初始化模块
            :param size: 图像空间尺寸 (H, W)，用于生成标准网格
            :param batch_size: 批次大小 (B)
            :param height: 图像高度 (H)
            :param width: 图像宽度 (W)
            :param eps: 极小值，防止除法溢出
        """
        super(optical_flow, self).__init__()

        # ----------------------
        # 1. 生成标准坐标网格 (与 SpatialTransformer 一致)
        # ----------------------
        # 为每个空间维度生成索引向量 [0..H-1], [0..W-1]
        vectors = [torch.arange(0, s) for s in size]
        # 生成网格坐标 (y_grid, x_grid)
        grids = torch.meshgrid(vectors)
        # 堆叠为 (2, H, W)，顺序为 (y, x)
        grid = torch.stack(grids)
        # 增加 Batch 维度 -> (1, 2, H, W)
        grid = torch.unsqueeze(grid, 0)
        # 转换为浮点型
        grid = grid.type(torch.FloatTensor)
        # 注册为 buffer (随模型移动设备，但不参与训练)
        self.register_buffer('grid', grid)

        # ----------------------
        # 2. 保存超参数
        # ----------------------
        self.batch_size = batch_size  # 批次大小
        self.height = height          # 图像高度
        self.width = width            # 图像宽度
        self.eps = eps                # 防止除零的极小值

    def forward(self, points, K, T):
        """
        前向传播：计算光流
            :param points: 3D点云 (Batch, 4, H*W)，齐次坐标 (x,y,z,1)
            :param K: 相机内参矩阵 (Batch, 4, 4)
            :param T: 相对位姿变换矩阵 (Batch, 4, 4)，通常是 [R|t] 的增广矩阵
            :return: 光流场 (Batch, 2, H, W)
        """
        # ----------------------
        # 1. 计算 3x4 投影矩阵 P
        # ----------------------
        # P = K * T，将 3D 点从世界坐标系投影到相机像素坐标系
        # 取前 3 行即可 (因为第 4 行是齐次坐标的补充)
        P = torch.matmul(K, T)[:, :3, :]

        # ----------------------
        # 2. 将 3D 点投影到 2D 像素平面 (齐次坐标)
        # ----------------------
        # cam_points shape: (Batch, 3, H*W)
        # 前两维是像素坐标 (u, v) 的齐次形式，第三维是深度 z
        cam_points = torch.matmul(P, points)

        # ----------------------
        # 3. 齐次坐标转笛卡尔坐标 (除以深度)
        # ----------------------
        # pix_coords shape: (Batch, 2, H*W)
        # 公式: u = u'/z, v = v'/z
        # unsqueeze(1) 是为了广播，+ eps 防止深度为 0 导致除零错误
        pix_coords = cam_points[:, :2, :] / (cam_points[:, 2, :].unsqueeze(1) + self.eps)

        # ----------------------
        # 4. Reshape 回图像格式
        # ----------------------
        # 从 (Batch, 2, H*W) 变回 (Batch, 2, H, W)
        pix_coords = pix_coords.view(self.batch_size, 2, self.height, self.width)

        # ----------------------
        # 5. 计算光流 = 投影坐标 - 标准网格
        # ----------------------
        # 注意: pix_coords 顺序通常是 (x, y)，而 self.grid 是 (y, x)
        # 所以用 [:, [1,0], ...] 把 pix_coords 也换成 (y, x) 顺序，保证对齐
        # optical_flow: 每个像素的位移量 (dy, dx)
        optical_flow = pix_coords[:, [1, 0], ...] - self.grid

        return optical_flow
```

- 输出一个光流
