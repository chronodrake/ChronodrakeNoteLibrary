# MonodepthV2深度识别网络复现

## MonoDataset数据集加载基类

### 类构造函数

```python
class MonoDataset(data.Dataset):
    """
    单目视觉数据集的基类（适用于单目深度估计/视觉里程计等任务）
    支持多尺度图像、数据增强、帧采样频率控制、前后向帧处理等功能
    
    Args:
        data_path (str): 数据集根目录路径
        filenames (list): 数据集文件列表（包含帧索引/文件夹/视角等信息）
        height (int): 图像目标高度
        width (int): 图像目标宽度
        frame_idxs (list): 需要加载的帧索引（如[-1,0,1]表示前一帧、当前帧、后一帧，"s"表示立体对）
        num_scales (int): 图像金字塔的尺度数量（如4表示1/1,1/2,1/4,1/8四种尺度）
        len_ct_depth_data (int): CT深度数据的长度（预留参数）
        is_train (bool): 是否为训练模式（训练模式启用数据增强）
        img_ext (str): 图像文件扩展名（默认.png）
        sampling_frequency (int): 帧采样频率（默认2，即每隔1帧采样）
        data_augment (bool): 是否启用数据增强（颜色抖动、水平翻转）
        depth_prior (bool): 是否加载EndoSlam的深度先验
        random_frequency (bool): 是否随机化采样频率
        flip_backward (bool): 反向帧是否翻转索引
    """
    def __init__(self,
                 data_path,
                 filenames,
                 height,
                 width,
                 frame_idxs,
                 num_scales,
                 len_ct_depth_data, 
                 is_train=False,
                 img_ext='.png', 
                 sampling_frequency = 2, 
                 data_augment = True, 
                 depth_prior = False, 
                 random_frequency = True, 
                 flip_backward = True
                 ):
        super(MonoDataset, self).__init__()

        # CT深度数据长度（预留参数）
        self.len_ct_depth_data = len_ct_depth_data
        
        # 数据增强开关
        self.data_aug   = data_augment
        # 数据集根路径
        self.data_path  = data_path
        # 文件名列表
        self.filenames  = filenames
        # 图像目标尺寸
        self.height     = height
        self.width      = width
        # 图像金字塔尺度数
        self.num_scales = num_scales
        # 图像插值方式（抗锯齿）
        self.interp     = Image.ANTIALIAS
        # 采样频率相关
        self.random_frequency       = random_frequency
        # 需要加载的帧索引列表
        self.frame_idxs             = frame_idxs
        # 反向帧索引翻转开关
        self.flip_backward          = flip_backward

        # 训练/测试模式标记
        self.is_train = is_train
        # 图像扩展名
        self.img_ext = img_ext
        # 是否加载EndoSlam深度先验
        self.depth_prior_endoslam = depth_prior
        # 图像加载器（RGB/灰度）
        self.loader = pil_loader
        self.loader_gray = pil_loaded_gray
        # 图像转张量/张量转PIL的工具
        self.to_tensor = transforms.ToTensor()
        self.to_PIL = transforms.ToPILImage()
        
        # 基础采样频率
        self.sampling_frequency = sampling_frequency
        
        # CT图像resize变换（双线性插值）
        self.resize_ct = transforms.Resize((self.height, self.width), 
                                           interpolation=transforms.InterpolationMode.BILINEAR)
        
        # 颜色抖动参数（兼容不同版本torchvision）
        try:
            # 新版本：范围元组
            self.brightness = (0.8, 1.2)  # 亮度调整范围
            self.contrast = (0.8, 1.2)    # 对比度调整范围
            self.saturation = (0.8, 1.2)  # 饱和度调整范围
            self.hue = (-0.1, 0.1)        # 色调调整范围
        except TypeError:
            # 旧版本：单一数值
            self.brightness = 0.5
            self.contrast = 0.3
            self.saturation = 0.2
            self.hue = 0.1

        # 多尺度resize变换字典（为每个尺度预定义resize）
        self.resize = {}
        for i in range(self.num_scales):
            s = 2 ** i  # 尺度系数（0:1x,1:1/2x,2:1/4x,3:1/8x）
            self.resize[i] = transforms.Resize((self.height // s, self.width // s),
                                         interpolation=self.interp)

        # 数据增强变换组合
        self.transforms_aug = transforms.Compose([
                # 颜色抖动（亮度/对比度/饱和度/色调）
                transforms.ColorJitter(self.brightness, self.contrast, self.saturation, self.hue),
                # 随机水平翻转（概率0.5）
                transforms.RandomHorizontalFlip(p=0.5),
        ])
        
        # 是否加载深度真值（默认关闭）
        self.load_depth = False
```

- 类构造函数
- 一个视觉数据集类需要哪些属性呢？
  - 图像读取：
    - 数据集根路径，文件列表
    - 图像加载器，灰度转换
  - 图像处理工具：
    - 图像裁剪：
      - 按照2的指数倍裁剪图像，区分级别
    - 图像增强：
      - 颜色抖动（可以通过元组设置抖动范围），随机水平翻转，用特定插值方式
  - 模型本身的一些配置参数
    - 需要加载的帧索引列表（用于判断是双目估计还是单目深度）



### 预处理函数

