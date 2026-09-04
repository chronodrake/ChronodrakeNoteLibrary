---
topic: "数据集文件流"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 数据集文件流

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
