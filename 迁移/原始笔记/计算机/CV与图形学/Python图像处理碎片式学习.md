# Python图像处理碎片式学习

## 加载灰度图像

```python
def pil_loaded_gray(path):
    """
    加载灰度图像的PIL工具函数
    Args:
        path (str): 图像文件路径
    Returns:
        PIL.Image: 转换为灰度模式('L')的PIL图像对象
    """
    with open(path, 'rb') as f:
        # 以二进制模式打开文件，避免ResourceWarning，转换为灰度图后返回
        with Image.open(f).convert('L') as img:
            return img
```

- 这里我们以文件流形式（以二进制读取该文件），并用PIL读取深度图

## 加载RGB图像

```python
def pil_loader(path):
    """
    加载RGB图像的PIL工具函数
    解决Pillow的ResourceWarning问题（通过显式打开文件而非直接路径）
    Args:
        path (str): 图像文件路径
    Returns:
        PIL.Image: 转换为RGB模式的PIL图像对象
    """
    # 以文件流方式打开路径，避免ResourceWarning（参考Pillow官方issue #835）
    with open(path, 'rb') as f:
        with Image.open(f) as img:
            return img.convert('RGB')
```

## 数据增强处理

```python
        self.transforms_aug = transforms.Compose([
                # 颜色抖动（亮度/对比度/饱和度/色调）
                transforms.ColorJitter(self.brightness, self.contrast, self.saturation, self.hue),
                # 随机水平翻转（概率0.5）
                transforms.RandomHorizontalFlip(p=0.5),
        ])
```

- 这里使用`torchvision` 的`ColorJitter`的方法对图像进行微调
- `RandomHorizontalFlip`随机水平翻转

## 图像裁剪（多立方采样）

```python
        # 多尺度resize变换字典（为每个尺度预定义resize）
        self.resize = {}
        for i in range(self.num_scales):
            s = 2 ** i  # 尺度系数（0:1x,1:1/2x,2:1/4x,3:1/8x）
            self.resize[i] = transforms.Resize((self.height // s, self.width // s),
                                         interpolation=self.interp)
```

- 建立一个储存变换函数的字典，多立方采样图片（使用transform函数构造器）
- `Resize`是transform里面的装饰器

## 读取序列帧或双目相机图像

```python 
        # 第四步：加载所有指定帧的图像
        for i in self.frame_idxs:
            if i == "s":
                # 加载立体对的另一侧图像（l<->r）
                other_side = {"r": "l", "l": "r"}[side]
                inputs[("color", i, -1)] = self.get_color(folder, frame_index, other_side, do_flip)
            else:
                # 加载时序帧
                if fw == 'forward':
                    # 前向帧：直接使用当前采样频率计算帧索引
                    inputs[("color", i, -1)] = self.get_color(folder, 
                                                              frame_index + i + i*(curr_sampling_rate - 1), 
                                                              side, do_flip, resize = True)
                elif fw == 'backward':
                    # 反向帧：可选翻转索引
                    if self.flip_backward:
                        inputs[("color", (-1)*i, -1)] = self.get_color(folder, 
                                                                       frame_index + i + i*(curr_sampling_rate - 1), 
                                                                       side, do_flip, resize = True)
                    else:
                        inputs[("color", i, -1)] = self.get_color(folder, 
                                                                  frame_index + i + i*(curr_sampling_rate - 1), 
                                                                  side, do_flip, resize = True)
                else:
                    # 其他方向：默认翻转索引
                    inputs[("color", (-1)*i, -1)] = self.get_color(folder, 
                                                                   frame_index + i + i*(curr_sampling_rate - 1), 
                                                                   side, do_flip, resize = True)
```

- 通过定义数据集的帧索引，实现可以将输出的数据单元（字典）添加单目深度估计视频流的前后帧和双目深度估计左右两个相机的帧数

## 相机内参矩阵的尺度变化

```python
        # 第六步：调整相机内参以匹配不同尺度
        for scale in range(self.num_scales):
            K = self.K.copy()  # 复制原始内参（需子类定义self.K）
            # 按尺度调整内参（像素坐标缩放）
            K[0, :] *= self.width // (2 ** scale)
            K[1, :] *= self.height // (2 ** scale)

            # 计算内参逆矩阵
            inv_K = np.linalg.pinv(K)

            # 转换为张量存入字典
            inputs[("K", scale)] = torch.from_numpy(K)
            inputs[("inv_K", scale)] = torch.from_numpy(inv_K)
```

- 通过图像具体大小计算缩放后的相机内参矩阵

## 光流计算

### 根据光流变换图像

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

### 根据空间点云和位姿矩阵生成光流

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



## 深度图生成空间点云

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

## 空间点云投影为深度图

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



## 加载深度学习网络流程

- 在训练器主类中初始化一个模型字典
  - 实例化这个模型类
  - 决定使用几层，等相关的参数
  - 转换设备
  - 将模型的参数加入待训练参数列表

- 初始化优化器：随机梯度下降

```python
self.model_optimizer = optim.Adam(self.parameters_to_train, self.learning_rate)
```