```python
    def preprocess(self, inputs, color_aug):
        """
        图像预处理：多尺度调整 + 数据增强 + 张量转换
        关键：对同一数据项的所有图像应用相同的增强，保证时序/立体一致性
        
        Args:
            inputs (dict): 包含原始图像的字典，键为("color", frame_idx, scale)
            color_aug (transform): 颜色增强变换（或恒等变换）
        """
        # 第一步：生成多尺度图像金字塔（从scale -1到0/1/2/3）
        for k in list(inputs):
            frame = inputs[k]
            if "color" in k:
                n, im, i = k  # 解析键：(名称前缀, 帧索引, 尺度)
                # 为每个尺度生成resize后的图像
                for i in range(self.num_scales):
                    inputs[(n, im, i)] = self.resize[i](inputs[(n, im, i - 1)])

        # 第二步：转换为张量并应用颜色增强
        for k in list(inputs):
            f = inputs[k]
            if "color" in k:
                n, im, i = k
                # 原始图像转张量
                inputs[(n, im, i)] = self.to_tensor(f)
                # 初始化增强图像键（避免键不存在）
                if not inputs.get((n + "_aug", im, i), 0):
                    inputs[(n + "_aug", im, i)] = 0 
                    
                # 固定随机种子，保证同一数据项的所有图像增强一致
                state = torch.get_rng_state()
                # 增强图像转张量
                inputs[(n + "_aug", im, i)] = self.to_tensor(color_aug(f))
                # 恢复随机种子
                torch.set_rng_state(state)

```

- 投入单个数据（字典）与需要应用的图像变化
- 这里利用键值对（索引为名称、帧索引、尺度）的方式去给图像数据打标签
- 使用`for k in list(dir)`取迭代字典的键，并应用图像变换
- 如果为彩色图，则应用增强图并在原字典插入增强后的彩色图
- **固定随机种子与恢复随机种子** : `torch.get_rng_state`/`torch.set_rng_state`



### Dataset的`__getitem__`虚函数重写

```python 
def __getitem__(self, index):
        """
        核心方法：根据索引获取单个数据项（字典形式）
        返回字典的键说明：
            ("color", <frame_id>, <scale>): 原始彩色图像张量
            ("color_aug", <frame_id>, <scale>): 增强后的彩色图像张量
            ("K", scale)/("inv_K", scale): 对应尺度的相机内参/内参逆矩阵
            "stereo_T": 立体相机外参矩阵（仅当包含"s"帧时）
            "depth_gt": 深度真值（仅当load_depth=True时）
            ("color_depth", 0, 0): 深度先验图像（仅当depth_prior=True时）
        
        <frame_id>: 帧索引（-1/0/1表示时序帧，"s"表示立体对）
        <scale>: 尺度（-1:原始尺寸, 0:全尺寸, 1:1/2, 2:1/4, 3:1/8）
        
        Args:
            index (int): 数据项索引
        Returns:
            dict: 包含图像、相机参数等的训练数据字典
        """
        # 第一步：确定当前采样频率
        if self.random_frequency:
            # 随机采样频率：1 ~ sampling_frequency-1之间的整数
            curr_sampling_rate = np.random.randint(1, self.sampling_frequency, size=1)[0]
        else:
            # 固定采样频率
            curr_sampling_rate = self.sampling_frequency 
            
        # 初始化数据字典
        inputs = {}
   
        # 第二步：确定是否启用颜色增强
        if self.data_aug: 
            do_color_aug = self.is_train and random.random() > 0.5
        else:
            do_color_aug = False
            
        # 第三步：确定是否启用水平翻转
        do_flip = self.is_train and random.random() > 0.5

        # 获取帧索引、文件夹、视角、方向（需子类实现get_folder_path）
        frame_index, folder, side, fw = self.get_folder_path(self.filenames[index])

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

        # 第五步：加载深度先验（如果启用）
        if self.depth_prior_endoslam:
            inputs[("color_depth", 0, 0)] = self.to_tensor(self.get_depth_endoslam(folder, frame_index))
        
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

        # 第七步：定义颜色增强变换（或恒等变换）
        if do_color_aug:
            color_aug = self.transforms_aug
        else:
            color_aug = (lambda x: x)  # 恒等变换

        # 第八步：执行图像预处理（多尺度+增强+张量转换）
        self.preprocess(inputs, color_aug)
        
        # 清理原始尺度（scale=-1）的图像（已生成多尺度版本）
        for i in self.frame_idxs:
            del inputs[("color", i, -1)]
            del inputs[("color_aug", i, -1)]

        # 第九步：加载深度真值（如果启用）
        if self.load_depth:
            depth_gt = self.	get_depth(folder, frame_index, side, do_flip)
            inputs["depth_gt"] = np.expand_dims(depth_gt, 0)  # 添加通道维度
            inputs["depth_gt"] = torch.from_numpy(inputs["depth_gt"].astype(np.float32))

        # 第十步：添加立体变换矩阵（如果包含立体对）
        if "s" in self.frame_idxs:
            stereo_T = np.eye(4, dtype=np.float32)  # 4x4单位矩阵
            # 根据翻转状态和视角调整基线
            baseline_sign = -1 if do_flip else 1
            side_sign = -1 if side == "l" else 1
            stereo_T[0, 3] = side_sign * baseline_sign * 0.1  # X轴平移（基线）

            inputs["stereo_T"] = torch.from_numpy(stereo_T)
            
        return inputs
```

- 主要实流程
  - 确定对视频的帧采样频率
  - 判断是否图像增强
  - 通过`get_folder_path`获得帧索引，文件夹，视角，方向
  - 遍历帧索引（单目相机前后帧，双目相机s），判断是双目相机还是单目视频流：
    - 如果是双目相机，标定是左侧还是右侧，加载对面侧的图像
    - 如果是单目相机，根据帧采样频率判断前后帧在哪，并加入到输出字典里面
  - 将相机内参矩阵经过尺度变化后加入到字典中
  - 执行图像的预处理，得到更多的属性
  - 可选：加载深度真值
  - 可选：添加立体矩阵



