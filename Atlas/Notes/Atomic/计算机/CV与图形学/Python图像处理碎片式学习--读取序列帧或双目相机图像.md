---
topic: "读取序列帧或双目相机图像"
source: "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
source_path: "计算机/CV与图形学/Python图像处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]"
---
# 读取序列帧或双目相机图像

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/Python图像处理碎片式学习]]

```python 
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
```

- 通过定义数据集的帧索引，实现可以将输出的数据单元（字典）添加单目深度估计视频流的前后帧和双目深度估计左右两个相机的帧数
