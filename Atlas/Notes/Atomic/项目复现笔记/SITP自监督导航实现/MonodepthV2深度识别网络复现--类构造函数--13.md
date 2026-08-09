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