### 临时调试存储PIL图像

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



### 获取图像的虚方法

```python
    def get_folder_path(self, filename):
        """
        子类必须实现：解析文件名获取帧索引、文件夹、视角、方向
        Args:
            filename (str): 文件名/行（来自filenames列表）
        Returns:
            tuple: (frame_index, folder, side, fw)
        """
        raise NotImplementedError
    
    def get_color(self, folder, frame_index, side, do_flip):
        """
        子类必须实现：加载指定帧的彩色图像
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角（l/r）
            do_flip (bool): 是否水平翻转
        Returns:
            PIL.Image: 加载并处理后的图像
        """
        raise NotImplementedError
```

- 这里必须重写解析文件名获取帧索引和文件夹路径，视角（双目），方向（单目视频流前后帧）的虚方法
- 这里必须重写获得彩色图像的虚方法  



## LungDataSet数据集子类

### 子类构造函数

```python
class LungDataset(MonoDataset):
    """
    肺部数据集类（继承自MonoDataset基类）
    实现肺部医学图像的特定加载逻辑：
    - 预设肺部相机内参
    - 图像底部裁剪（去除64像素无效区域）
    - 支持灰度/彩色图像加载
    - 解析特定格式的文件名
    """
    
    def __init__(self, *args, **kwargs):
        """
        初始化肺部数据集
        Args:
            *args: 传递给基类的位置参数
            **kwargs: 传递给基类的关键字参数
        """
        super(LungDataset, self).__init__(*args, **kwargs)

        # 预设肺部相机内参矩阵（4x4，归一化坐标）
        # [fx, 0, cx, 0; 0, fy, cy, 0; 0,0,1,0; 0,0,0,1]
        self.K = np.array([[0.635, 0, 0.48, 0],
                           [0, 0.634, 0.50, 0],
                           [0, 0, 1, 0],
                           [0, 0, 0, 1]], dtype=np.float32)

        # 视角映射：将字符串标识映射为数字（"2"→2, "3"→3, "l"→2, "r"→3）
        self.side_map = {"2": 2, "3": 3, "l": 2, "r": 3}
        
        # 图像resize变换（使用基类定义的插值方式self.interp）
        self.resizeTransform = transforms.Resize((self.height, self.width),
                                        interpolation=self.interp)
```

- 初始化内窥镜相机内参矩阵与resize变化字典

### 重写虚方法：加载彩色图像

```python 
    def get_color(self, folder, frame_index, side, do_flip, resize = False):
        """
        加载彩色图像（基类MonoDataset的核心调用方法）
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角标识
            do_flip (bool): 是否水平翻转
            resize (bool): 是否需要resize
        Returns:
            PIL.Image: 处理后的RGB彩色图像
        """
        # 获取图像完整路径
        path = self.get_image_path(folder, frame_index, side)
        
        # 检查文件是否存在
        if not os.path.isfile(path):
            return print('no file{%s}'.format(path))
        
        # 使用基类的RGB加载器加载图像
        color = self.loader(path)
        
        # 同get_gray：先裁剪底部64像素，再resize
        if resize: 
            color = self.resizeTransform(color.crop((0, 0, color.size[0], color.size[1]-64)))
        
        # 水平翻转
        if do_flip:
            color = color.transpose(pil.FLIP_LEFT_RIGHT)

        return color
```

- 根据索引和文件名称获取图像的具体路径
- 使用父类的RGB加载器加载图像
- 对图像进行缩放和翻转处理

### 加载解析文件名称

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

### 重写虚方法：根据文件名称得到文件属性

```python
    def get_folder_path(self, filename):
        """
        解析文件名（基类MonoDataset的核心调用方法）
        文件名格式假设："folder frame_index side"（3部分）或其他
        Args:
            filename (str): 文件名/行字符串
        Returns:
            tuple: (frame_index, folder, side, fw_)
                - fw_: 文件夹名称的最后一部分（作为方向标识）
        """
        line = filename.split()
        folder = line[0]  # 第一部分：文件夹路径

        # 从文件夹路径中提取最后一级作为方向标识fw_
        fw_ = folder.split('/')[-1]
        
        # 提取帧索引（如果有3部分则取第二部分，否则默认为0）
        if len(line) == 3:
            frame_index = int(line[1])
        else:
            frame_index = 0

        # 提取视角（如果有3部分则取第三部分，否则为None）
        if len(line) == 3:
            side = line[2]
        else:
            side = None
            
        return frame_index, folder, side, fw_
```

- 解析monodepthv2网络的文件名称
- 返回帧索引，文件夹，方向（双目），前后帧（单目）

## LungRAWDataset数据集子类

### 重写虚方法：构建彩色/灰度图像的完整路径

```python
    def get_image_path(self, folder, frame_index, side):
        """
        构建彩色/灰度图像的完整路径（实现父类抽象方法）
        路径格式：data_path/folder/frame_index.img_ext
        Args:
            folder (str): 图像文件夹
            frame_index (int): 帧索引
            side (str): 视角标识（本类未使用，保留接口）
        Returns:
            str: 图像完整路径
        """
        # 帧索引格式化为10位数字（如123→0000000123）+ 扩展名
        f_str = "{:010d}{}".format(frame_index, self.img_ext)
        
        # 构建路径：data_path/folder/f_str
        # （注释掉的旧代码是用于KITTI-like格式，本类简化为直接在folder下）
        # image_path = os.path.join(
        #     self.data_path, folder, "image_0{}/data".format(self.side_map[side]), f_str)
        
        image_path = os.path.join(
            self.data_path, folder, f_str)

        return image_path
```

