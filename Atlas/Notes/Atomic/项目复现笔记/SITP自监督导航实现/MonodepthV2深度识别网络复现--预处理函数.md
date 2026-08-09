---
topic: "预处理函数"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 预处理函数

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
