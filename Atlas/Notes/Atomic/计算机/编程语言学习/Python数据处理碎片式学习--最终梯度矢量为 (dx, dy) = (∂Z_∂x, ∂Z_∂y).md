---
topic: "最终梯度矢量为 (dx, dy) = (∂Z/∂x, ∂Z/∂y)"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
source_path: "计算机/编程语言学习/Python数据处理碎片式学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]"
---
# 最终梯度矢量为 (dx, dy) = (∂Z/∂x, ∂Z/∂y)

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python数据处理碎片式学习]]

```

返回同样是一个类似直积的二维矩阵

5. 绘制

   1. 对梯度采样防止梯度过密集

   ```python
   step = 5
   X_step = X[::step, ::step]
   Y_step = Y[::step, ::step]
   dZ_dx_step = dZ_dx[::step, ::step]
   dZ_dy_step = dZ_dy[::step, ::step] #使用ndarray的二维数组切片
   
   dZ_dx_step.clip(-6, 6, out=dZ_dx_step)
   dZ_dy_step.clip(-6, 6, out=dZ_dy_step)#这里我们需要使用clip成员函数给clip做一些大小限制，防止箭头过大
   ```

   2. 操作plt状态机初始化图像

   ```python
   plt.figure(figsize=(8, 6))  #建立画布
   
   
   plt.quiver(X_step, Y_step, dZ_dx_step, dZ_dy_step,
              color='red', scale=100, width=0.005, alpha=0.8)#绘制梯度箭头
   
   
   contour = plt.contour(X, Y, Z, levels=50, cmap='viridis') #绘制等值面
   plt.clabel(contour, inline=True, fontsize=8)#绘制等值面上的函数值
   ```

   3. 操作plt状态机处理画布

   ```python
   plt.colorbar(label='f(X,Y)') #等值线颜色条
   plt.xlabel('X', fontsize=12) 
   plt.ylabel('Y', fontsize=12) #轴标签
   plt.axis('equal')  #轴相等
   plt.grid(alpha=0.3) #网格透明度
   
   plt.show() #展示绘制结果
   ```
