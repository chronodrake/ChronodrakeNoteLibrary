---
topic: "相机内参矩阵的尺度变化"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 相机内参矩阵的尺度变化

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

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
