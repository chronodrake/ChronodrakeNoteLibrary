---
topic: "train核心训练函数"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# train核心训练函数

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