- 构建图像完整路径

### 加载深度真值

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



## 数据集文件流

- 数据集类构造函数的核心参数：`data_path`（数据根目录）、`filenames`（一个包含所有数据条目名字的文本列表）

```
1. 初始化
   LungDataset(filenames) 
      -> 记住路径和参数

2. 取数据 (index)
   |
   v
3. 解析名字 (get_folder_path)
   "folder/ 123 l" -> (123, folder, l)
   |
   v
4. 加载图像 (get_color)
   |
   +--> 4.1 拼路径 (get_image_path) -> "/data/folder/0000000123.png"
   +--> 4.2 PIL 读取
   +--> 4.3 裁剪/翻转
   |
   v
5. 加载深度 (get_depth) [可选]
   |
   v
6. 预处理 (preprocess)
   |
   +--> 6.1 生成多尺度 (1x, 1/2x...)
   +--> 6.2 颜色增强 (固定随机种子)
   +--> 6.3 转为 Tensor
   |
   v
7. 计算内参 (K, inv_K)
   |
   v
8. 返回 Dict
   {("color_aug", 0, 0): tensor, "K": tensor, ...}
```

## Trainer训练器类

### 类构造函数

```python
class Trainer:
    """
    内窥镜单目深度+位姿估计训练器类
    核心功能：模型构建、数据加载、训练/验证流程、损失计算、位姿轨迹评估、模型保存/加载
    基于Monodepth2扩展，新增高斯掩码、位姿一致性约束等内窥镜专属功能
    """
    def __init__(self, options, lr=1e-6, sampling=1, wandb_config='', wandb_obj=None, frac=0):
        """
        训练器初始化：配置参数、模型构建、数据加载、损失函数初始化、日志配置
        :param options: 全局配置对象（包含所有训练/模型/数据参数）
        :param lr: 学习率，默认1e-6
        :param sampling: 帧采样频率，适配内窥镜序列帧间隔，默认1
        :param wandb_config: wandb配置参数，默认空
        :param wandb_obj: wandb日志对象，默认None
        :param frac: 重投影损失中SSIM/L1的权重系数，默认0
        """
        self.opt = options  # 保存全局配置
        print(f'learning rate {lr} sampling frequency : {sampling}')  # 打印超参

        # 生成静态高斯掩码（备用，实际使用动态生成的高斯掩码）
        gauss_static = self.gkern(192)  # 生成192x192的2D高斯核
        gauss_static[gauss_static < 0.6] = 0  # 过滤低置信度区域
        gauss_static[gauss_static != 0.0] = 1.0  # 二值化掩码
        self.gauss_static_mask = gauss_static  # 保存静态高斯掩码

        # 初始化位姿轨迹评估的最优指标（ATE：绝对轨迹误差，RE：旋转误差）
        self.min_mean_trajectory_ates = 1000000
        self.min_mean_trajectory_res = 1000000
        self.min_std_trajectory_ates = 1000000
        self.min_std_trajectory_res = 1000000

        # 超参数保存：用于网格搜索/超参优化
        self.frac = frac  # 重投影损失SSIM/L1权重
        self.sampling_frequency = sampling  # 帧采样频率
        self.learning_rate = lr  # 学习率
        # 将超参同步到全局配置对象
        self.opt.frac = frac
        self.opt.learning_rate = lr
        self.opt.sampling_frequency = sampling
        # 模型名格式化：包含高斯掩码、位姿一致性、长时一致性开关
        self.opt.model_name = self.opt.model_name.format(
            self.opt.enable_gauss_mask, self.opt.pose_consistency_loss, self.opt.longterm_consistency_loss
        )
        # 初始化wandb日志对象，实验名标注高斯训练/判别器类型
        self.wanb_obj = wandb_logging.wandb_logging(
            self.opt, experiment_name=f'gaussTrain_{False}_disc_prior_{"patchGAN"}'
        )

        # 初始化轨迹误差记录文件（写模式）
        self.writeFile(mode="w")
        # 构建日志保存路径：日志目录+模型名+学习率
        self.log_path = os.path.join(self.opt.log_dir, f'{self.opt.model_name}_{self.learning_rate}')

        # 校验图像尺寸：必须是32的倍数（ResNet编码器下采样要求）
        assert self.opt.height % 32 == 0, "'height' must be a multiple of 32"
        assert self.opt.width % 32 == 0, "'width' must be a multiple of 32"

        # 模型字典：存储所有子模型（编码器/解码器/高斯掩码模块等）
        self.models = {}
        # 待训练参数列表：收集所有需要优化的模型参数
        self.parameters_to_train = []

        # 设备初始化：优先GPU，可通过no_cuda开关强制CPU
        self.device = torch.device("cpu" if self.opt.no_cuda else "cuda")
        self.si_loss = SLlog()  # 自定义日志损失层（备用）
        self.num_scales = len(self.opt.scales)  # 多尺度数量（如[0,1,2]表示3个尺度）
        self.num_input_frames = len(self.opt.frame_ids)  # 输入帧数量（如[0,-1,1]表示3帧）
        # 位姿模型输入帧数量：pairs模式为2帧，否则为输入帧总数
        self.num_pose_frames = 2 if self.opt.pose_model_input == "pairs" else self.num_input_frames

        # 校验：输入帧ID必须以0（目标帧）开头
        assert self.opt.frame_ids[0] == 0, "frame_ids must start with 0"
        # 是否使用位姿网络：仅当使用立体且仅输入0帧时不使用，其余情况均使用
        self.use_pose_net = not (self.opt.use_stereo and self.opt.frame_ids == [0])

        # 初始化位姿一致性损失函数：旋转+平移分别用MSE
        if self.opt.pose_consistency_loss:
            self.pose_consistency_criterion_rot = nn.MSELoss()
            self.pose_consistency_criterion_trans = nn.MSELoss()
        # 初始化长时位姿一致性损失函数：MSE
        if self.opt.longterm_consistency_loss:
            self.longterm_consistency_criterion = nn.MSELoss()

        # 光流模块：开关控制，包含光流编码器/解码器/空间变换/遮挡掩码计算
        if self.opt.optical_flow:
            # 光流编码器：ResNet，输入2帧拼接图像
            self.models["position_encoder"] = networks.ResnetEncoder(
                self.opt.num_layers, self.opt.weights_init == "pretrained", num_input_images=2)
            self.models["position_encoder"].to(self.device)
            # 光流解码器：基于编码器特征输出多尺度光流
            self.models["position"] = networks.PositionDecoder(
                self.models["position_encoder"].num_ch_enc, self.opt.scales)
            self.models["position"].to(self.device)
            # 将光流模块参数加入待训练列表
            self.parameters_to_train += list(self.models["position_encoder"].parameters())
            self.parameters_to_train += list(self.models["position"].parameters())
            # 空间变换模块：用于光流引导的图像配准
            self.spatial_transform = SpatialTransformer((self.opt.height, self.opt.width))
            self.spatial_transform.to(self.device)
            # 遮挡掩码计算：后向/双向遮挡
            self.get_occu_mask_backward = get_occu_mask_backward((self.opt.height, self.opt.width))
            self.get_occu_mask_backward.to(self.device)
            self.get_occu_mask_bidirection = get_occu_mask_bidirection((self.opt.height, self.opt.width))
            self.get_occu_mask_bidirection.to(self.device)
            # 【注意】原代码未初始化self.position_depth，此处添加避免运行报错
            self.position_depth = {}
            for scale in self.opt.scales:
                h = self.opt.height // (2 ** scale)
                w = self.opt.width // (2 ** scale)
                self.position_depth[scale] = optical_flow((h, w), self.opt.batch_size, h, w)
                self.position_depth[scale].to(self.device)

        # 多尺度resize变换：用于高斯掩码适配不同尺度的图像/特征
        self.resize_transform = {}
        for s in self.opt.scales:
            self.resize_transform[s] = Resize((192 // 2 ** s, 192 // 2 ** s))

        # 高斯掩码生成模块：开关控制，内窥镜专属，过滤无效背景区域
        if self.opt.enable_gauss_mask:
            # 图像特征分解网络：UNet，输入3通道图像，输出3通道分解特征
            self.models['decompose'] = networks.UNet(3, 3)
            # 高斯参数预测网络：FCN，输出16维（4组高斯的均值/标准差，各4维）
            self.models['sigma_combined'] = networks.FCN(output_size=16)
            # 高斯掩码生成层：输入高斯参数，输出192x192高斯掩码
            self.models['gaussian1'] = networks.GaussianLayer(192)
            # 模型设备迁移
            self.models['decompose'].to(self.device)
            self.models['sigma_combined'].to(self.device)
            self.models['gaussian1'].to(self.device)
            # 高斯模块初始化为评估模式（原代码设计：高斯模块不参与训练，固定权重）
            self.set_eval_gauss()

        # 立体视觉扩展：添加立体帧ID（"s"），适配双目深度估计
        if self.opt.use_stereo:
            self.opt.frame_ids.append("s")

        # 深度估计核心模型：ResNet编码器 + Depth解码器
        # 1. 深度编码器：ResNet，支持预训练权重初始化
        self.models["encoder"] = networks.ResnetEncoder(
            self.opt.num_layers, self.opt.weights_init == "pretrained")
        self.models["encoder"].to(self.device)
        self.parameters_to_train += list(self.models["encoder"].parameters())
        # 2. 深度解码器：基于编码器多尺度特征，输出多尺度视差图
        self.models["depth"] = networks.DepthDecoder(
            self.models["encoder"].num_ch_enc, self.opt.scales)
        self.models["depth"].to(self.device)
        self.parameters_to_train += list(self.models["depth"].parameters())

        # 位姿估计核心模型：三种模式可选，默认separate_resnet（独立ResNet编码器）
        if self.use_pose_net:
            if self.opt.pose_model_type == "separate_resnet":
                # 独立位姿编码器：ResNet，输入位姿帧对（2帧）
                self.models["pose_encoder"] = networks.ResnetEncoder(
                    self.opt.num_layers,
                    self.opt.weights_init == "pretrained",
                    num_input_images=self.num_pose_frames)
                self.models["pose_encoder"].to(self.device)
                self.parameters_to_train += list(self.models["pose_encoder"].parameters())
                # 位姿解码器：输出旋转（轴角/欧拉角）和平移向量
                self.models["pose"] = networks.PoseDecoder(
                    self.models["pose_encoder"].num_ch_enc,
                    num_input_features=1,
                    num_frames_to_predict_for=2)
            elif self.opt.pose_model_type == "shared":
                # 共享深度编码器：使用深度编码器的特征做位姿估计
                self.models["pose"] = networks.PoseDecoder(
                    self.models["encoder"].num_ch_enc, self.num_pose_frames)
            elif self.opt.pose_model_type == "posecnn":
                # PoseCNN：轻量级位姿估计网络，直接输入图像拼接
                self.models["pose"] = networks.PoseCNN(
                    self.num_input_frames if self.opt.pose_model_input == "all" else 2)
            # 位姿模型设备迁移+参数加入待训练列表
            self.models["pose"].to(self.device)
            self.parameters_to_train += list(self.models["pose"].parameters())

        # 预测掩码模块：开关控制，替代Monodepth2的自动掩码，需关闭automasking
        if self.opt.predictive_mask:
            assert self.opt.disable_automasking, "使用predictive_mask时必须关闭automasking"
            # 预测掩码解码器：基于DepthDecoder修改，输出每个源帧的掩码
            self.models["predictive_mask"] = networks.DepthDecoder(
                self.models["encoder"].num_ch_enc, self.opt.scales,
                num_output_channels=(len(self.opt.frame_ids) - 1))
            self.models["predictive_mask"].to(self.device)
            self.parameters_to_train += list(self.models["predictive_mask"].parameters())

        # 优化器初始化：Adam，输入所有待训练参数+学习率
        self.model_optimizer = optim.Adam(self.parameters_to_train, self.learning_rate)

        # 加载预训练模型：开关控制，原代码注释了实际加载逻辑，仅打印提示
        if self.opt.load_weights_folder is not None:
            self.load_model()

        # 打印训练信息：模型名/日志路径/使用设备
        print("Training model named:\n  ", self.opt.model_name)
        print("Models and tensorboard events files are saved to:\n  ", self.opt.log_dir)
        print("Training is using:\n  ", self.device)

        # 数据集映射：内窥镜数据集对应LungRAWDataset（肺内镜原始数据集）
        datasets_dict = {"endovis": datasets.LungRAWDataset}
        self.dataset = datasets_dict[self.opt.dataset]

        # 加载训练/验证集文件列表：txt文件存储图像路径
        fpath = os.path.join(os.path.dirname(__file__), "splits", self.opt.split, "phantom_all_{}_fw.txt")
        train_filenames = readlines(fpath.format("train"))  # 训练集文件列表
        val_filenames = readlines(fpath.format("val"))      # 验证集文件列表
        img_ext = '.png'  # 图像格式

        # 计算总训练步数：样本数/批次大小 * 训练轮数
        num_train_samples = len(train_filenames)
        self.num_total_steps = num_train_samples // self.opt.batch_size * self.opt.num_epochs

        # 构建训练数据集：开启数据增强、指定帧采样频率
        train_dataset = self.dataset(
            self.opt.data_path, train_filenames, self.opt.height, self.opt.width,
            self.opt.frame_ids, 4, data_augment=True, is_train=True,
            img_ext=img_ext, len_ct_depth_data=2082, sampling_frequency=self.sampling_frequency)
        # 训练数据加载器：打乱数据、丢弃不完整批次
        self.train_loader = DataLoader(train_dataset, self.opt.batch_size, True, drop_last=True)

        # 构建验证数据集：关闭数据增强、采样频率固定为2
        val_dataset = self.dataset(
            self.opt.data_path, val_filenames, self.opt.height, self.opt.width,
            self.opt.frame_ids, 4, is_train=False, data_augment=False,
            img_ext=img_ext, len_ct_depth_data=0, sampling_frequency=2)
        # 验证数据加载器：打乱数据、丢弃不完整批次
        self.val_loader = DataLoader(val_dataset, self.opt.batch_size, True, drop_last=True)
        self.val_iter = iter(self.val_loader)  # 验证集迭代器，循环取数

        # 位姿轨迹评估：开关控制，加载评估集+真实位姿（GT）
        if self.opt.eval_pose_trajectory:
            # 评估集文件列表/GT位姿路径
            fpath_trajectory = os.path.join(os.path.dirname(__file__), "splits", self.opt.split, "test_files_phantom_{}.txt")
            fpath_gt = os.path.join(os.path.dirname(__file__), "splits", self.opt.split, "gt_poses_phantom_{}.npz")
            # 加载评估集文件列表：14（未训练）/1（训练过），各取前50帧
            val_traj_14_filenames = readlines(fpath_trajectory.format("14"))[0:50]
            val_traj_1_filenames = readlines(fpath_trajectory.format("1"))[0:50]
            # 构建轨迹评估数据集：关闭数据增强、时序保序
            val_trajectory_14_dataset = self.dataset(
                self.opt.data_path, val_traj_14_filenames, self.opt.height, self.opt.width,
                self.opt.frame_ids, 4, is_train=False, img_ext=img_ext, len_ct_depth_data=0)
            val_trajectory_1_dataset = self.dataset(
                self.opt.data_path, val_traj_1_filenames, self.opt.height, self.opt.width,
                self.opt.frame_ids, 4, is_train=False, img_ext=img_ext, len_ct_depth_data=0)
            # 轨迹评估数据加载器：关闭打乱、保证帧时序连续性
            self.val_traj_14_loader = DataLoader(
                val_trajectory_14_dataset, self.opt.batch_size, shuffle=False, drop_last=True)
            self.val_traj_1_loader = DataLoader(
                val_trajectory_1_dataset, self.opt.batch_size, shuffle=False, drop_last=True)
            # 加载GT位姿：npz格式，key为"data"
            self.gt_local_poses_14 = np.load(fpath_gt.format("13"), fix_imports=True, encoding='latin1')["data"]
            self.gt_local_poses_1 = np.load(fpath_gt.format("1"), fix_imports=True, encoding='latin1')["data"]

        # 初始化SSIM损失：用于重投影损失，可通过no_ssim开关关闭
        if not self.opt.no_ssim:
            self.ssim = SSIM()
            self.ssim.to(self.device)

        # 初始化3D操作层：反投影（深度→点云）、投影（点云→像素），按尺度实例化
        self.backproject_depth = {}  # 深度反投影层
        self.project_3d = {}          # 3D点云投影层
        for scale in self.opt.scales:
            h = self.opt.height // (2 ** scale)
            w = self.opt.width // (2 ** scale)
            self.backproject_depth[scale] = BackprojectDepth(self.opt.batch_size, h, w)
            self.backproject_depth[scale].to(self.device)
            self.project_3d[scale] = Project3D(self.opt.batch_size, h, w)
            self.project_3d[scale].to(self.device)

        # 深度评估指标名：绝对相对误差/平方相对误差/均方根误差等
        self.depth_metric_names = [
            "de/abs_rel", "de/sq_rel", "de/rms", "de/log_rms", "da/a1", "da/a2", "da/a3"]

        # 打印数据集信息：分割名/训练/验证样本数
        print("Using split:\n  ", self.opt.split)
        print("There are {:d} training items and {:d} validation items\n".format(
            len(train_dataset), len(val_dataset)))

        # 保存配置参数到磁盘：便于实验复现
        self.save_opts()
```



