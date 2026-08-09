---
topic: "子类构造函数"
source: "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
source_path: "项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]"
---
# 子类构造函数

> [!source] 原始来源：[[迁移/原始笔记/项目复现笔记/SITP自监督导航实现/MonodepthV2深度识别网络复现]]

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
