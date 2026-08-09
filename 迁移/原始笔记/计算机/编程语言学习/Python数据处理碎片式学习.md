# Python数据处理与机器学习碎片式学习

## 前言

之前的Java碎片式学习貌似被证明是可行的

所以为了补充现在在Python数据处理上漏洞百出的知识体系

我们打算继续以这样的形式推进Python的数据处理学习

## 基础工作流

### 解决matplotlib中文问题

1. 脚本一步添加

```python
import matplotlib.pyplot as plt

# 解决中文显示
plt.rcParams["font.family"] = ["SimHei", "WenQuanYi Micro Hei", "Heiti TC"]
plt.rcParams["axes.unicode_minus"] = False
```

2. 系统配置文件更改
   1. 找到配置文件路径

运行下面代码查看配置文件位置：

```python
import matplotlib
print(matplotlib.matplotlib_fname())
```

​	2.   修改 `matplotlibrc` 文件

打开文件后，找到并修改这两行：

```ini
font.family : sans-serif
font.sans-serif : SimHei, DejaVu Sans, Arial  # 加入中文字体
axes.unicode_minus : False  # 关闭负号乱码
```

​	3.    清除缓存

```python
import matplotlib
print(matplotlib.get_cachedir())
```

删除这个文件夹里的所有文件，重启 Python 即可永久生效。

**PS：matplotlib可以原生支持内联LaTex公式，只需要`r"$公式$"`**即可

### 绘制多元函数的等值线

1. 基础库

<table><thead><tr><th>库名</th><th>简称</th><th>核心作用</th></tr></thead><tbody><tr><td><code>numpy</code></td><td><code>np</code></td><td>Python 数值计算基础库，用于生成坐标网格、数值梯度计算、数组批量运算</td></tr><tr><td><code>matplotlib.pyplot</code></td><td><code>plt</code></td><td>主流可视化库，用于绘制等势线 / 等势面、梯度矢量场</td></tr><tr><td><code>sympy</code></td><td><code>sp</code></td><td>符号计算库，用于解析求导，得到精确的梯度表达式（无数值误差）</td></tr><tr><td><code>mpl_toolkits.mplot3d.Axes3D</code></td><td>-</td><td>matplotlib 的 3D 绘图扩展，用于创建 3D 坐标轴、绘制三维等势面和梯度场</td></tr></tbody></table>

2. 生成网格网络（求集合直积）

这里用了一个比较神笔的方式表达直积，我不知道是不是只有这一种方法，不过这种方法感觉确实可以实现直积的效果

`X, Y = np.meshgrid(x, y)`生成一个二维的坐标网格

每个X和Y的形式是一个二维的矩阵，X满足`X`的每一行都是`x`的复制，`Y`的每一列都是`y`的复制。

即生成的二维矩阵满足只有一个自由度，与另一个方向无关

```python
# 1. 生成x、y轴的一维采样点：范围-2到2，均匀采样100个点
x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)

# 2. 生成二维坐标网格
X, Y = np.meshgrid(x, y)
```

3. 定义二元函数（纯函数）

利用`ndarray`的广播运算和纯函数的性质来定义一个二元纯函数

```python
# 定义二维标量势函数，支持numpy数组批量运算
def potential(x, y):
    return x ** 2 + y ** 2
    # 可替换为其他函数
```

**利用广播计算 + 纯函数的机制可以使用这种直积的生成方式来生成一个二元函数**

最后得到的是经过广播计算后的z

4. 求梯度

这里的梯度是数值梯度，不是符号梯度

```python
# 计算梯度：返回值顺序为 对y的偏导、对x的偏导
dy, dx = np.gradient(Z, y, x)
# 最终梯度矢量为 (dx, dy) = (∂Z/∂x, ∂Z/∂y)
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

### 对点散图进行线性回归

线性回归其实也属于机器学习的回归任务

1.  准备数据：特征矩阵 `X` + 目标向量 `y`

   线性回归需要 **“特征”**和**“目标”** 两部分数据：

   - **`X`（特征矩阵）**：二维数组，形状为 `(样本数, 特征数)`，每行是一个样本，每列是一个特征。
   - **`y`（目标向量）**：一维数组，形状为 `(样本数,)`，对应每个样本的真实结果。

```python
import numpy as np