- 初始化指标
  - 初始化位姿评估的最优指标
- 初始化超参数
  - 保存超参数到类的属性中，同时将超参数同步到类的全局配置对象中
- 初始化日志
  - 建立wandb日志对象，记录当前训练的模型的属性
  - 初始化轨迹误差文件
  - 初始化日志保存路径
- 校验图像格式
  - 校验图像尺寸
- 初始化模型与待优化的模型参数
  - 建立模型字典和参数列表
- 初始化设备
  - 判断是GPU还是CPU
- 初始化位姿模型预测设置
  - 多尺度数量与预测的帧数量
  - 输入帧校验
  - 是否使用输入帧网络
- 初始化损失函数
  - 位姿一致性损失函数：MSE
  - 长期一致性损失函数：MSE
- 初始化光流模块
  - 在模型字典里面添加
    - 光流编码器（ResNet）
    - 光流解码器（用光流编码器生成的多尺度特征生成对应的位姿）
    - 将两个模型的参数添加到参数列表
  - 初始化光流的空间变化板块->投入光流输出经过光流变化后的像素点，用于SSIM损失计算和图像配准
  - 初始化生成光流场的板块
- 初始化高斯掩码板块：151行
- 初始化深度板块：
  - 深度编码器（ResNet）：可以初始化特征
  - 深度解码器：输出多尺度视差图
