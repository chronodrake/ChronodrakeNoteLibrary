---
topic: "父类：抽象类（Abstract Class）"
source: "[[迁移/原始笔记/计算机/设计范式/设计范式学习]]"
source_path: "计算机/设计范式/设计范式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/设计范式/设计范式学习]]"
---
# 父类：抽象类（Abstract Class）

> [!source] 原始来源：[[迁移/原始笔记/计算机/设计范式/设计范式学习]]

<table><thead><tr><th align="left">方法类型</th><th align="left">作用</th><th align="left">代码对应示例</th></tr></thead><tbody><tr><td align="left"><strong>模板方法 (Template Method)</strong></td><td align="left"><strong>核心流程</strong>。它按顺序调用各个基本步骤，通常定义为 <code>final</code>（防止子类乱改流程）。</td><td align="left"><code>MonoDataset.__getitem__()</code> <div class="container-Uxvbjy md-box-line-break wrapper-GYqxgQ undefined"></div>（它固定了 “解析文件名→加载图像→预处理→返回” 的流程）</td></tr><tr><td align="left"><strong>抽象方法 (Abstract Method)</strong></td><td align="left">父类只声明，<strong>子类必须实现</strong>。是算法中 “变化的部分”。</td><td align="left"><code>get_folder_path()</code>, <code>get_color()</code> <div class="container-Uxvbjy md-box-line-break wrapper-GYqxgQ undefined"></div>（不同数据集的文件名格式、路径结构不一样，必须由子类写）</td></tr><tr><td align="left"><strong>具体方法 (Concrete Method)</strong></td><td align="left">父类已经实现好的通用逻辑，<strong>子类直接复用</strong>。是算法中 “不变的部分”。</td><td align="left"><code>preprocess()</code> <div class="container-Uxvbjy md-box-line-break wrapper-GYqxgQ undefined"></div>（不管什么数据集，多尺度缩放、转 Tensor 的逻辑是一样的）</td></tr><tr><td align="left"><strong>钩子方法 (Hook Method)</strong></td><td align="left">父类提供默认实现（通常是空的或返回默认值），<strong>子类可以选择覆盖</strong>。用于 “可选的扩展点”。</td><td align="left">代码中的 <code>load_depth</code> 开关 <div class="container-Uxvbjy md-box-line-break wrapper-GYqxgQ undefined"></div>（子类可以选择开不开深度加载）</td></tr></tbody></table>
