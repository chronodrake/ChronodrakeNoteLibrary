---
topic: "Windows更改环境变量"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# Windows更改环境变量

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

入口：**右键 “此电脑”→“属性”→“高级系统设置”→“环境变量”**

<img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008211701705.png" alt="image-20251008211701705" style="zoom:33%;" />

<img src="C:\Users\sxy82\AppData\Roaming\Typora\typora-user-images\image-20251008211814300.png" alt="image-20251008211814300" style="zoom:33%;" />

- **用户变量**：只对当前用户生效
- **系统变量**：对所有账户生效，配置完成后需要重启电脑

**添加变量：找到*Path*变量：变量→编辑→“新建”，粘贴目标路径（比如 OpenCV 的`bin`文件夹路径）→确定**