- 初始化位姿板块：
  - 使用独立位姿编码器：
    - 使用ResNet做位姿编码
    - 使用解码器输出旋转与平移向量
- 初始化优化器：投入代优化参数与学习率
- 打印日志信息

- 做数据集映射：增加内窥镜原始数据集
  - 这里使用了一个类构造器
  - 将对象构造器（类）本身作为一个属性
- 获得数据集文件路径（读取txt，分割字符串或者文件名列表）
- 计算总训练轮数：样本数/batch * epoch
- 类构造器实例化一个数据集对象
- 构建数据集
  - 训练集
    - 实例化一个数据集对象
    - 使用dataloader创建一个数据集加载器（打乱数据，丢弃不完整批次）
  - 测试集
    - 实例化一个数据集对象
    - 使用dataloader创建一个数据集加载器（打乱数据，丢弃不完整批次）、
    - 取测试集的迭代器属性
- 可选：使用真实位姿评估（暂时先不看了）

- 初始化3D操作层
  - 建立深度->点云与点云->深度的操作
  - 初始化了投影的对象

### train核心训练函数

```python
    def train(self):
        """训练主流程：遍历所有轮数，执行每轮训练+验证+轨迹评估+模型保存"""
        self.epoch = 0  # 轮数初始化
        self.step = 0   # 全局步数初始化
        self.start_time = time.time()  # 训练开始时间
        # 遍历所有训练轮数
        for self.epoch in range(self.opt.num_epochs):
            self.run_epoch()  # 执行单轮训练+批次验证

            # 位姿轨迹评估：每轮训练后评估，更新最优指标并写入文件
            if self.opt.eval_pose_trajectory:
                traj_outputs, traj_losses = self.get_trajectory_error(self.val_traj_14_loader, self.gt_local_poses_14)
                # 更新最优轨迹误差
                if traj_losses['mean_ates'] < self.min_mean_trajectory_res:
                    self.min_mean_trajectory_ates = traj_losses['mean_ates']
                    self.min_mean_trajectory_res = traj_losses['mean_res']
                    self.min_std_trajectory_ates = traj_losses['std_ates']
                    self.writeFile()  # 写入文件
                # 记录轨迹评估日志到wandb
                self.log_wand("val2", traj_outputs, traj_losses, self.wanb_obj, step=self.epoch, character="trajectory")

            # 模型保存：按保存频率保存，默认每N轮保存一次
            if self.epoch >= 0 and (self.epoch + 1) % self.opt.save_frequency == 0:
                self.save_model()
        # 训练结束，关闭wandb日志
        self.wanb_obj.finishWandb()
```

