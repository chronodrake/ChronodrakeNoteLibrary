---
topic: "类构造函数"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 类构造函数

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