# X：4个样本，每个样本2个特征（x_0, x_1）
X = np.array([[1, 1], [1, 2], [2, 2], [2, 3]])

# y：根据公式 y = 1*x_0 + 2*x_1 + 3 生成的真实值
y = np.dot(X, np.array([1, 2])) + 3
```

- 这里我们定义样本和特征
- 注意样本一定要是二维的numpy数组

2. 创建线性拟合器对象

```python
from sklearn.linear_model import LinearRegression

# 创建线性回归模型（默认配置即可）
reg = LinearRegression()
```

- 这里线性拟合器是用了OOP + 状态机的建模方式

3. 训练模型：用 `fit()` 学习数据规律

```python
reg = reg.fit(X, y)
```

4. 调用 `reg.score(X, y)`，返回的是 **R2 分数**（决定系数）：

```python
r2_score = reg.score(X, y)
print(r2_score)  # 你的代码中会输出 1.0（完美拟合）
```

5. 查看拟合参数

```python
# 系数：对应 x_0 和 x_1 的权重（即公式中的 1 和 2）
print("系数:", reg.coef_)  # 输出: [1. 2.]

# 截距：公式中的常数项（即 3）
print("截距:", reg.intercept_)  # 输出: 3.0
```

6. 预测新的数值

```python
# 预测新样本 [3, 5] 的 y 值
X_new = np.array([[3, 5]])
y_pred = reg.predict(X_new)
print("预测值:", y_pred)  # 输出: [16.]（计算：1*3 + 2*5 + 3 = 16）
```

### 改变数组的维度并级联

- 可以使用`data[:,np.newaxis]`更改数组维度
  - 对数组进行重新访问可以实现数组维度的更改
  - 我们可以在访问数组的使用使用newaxis对象
- 可以使用`np.concatenate`进行轴向的级联，按照从0到高从外到内

```python
result = np.concatenate((data, data_mean[:, np.newaxis]), axis=1)
```

## ndarray

NumPy 的 `ndarray`（N-dimensional array object）是整个库的核心数据结构，用于存储同类型的多维数组

### 属性

#### 维度与形状

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>shape</code></td><td>元组，表示数组的维度（如 <code>(2, 3)</code> 表示 2 行 3 列）。</td></tr><tr><td><code>ndim</code></td><td>整数，数组的维度数（秩），如 <code>2</code> 表示二维数组。</td></tr><tr><td><code>size</code></td><td>整数，数组元素的总个数（等于 <code>shape</code> 各元素的乘积）。</td></tr><tr><td><code>strides</code></td><td>元组，每个维度的字节步长（内存中连续元素的字节差）。</td></tr></tbody></table>

#### 数据类型

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>dtype</code></td><td><code>numpy.dtype</code> 对象，数组元素的数据类型（如 <code>np.float64</code>、<code>np.int32</code>）。</td></tr><tr><td><code>itemsize</code></td><td>整数，单个元素占用的字节数（如 <code>float64</code> 为 8 字节）。</td></tr><tr><td><code>nbytes</code></td><td>整数，数组占用的总字节数（等于 <code>size * itemsize</code>）。</td></tr></tbody></table>

#### 内存与视图

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>data</code></td><td>缓冲区对象，指向数组数据的内存区域。</td></tr><tr><td><code>base</code></td><td><code>ndarray</code> 或 <code>None</code>，若数组是视图，则指向原数组；否则为 <code>None</code>。</td></tr><tr><td><code>flags</code></td><td>类字典对象，包含数组的内存布局信息（如 <code>C_CONTIGUOUS</code>、<code>OWNDATA</code>）。</td></tr></tbody></table>

#### 复数与转置

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>real</code></td><td><code>ndarray</code>，数组的实部（对复数数组有效）。</td></tr><tr><td><code>imag</code></td><td><code>ndarray</code>，数组的虚部（对复数数组有效）。</td></tr><tr><td><code>T</code></td><td><code>ndarray</code>，数组的转置（等价于 <code>self.transpose()</code>）。</td></tr></tbody></table>

#### 迭代与交互

<table><thead><tr><th>属性</th><th>描述</th></tr></thead><tbody><tr><td><code>flat</code></td><td><code>numpy.flatiter</code>，数组的一维迭代器（可遍历所有元素）。</td></tr><tr><td><code>ctypes</code></td><td>ctypes 对象，用于与 ctypes 库交互（访问数组的 C 接口）。</td></tr></tbody></table>

### 核心成员方法

#### 形状与维度方法

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>reshape(shape, order='C')</code></td><td>返回新形状的数组（不改变原数组，需保证元素总数不变）。</td></tr><tr><td><code>resize(new_shape, refcheck=True)</code></td><td><strong>原地修改</strong>数组形状（若新形状更大，会重复填充；更小则截断）。</td></tr><tr><td><code>flatten(order='C')</code></td><td>返回一维<strong>副本</strong>（<code>order='C'</code> 按行，<code>'F'</code> 按列）。</td></tr><tr><td><code>ravel(order='C')</code></td><td>返回一维<strong>视图</strong>（可能复制，优先返回视图）。</td></tr><tr><td><code>squeeze(axis=None)</code></td><td>移除长度为 1 的维度（如 <code>(2,1,3)</code> → <code>(2,3)</code>）。</td></tr><tr><td><code>swapaxes(axis1, axis2)</code></td><td>交换两个维度（如 <code>(2,3)</code> → <code>(3,2)</code>）。</td></tr><tr><td><code>transpose(*axes)</code></td><td>转置数组，可指定轴顺序（无参数时为矩阵转置）。</td></tr><tr><td><code>moveaxis(source, destination)</code></td><td>将轴从 <code>source</code> 移动到 <code>destination</code>（NumPy 1.11+）。</td></tr></tbody></table>

#### 元素访问与修改

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>item(*args)</code></td><td>获取单个元素（如 <code>arr.item(0,1)</code>，比索引更高效）。</td></tr><tr><td><code>take(indices, axis=None, ...)</code></td><td>沿指定轴取元素（<code>indices</code> 为索引数组）。</td></tr><tr><td><code>put(indices, values, ...)</code></td><td>沿指定轴设置元素（<code>indices</code> 为索引数组，<code>values</code> 为对应值）。</td></tr><tr><td><code>fill(value)</code></td><td><strong>原地</strong>用指定值填充整个数组。</td></tr><tr><td><code>repeat(repeats, axis=None)</code></td><td>重复元素（<code>repeats</code> 为重复次数，可沿轴）。</td></tr><tr><td><code>choose(choices, out=None, ...)</code></td><td>根据索引数组从 <code>choices</code> 中选择元素。</td></tr></tbody></table>

#### 数学与统计运算

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><strong>聚合统计</strong></td><td></td></tr><tr><td><code>sum(axis=None, ...)</code></td><td>沿轴求和。</td></tr><tr><td><code>mean(axis=None, ...)</code></td><td>沿轴求均值。</td></tr><tr><td><code>std(axis=None, ddof=0, ...)</code></td><td>标准差（<code>ddof=0</code> 为总体，<code>ddof=1</code> 为样本）。</td></tr><tr><td><code>var(axis=None, ddof=0, ...)</code></td><td>方差。</td></tr><tr><td><code>min(axis=None, ...)</code> / <code>max(...)</code></td><td>最小值 / 最大值。</td></tr><tr><td><code>argmin(axis=None, ...)</code> / <code>argmax(...)</code></td><td>最小值 / 最大值的索引。</td></tr><tr><td><code>ptp(axis=None, ...)</code></td><td>峰峰值（<code>max - min</code>）。</td></tr><tr><td><code>median(axis=None, ...)</code></td><td>中位数。</td></tr><tr><td><code>percentile(q, axis=None, ...)</code></td><td>q 百分位数（q 为 0-100）。</td></tr><tr><td><code>quantile(q, axis=None, ...)</code></td><td>q 分位数（q 为 0-1，NumPy 1.15+）。</td></tr><tr><td><strong>累积与差分</strong></td><td></td></tr><tr><td><code>cumsum(axis=None, ...)</code></td><td>累积和。</td></tr><tr><td><code>cumprod(axis=None, ...)</code></td><td>累积积。</td></tr><tr><td><code>diff(n=1, axis=-1, ...)</code></td><td>n 阶差分（后减前）。</td></tr><tr><td><code>gradient(edge_order=1)</code></td><td>计算梯度（多维数组返回各维度梯度）。</td></tr><tr><td><strong>线性代数</strong></td><td></td></tr><tr><td><code>dot(b, out=None)</code></td><td>点积（1D 为内积，2D 为矩阵乘法）。</td></tr><tr><td><code>vdot(b)</code></td><td>向量点积（处理复数时共轭）。</td></tr><tr><td><code>inner(b)</code></td><td>内积（最后一维对齐）。</td></tr><tr><td><code>outer(b, out=None)</code></td><td>外积（<code>a[:, None] * b[None, :]</code>）。</td></tr><tr><td><code>matmul(b, out=None)</code></td><td>矩阵乘法（<code>@</code> 运算符，支持广播）。</td></tr><tr><td><code>tensordot(b, axes=2)</code></td><td>张量点积（沿指定轴求和）。</td></tr><tr><td><code>cross(b, ...)</code></td><td>叉积（3D 向量）。</td></tr><tr><td><code>trace(offset=0, ...)</code></td><td>迹（对角线元素和）。</td></tr></tbody></table>

#### 排序与搜索

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>sort(axis=-1, kind=None, ...)</code></td><td><strong>原地</strong>排序（<code>kind='quicksort'</code>/<code>'mergesort'</code>/<code>'heapsort'</code>）。</td></tr><tr><td><code>argsort(axis=-1, kind=None, ...)</code></td><td>返回排序后的索引数组。</td></tr><tr><td><code>argpartition(kth, axis=-1, ...)</code></td><td>返回分区索引（第 k 小元素在正确位置）。</td></tr><tr><td><code>partition(kth, axis=-1, ...)</code></td><td><strong>原地</strong>分区（第 k 小元素在正确位置，左右分别更小 / 更大）。</td></tr><tr><td><code>searchsorted(v, side='left', ...)</code></td><td>在有序数组中找 <code>v</code> 的插入位置。</td></tr><tr><td><code>nonzero()</code></td><td>返回非零元素的索引（元组，每个维度一个数组）。</td></tr><tr><td><code>compress(condition, axis=None, ...)</code></td><td>根据 <code>condition</code>（布尔数组）筛选元素。</td></tr></tbody></table>

#### 类型转换与复制

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>astype(dtype, ...)</code></td><td>转换数据类型（返回新数组，如 <code>arr.astype(np.float32)</code>）。</td></tr><tr><td><code>view(dtype=None, type=None)</code></td><td>创建视图（不复制数据，改变 dtype 或子类）。</td></tr><tr><td><code>copy(order='C')</code></td><td>创建副本（深拷贝，与原数组无关）。</td></tr><tr><td><code>tolist()</code></td><td>转换为 Python 列表（递归转换，如 2D 数组 → 列表的列表）。</td></tr><tr><td><code>tofile(fid, sep="", format="%s")</code></td><td>写入文件（二进制或文本，<code>sep</code> 为空则二进制）。</td></tr><tr><td><code>tobytes(order='C')</code></td><td>转换为字节串（<code>tostring</code> 已弃用，用 <code>tobytes</code>）。</td></tr></tbody></table>

#### 逻辑与比较

<table><thead><tr><th>方法</th><th>描述</th><th></th></tr></thead><tbody><tr><td><code>all(axis=None, ...)</code></td><td>所有元素为 <code>True</code> 则返回 <code>True</code>。</td><td></td></tr><tr><td><code>any(axis=None, ...)</code></td><td>任一元素为 <code>True</code> 则返回 <code>True</code>。</td><td></td></tr><tr><td><strong>比较运算符</strong>（返回布尔数组）</td><td><code>&lt;</code>、<code>&lt;=</code>、<code>==</code>、<code>!=</code>、<code>&gt;=</code>、<code>&gt;</code>（对应 <code>__lt__</code>、<code>__le__</code> 等）。</td><td></td></tr><tr><td><strong>位运算符</strong>（返回数组）</td><td><code>&amp;</code>（按位与）、`</td><td><code>（按位或）、</code>^<code>（按位异或）、</code>~`（按位取反）。</td></tr></tbody></table>

#### 其他实用方法

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>conj()</code> / <code>conjugate()</code></td><td>返回复数的共轭数组。</td></tr><tr><td><code>round(decimals=0, out=None)</code></td><td>四舍五入到指定小数位。</td></tr><tr><td><code>clip(min=None, max=None, out=None)</code></td><td>将元素限制在 <code>[min, max]</code> 区间。</td></tr><tr><td><code>byteswap(inplace=False)</code></td><td>交换字节序（如大端→小端，<code>inplace=True</code> 则原地修改）。</td></tr><tr><td><code>newbyteorder(new_order='S')</code></td><td>改变字节序（返回新数组，<code>'S'</code> 交换，<code>'&lt;'</code> 小端，<code>'&gt;'</code> 大端）。</td></tr><tr><td><code>dump(file)</code></td><td>将数组 pickle 到文件。</td></tr><tr><td><code>dumps()</code></td><td>返回数组的 pickle 字节串。</td></tr><tr><td><code>getfield(dtype, offset=0)</code></td><td>获取结构化数组的字段（<code>offset</code> 为字节偏移）。</td></tr><tr><td><code>setfield(val, dtype, offset=0)</code></td><td>设置结构化数组的字段。</td></tr></tbody></table>

#### 运算符重载

<table><thead><tr><th>方法</th><th>描述</th></tr></thead><tbody><tr><td><code>__getitem__(key)</code></td><td>索引访问（如 <code>arr[0]</code>、<code>arr[:, 1]</code>）。</td></tr><tr><td><code>__setitem__(key, value)</code></td><td>索引赋值（如 <code>arr[0] = 1</code>）。</td></tr><tr><td><code>__len__()</code></td><td>长度（<code>len(arr)</code>，返回第一维大小）。</td></tr><tr><td><code>__iter__()</code></td><td>迭代器（可遍历第一维元素）。</td></tr><tr><td><code>__add__</code>、<code>__sub__</code>、<code>__mul__</code>、<code>__truediv__</code></td><td>算术运算符（<code>+</code>、<code>-</code>、<code>*</code>、<code>/</code>，元素级运算）。</td></tr><tr><td><code>__radd__</code> 等</td><td>反向算术运算符（如 <code>1 + arr</code>）。</td></tr></tbody></table>

### `.npz`Numpy数组压缩格式

`.npz` 是 Python 数值计算库 NumPy 专属的**多数组归档文件格式**，全称 NumPy Zipped Archive，是科学计算、机器学习领域最常用的数组持久化格式之一。

#### 核心本质与结构
它的底层是一个遵循标准ZIP协议的无损归档容器，内部将多个 NumPy 数组（ndarray）分别以独立的 `.npy` 格式封装，每个数组对应一个自定义名称，形成键值对结构。
- `.npy` 是 NumPy 单个数组的二进制存储格式，会完整保留数组的维度(shape)、数据类型(dtype)、字节序等全部元信息，保证跨平台读取时数据和结构100%无损还原。
- `.npz` 相当于把多个关联的 `.npy` 文件打包成一个文件，同时支持可选的压缩，彻底解决了零散数组文件的管理难题。

#### 两种核心存储模式
| 存储模式   | 对应API                 | 核心特点                                                     |
| ---------- | ----------------------- | ------------------------------------------------------------ |
| 未压缩模式 | `np.savez()`            | 无压缩，读写速度最快，文件体积与多个独立.npy总和一致         |
| 压缩模式   | `np.savez_compressed()` | 采用ZIP_DEFLATED算法无损压缩，大幅减小文件体积，适合大数组归档，读写开销略高 |

#### 核心优势
1. **数值完全无损**：二进制原生存储，无CSV、JSON等文本格式的浮点数舍入误差，完美支持双精度浮点数、复数、结构化数组等复杂数据类型。
2. **懒加载机制**：用 `np.load()` 打开时仅读取文件索引，不会一次性加载全部数组到内存，可按需读取指定数组，对GB级大文件极其友好。
3. **字典式便捷访问**：加载后得到字典式的 `NpzFile` 对象，可通过 `.files` 属性查看所有数组名，直接用键名索引对应数组，管理高效。
4. **跨平台兼容**：自动适配不同CPU架构的字节序，在Windows、Linux、macOS等系统间可无障碍读写。

#### 基础读写示例
```python
import numpy as np