- 每轮训练后评估，更新最优指标并写入文件
- 保存模型参数

### run_epoch单轮训练流程

```python 
    def run_epoch(self):
        """单轮训练流程：遍历训练集批次，执行前向传播+损失计算+反向传播+批次验证+日志记录"""
        print("Training")
        self.set_train()  # 所有模型设置为训练模式
        gaussian_reponse = None  # 高斯掩码结果，用于日志记录

        num_run = 0  # 批次计数
        for batch_idx, inputs in enumerate(self.train_loader):
            self.set_train()
            num_run += 1
            before_op_time = time.time()  # 批次开始时间

            # 高斯掩码生成+图像过滤：内窥镜专属，开关控制
            if self.opt.enable_gauss_mask:
                gaussian_reponse = {'gaussian_mask1': [], 'original': []}
                self.set_eval_gauss()  # 高斯模块保持评估模式
                # 所有输入数据设备迁移
                for key, ipt in inputs.items():
                    inputs[key] = ipt.to(self.device)
                # 为所有输入帧生成高斯掩码并融合
                gauss_mask_combined = []
                for frame_id in self.opt.frame_ids:
                    # 1. 图像特征分解：UNet输出分解特征
                    features = self.models["decompose"](inputs["color_aug", frame_id, 0])
                    # 2. 预测高斯参数：FCN输出16维高斯参数
                    sigma_out_combined = self.models['sigma_combined'](features[0])
                    # 3. 生成4组高斯掩码：每组4维参数
                    gaussian_mask1 = self.models["gaussian1"](sigma_out_combined[:, :4])
                    gaussian_mask2 = self.models["gaussian1"](sigma_out_combined[:, 4:8])
                    gaussian_mask3 = self.models["gaussian1"](sigma_out_combined[:, 8:12])
                    gaussian_mask4 = self.models["gaussian1"](sigma_out_combined[:, 12:16])
                    # 4. 融合4组高斯掩码：取平均
                    gauss_mask_combined.append(gaussian_mask1[0]/4 + gaussian_mask2[0]/4 + gaussian_mask3[0]/4 + gaussian_mask4[0]/4)
                # 融合所有帧的高斯掩码：取最小值（保留所有帧的共同有效区域）
                mask, idx = torch.min(torch.cat(gauss_mask_combined, 1), 1, keepdim=True)
                # 过滤低置信度区域：低于阈值置0
                mask[mask < self.opt.gauss_mask_threshold] = 0
                # 保存高斯掩码结果，用于日志可视化
                gaussian_reponse['gaussian_mask1'].append(mask[:, None, :, :][:4])
                gaussian_reponse['original'].append(inputs["color_aug", frame_id, 0])
                # 多尺度适配：为每个尺度生成对应的高斯掩码
                for s in self.opt.scales:
                    inputs.update({("gauss_mask", s): self.resize_transform[s](mask)})
                    # 高斯掩码二值化：0/1
                    mask_t = torch.ones(inputs[("gauss_mask", s)].shape).cuda()
                    new_mask = inputs[("gauss_mask", s)]
                    mask_t[new_mask == 0] = 0
                    # 高斯掩码过滤图像：仅保留有效区域
                    for frame_id in self.opt.frame_ids:
                        inputs["color_aug_original", frame_id, s] = inputs["color_aug", frame_id, s]
                        inputs["color_aug", frame_id, s] = inputs["color_aug", frame_id, s] * mask_t

            # 批次处理：前向传播+损失计算
            outputs, losses = self.process_batch(inputs)
            # 反向传播：梯度清零→损失回传→优化器更新
            self.model_optimizer.zero_grad()
            losses["loss"].backward()
            self.model_optimizer.step()

            # 计算批次处理耗时
            duration = time.time() - before_op_time
            # 日志频率：每N个批次记录一次日志+执行验证
            phase = batch_idx % self.opt.log_frequency == 0
            if phase:
                # 打印终端日志：轮数/批次/速度/损失/耗时
                self.log_time(batch_idx, duration, losses["loss"].cpu().data)
                # 计算深度评估指标：如果输入包含深度GT
                if "depth_gt" in inputs:
                    self.compute_depth_losses(inputs, outputs, losses)
                # 评估模式：关闭梯度，执行批次验证
                self.set_eval()
                with torch.no_grad():
                    # 记录训练日志到wandb：深度/视差可视化
                    self.log_wand("train2", outputs, losses, self.wanb_obj, step=self.epoch, character="disp", lr=1.,
                                    use_discriminator_loss=False, discriminator_loss=0, discriminator_response=None,
                                    gaussian_decomposition=False, gaussian_response=gauss_reponse)
                    self.log_wand("train2", outputs, losses, self.wanb_obj, step=self.epoch, character="disp", lr=1.)
                # 执行单批次验证
                self.val()
                # 切回训练模式
                self.set_train()
            # 更新全局步数
            self.step += 1
```

- 设置train模式

- 每一个batch：

  - 获得可迭代对象`train_loader`的一个输出字典
  - 将所有张量转为当前设备

  - 预测高斯掩码
    - 为所有前后帧输出高斯矩阵
    - 滤掉高斯掩码置信度低的区域
    - 保留高斯掩码结果
  - 批次处理前向传播和计算损失函数
  - 优化器行为：
    - 梯度清零
    - 反向传播
    - 更新优化器
  - 按照定量batch计算耗时
    - 使用`with`状态管理关闭torch的梯度
    - 执行单批次验证
    - 切换回训练模式
  - 

  

  

  
