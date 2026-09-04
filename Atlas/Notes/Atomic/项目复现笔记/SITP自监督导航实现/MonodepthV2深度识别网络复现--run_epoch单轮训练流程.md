---
topic: "run_epoch单轮训练流程"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# run_epoch单轮训练流程

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
