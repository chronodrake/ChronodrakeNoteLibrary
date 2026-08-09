---
topic: "Dataset的`__getitem__`虚函数重写"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# Dataset的`__getitem__`虚函数重写

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
