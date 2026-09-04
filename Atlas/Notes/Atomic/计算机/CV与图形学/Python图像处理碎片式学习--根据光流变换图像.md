---
topic: "根据光流变换图像"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 根据光流变换图像

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SpatialTransformer(nn.Module):
    """
    空间变换网络（Spatial Transformer）模块
    用于根据光流（flow）对源图像（src）进行可微的几何变换（如扭曲、对齐）
    """

    def __init__(self, size, mode='bilinear'):
        """
        初始化空间变换模块
            :param size: 输入特征图/图像的空间尺寸 (H, W) 或 (D, H, W)
            :param mode: 网格采样的插值方式，默认 'bilinear'（双线性插值）
        """
        super(SpatialTransformer, self).__init__()

        # ----------------------
        # 1. 创建标准采样网格
        # ----------------------
        # 为每个空间维度生成索引向量 (例如 2D: [0..H-1], [0..W-1])
        vectors = [torch.arange(0, s) for s in size]
        
        # 生成网格坐标 (例如 2D: (H, W) 和 (H, W) 两个矩阵)
        grids = torch.meshgrid(vectors)
        
        # 将网格堆叠为张量: (C, H, W) 或 (C, D, H, W)，其中 C 是空间维度数 (2或3)
        grid = torch.stack(grids)
        
        # 增加 batch 维度: (1, C, H, W) 或 (1, C, D, H, W)
        grid = torch.unsqueeze(grid, 0)
        
        # 转换为浮点类型
        grid = grid.type(torch.FloatTensor)

        # ----------------------
        # 2. 注册为 buffer
        # ----------------------
        # register_buffer: 将 grid 保存为模型的“状态”（非参数）
        # 作用: 模型保存/加载时会包含它，且移动到 GPU/CPU 时会自动跟随
        self.register_buffer('grid', grid)
        
        # 保存插值模式
        self.mode = mode

    def forward(self, src, flow):
        """
        前向传播：根据光流对源图像进行空间变换
            :param src: 源图像/特征图 (B, C, H, W) 或 (B, C, D, H, W)
            :param flow: 光流场 (B, 2, H, W) 或 (B, 3, D, H, W)，表示每个像素的位移
            :return: 变换后的图像/特征图
        """
        # ----------------------
        # 1. 计算新的采样位置
        # ----------------------
        # 标准网格 + 光流位移 = 变换后的坐标
        new_locs = self.grid + flow
        
        # 获取空间维度形状 (H, W) 或 (D, H, W)
        shape = flow.shape[2:]

        # ----------------------
        # 2. 归一化坐标到 [-1, 1]
        # ----------------------
        # F.grid_sample 要求采样坐标必须在 [-1, 1] 范围内
        # 公式推导: 原坐标 [0, S-1] -> 除以 (S-1) 变 [0, 1] -> 减 0.5 变 [-0.5, 0.5] -> 乘 2 变 [-1, 1]
        for i in range(len(shape)):
            new_locs[:, i, ...] = 2 * (new_locs[:, i, ...] / (shape[i] - 1) - 0.5)

        # ----------------------
        # 3. 调整坐标维度顺序
        # ----------------------
        if len(shape) == 2:
            # 2D 情况:
            # 1. permute: 将通道维度移到最后 (B, 2, H, W) -> (B, H, W, 2)
            new_locs = new_locs.permute(0, 2, 3, 1)
            # 2. 交换坐标顺序: grid_sample 期望 (x, y)，但我们生成的是 (y, x)，所以互换
            new_locs = new_locs[..., [1, 0]]
        
        elif len(shape) == 3:
            # 3D 情况 (类似 2D 逻辑):
            # 1. permute: (B, 3, D, H, W) -> (B, D, H, W, 3)
            new_locs = new_locs.permute(0, 2, 3, 4, 1)
            # 2. 交换坐标顺序: (z, y, x) -> (x, y, z)
            new_locs = new_locs[..., [2, 1, 0]]

        # ----------------------
        # 4. 执行网格采样
        # ----------------------
        # 根据 new_locs 中的坐标，从 src 中插值采样出结果
        # padding_mode="border": 坐标越界时取边界值，防止出现黑边
        return F.grid_sample(src, new_locs, mode=self.mode, padding_mode="border")
```

- 为了计算图片的`SSIM`损失，我们将生成的光流生成位移的图形，作用到图像的变化上面

- 具体流程：
  - 注册一个坐标网格：
    - 生成索引向量：` vectors = [torch.arange(0, s) for s in size]`
    - 生成坐标网格：` grids = torch.meshgrid(vectors)`
    - 堆叠网格为有`batch`的张量
    - 转为浮点类型
  - 向前传播：根据光流进行空间变换
    - 归一化坐标
    - 调整坐标维度顺序
    - 用得到的坐标网格对原图片进行采样，坐标越界取边界值
