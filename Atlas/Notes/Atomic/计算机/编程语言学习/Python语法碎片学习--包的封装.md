---
topic: "包的封装"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 包的封装

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

- 可以使用`__init__.py`封装一个包，使用`__all__`封装一个包并暴露一些可以使用的外部接口

例如神经网络的封装：

```python
"""
SS-DPE networks 模块初始化
"""
from .ResNet_encoder import ResnetEncoder, resnet_multiimage_input
from .depth_decoder import DepthDecoder
from .pose_decoder import PoseDecoder
from .pose_cnn import PoseCNN
from .optical_flow_decoder import OpticalFlowDecoder

__all__ = [
    'ResnetEncoder',
    'resnet_multiimage_input',
    'DepthDecoder',
    'PoseDecoder',
    'PoseCNN',
    'OpticalFlowDecoder'
]
```

- 这里从其同级文件中导入了一些神经网络的模型，并且封装在了`__all__`里面可以直接使用

- 在同级文件下建立这个包，可以实现