# 1. 保存多个数组到npz文件
data = np.array([1, 2, 3, 4, 5])
label = np.array([0, 1, 0, 1, 0])
matrix = np.random.rand(3, 3)

# 关键字参数即为数组对应的键名
np.savez_compressed("my_data.npz", feature=data, label=label, mat=matrix)

# 2. 读取npz文件
with np.load("my_data.npz") as npz_file:
    # 查看所有数组名
    print("包含的数组：", npz_file.files)
    # 读取指定数组
    feature = npz_file["feature"]
    label = npz_file["label"]
```

#### 常见使用场景
- 机器学习/深度学习：数据集（特征+标签）、预处理结果、模型权重、训练中间张量的批量存储与分发；
- 科研与科学计算：数值模拟、实验测量数据、多组分析结果的归档与共享；
- 数据工程：批量数组的打包备份，避免大量零散 `.npy` 文件的管理混乱。

#### 补充说明
1. 普通解压软件可以解开 `.npz` 文件，看到内部的 `.npy` 子文件，但无法直接解析数组的元信息和完整数据，必须通过NumPy或兼容库（SciPy、PyTorch、TensorFlow等）读写；
2. 若文件中包含Python自定义对象，加载时需显式添加 `allow_pickle=True` 参数，同时注意来自不可信来源的pickle文件存在安全风险；
3. 建议使用 `with` 上下文管理器操作文件，自动释放资源，避免文件句柄泄漏。

## matplotlib工具包

### pyplot状态机对象

####  画布与子图管理

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.figure()</code></td><td>创建新画布（Figure 对象）</td><td><code>figsize=(w,h)</code>：画布尺寸（英寸）；<code>dpi</code>：分辨率；<code>facecolor</code>：背景色</td><td><code>plt.figure(figsize=(8,6), dpi=100)</code></td></tr><tr><td><code>plt.subplot(nrows, ncols, index)</code></td><td>在画布上创建单个子图</td><td><code>nrows/ncols</code>：子图网格的行数 / 列数；<code>index</code>：子图位置（从 1 开始）</td><td><code>plt.subplot(2,2,1)</code>（2x2 网格的第 1 个子图）</td></tr><tr><td><code>plt.subplots(nrows, ncols)</code></td><td>批量创建子图网格，返回画布和子图数组</td><td><code>nrows/ncols</code>：子图网格的行数 / 列数；<code>sharex/sharey</code>：是否共享坐标轴</td><td><code>fig, axes = plt.subplots(2,2)</code></td></tr><tr><td><code>plt.gca()</code></td><td>获取当前坐标轴（Axes 对象）</td><td>无</td><td><code>ax = plt.gca()</code></td></tr><tr><td><code>plt.gcf()</code></td><td>获取当前画布（Figure 对象）</td><td>无</td><td><code>fig = plt.gcf()</code></td></tr><tr><td><code>plt.clf()</code></td><td>清空当前画布</td><td>无</td><td><code>plt.clf()</code></td></tr><tr><td><code>plt.close()</code></td><td>关闭画布</td><td>无参数关闭当前画布；<code>'all'</code>关闭所有画布</td><td><code>plt.close('all')</code></td></tr></tbody></table>

这里有两种处理这种绘图系统的范式：

- 一种是状态机式的，通过一些接口调整画布与plt之间的状态
- 一种是OOP式的，通过返回一些画布上的对象用oop的方式交互，管理属性和行为

#### 基础绘图方法（状态机式的）

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.plot(x, y)</code></td><td>绘制折线图 / 曲线图</td><td><code>color</code>：颜色；<code>linestyle</code>：线型；<code>marker</code>：点标记；<code>label</code>：图例标签</td><td><code>plt.plot(x, y, color='blue', linestyle='--', marker='o', label='data')</code></td></tr><tr><td><code>plt.scatter(x, y)</code></td><td>绘制散点图</td><td><code>s</code>：点大小；<code>c</code>：点颜色（可传入数组映射颜色）；<code>cmap</code>：颜色映射；<code>alpha</code>：透明度</td><td><code>plt.scatter(x, y, s=50, c=z, cmap='viridis', alpha=0.7)</code></td></tr><tr><td><code>plt.bar(x, height)</code></td><td>绘制柱状图</td><td><code>width</code>：柱宽度；<code>color</code>：柱颜色；<code>edgecolor</code>：柱边框颜色</td><td><code>plt.bar(x, height, width=0.5, color='green')</code></td></tr><tr><td><code>plt.barh(y, width)</code></td><td>绘制水平柱状图</td><td>同<code>plt.bar</code>，参数对应水平方向</td><td><code>plt.barh(y, width)</code></td></tr><tr><td><code>plt.hist(x, bins)</code></td><td>绘制直方图</td><td><code>bins</code>：分箱数量 / 边界；<code>density</code>：是否归一化；<code>color</code>：颜色</td><td><code>plt.hist(data, bins=20, density=True, color='orange')</code></td></tr><tr><td><code>plt.pie(x, labels)</code></td><td>绘制饼图</td><td><code>labels</code>：扇区标签；<code>autopct</code>：百分比显示格式；<code>colors</code>：扇区颜色</td><td><code>plt.pie(sizes, labels=['A','B','C'], autopct='%1.1f%%')</code></td></tr><tr><td><code>plt.imshow(img)</code></td><td>显示图像</td><td><code>cmap</code>：颜色映射（灰度图用<code>'gray'</code>）；<code>interpolation</code>：插值方式</td><td><code>plt.imshow(image, cmap='gray', interpolation='bilinear')</code></td></tr></tbody></table>

#### 二元函数相关绘图方法（状态机式的）

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.contour(X, Y, Z)</code></td><td>绘制二维等势线</td><td><code>levels</code>：等势线数量 / 指定值；<code>cmap</code>：颜色映射；<code>colors</code>：统一颜色</td><td><code>contour = plt.contour(X,Y,Z, levels=20, cmap='viridis')</code></td></tr><tr><td><code>plt.contourf(X, Y, Z)</code></td><td>绘制填充式等势线（等高面）</td><td>同<code>plt.contour</code></td><td><code>plt.contourf(X,Y,Z, levels=20)</code></td></tr><tr><td><code>plt.clabel(contour)</code></td><td>给等势线添加数值标签</td><td><code>inline</code>：标签是否嵌入线内；<code>fontsize</code>：字体大小</td><td><code>plt.clabel(contour, inline=True, fontsize=8)</code></td></tr><tr><td><code>plt.quiver(X, Y, U, V)</code></td><td>绘制二维矢量场（箭头图）</td><td><code>color</code>：箭头颜色；<code>scale</code>：箭头缩放比例；<code>width</code>：箭头线宽；<code>alpha</code>：透明度</td><td><code>plt.quiver(X,Y,U,V, color='red', scale=50, width=0.005)</code></td></tr></tbody></table>

#### 坐标轴相关方法（状态机式的）

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.xlabel(label)</code></td><td>设置 x 轴标签</td><td><code>fontsize</code>：字体大小；<code>color</code>：字体颜色</td><td><code>plt.xlabel('Time', fontsize=12)</code></td></tr><tr><td><code>plt.ylabel(label)</code></td><td>设置 y 轴标签</td><td>同<code>plt.xlabel</code></td><td><code>plt.ylabel('Amplitude', fontsize=12)</code></td></tr><tr><td><code>plt.xlim(left, right)</code></td><td>设置 x 轴范围</td><td><code>left/right</code>：x 轴最小值 / 最大值</td><td><code>plt.xlim(0, 10)</code></td></tr><tr><td><code>plt.ylim(bottom, top)</code></td><td>设置 y 轴范围</td><td>同<code>plt.xlim</code></td><td><code>plt.ylim(-5, 5)</code></td></tr><tr><td><code>plt.xticks(ticks, labels)</code></td><td>设置 x 轴刻度</td><td><code>ticks</code>：刻度位置；<code>labels</code>：刻度标签</td><td><code>plt.xticks([0,1,2], ['Jan','Feb','Mar'])</code></td></tr><tr><td><code>plt.yticks(ticks, labels)</code></td><td>设置 y 轴刻度</td><td>同<code>plt.xticks</code></td><td><code>plt.yticks([0,1,2])</code></td></tr><tr><td><code>plt.axis('equal')</code></td><td>强制 x/y 轴比例相等</td><td>无</td><td><code>plt.axis('equal')</code></td></tr><tr><td><code>plt.axis('off')</code></td><td>隐藏坐标轴</td><td>无</td><td><code>plt.axis('off')</code></td></tr><tr><td><code>plt.grid()</code></td><td>显示网格</td><td><code>alpha</code>：透明度；<code>linestyle</code>：网格线型；<code>color</code>：网格颜色</td><td><code>plt.grid(alpha=0.3, linestyle='--')</code></td></tr></tbody></table>

#### 标题、图例和彩色条（状态机式的）

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.title(label)</code></td><td>设置图表标题</td><td><code>fontsize</code>：字体大小；<code>loc</code>：标题位置（<code>'center'/'left'/'right'</code>）</td><td><code>plt.title('Result', fontsize=14, loc='center')</code></td></tr><tr><td><code>plt.legend()</code></td><td>显示图例</td><td><code>loc</code>：图例位置（<code>'best'/'upper right'</code>等）；<code>fontsize</code>：字体大小</td><td><code>plt.legend(loc='best', fontsize=10)</code></td></tr><tr><td><code>plt.colorbar(mappable)</code></td><td>添加颜色条</td><td><code>label</code>：颜色条标签；<code>orientation</code>：方向（<code>'vertical'/'horizontal'</code>）</td><td><code>plt.colorbar(contour, label='Value')</code></td></tr></tbody></table>

#### 显示和保存（状态机式的）

<table><thead><tr><th>方法</th><th>核心作用</th><th>关键参数</th><th>示例</th></tr></thead><tbody><tr><td><code>plt.show()</code></td><td>显示图表（弹出窗口）</td><td>无</td><td><code>plt.show()</code></td></tr><tr><td><code>plt.savefig(fname)</code></td><td>保存图表到文件</td><td><code>fname</code>：文件名（支持<code>png/jpg/pdf/svg</code>等）；<code>dpi</code>：分辨率；<code>bbox_inches</code>：裁剪空白（<code>'tight'</code>）</td><td><code>plt.savefig('plot.png', dpi=300, bbox_inches='tight')</code></td></tr></tbody></table>