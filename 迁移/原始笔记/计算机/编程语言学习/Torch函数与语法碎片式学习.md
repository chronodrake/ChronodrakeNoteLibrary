# Torch函数与语法碎片式学习

## Torch基础数据类型：张量Tensor

### Tensor的概念与属性

- 张量分为CPU张量和GPU张量，可以由device属性指定设备
  - GPU张量存在显存上，CPU张量存在内存上
  - GPU张量没有办法转为Numpy数组，需要转到CPU张量才能转到内存上
- 可以用Python原生列表构建张量，也可以用Numpy数组构建张量

- **GPU 加速**：Tensor 可以轻松地在 CPU 和 GPU 之间移动
- **自动微分**：内置自动求导机制，非常适合深度学习

#### Tensor 的核心属性
每个 Tensor 都有三个关键属性：

```python
import torch

# 创建一个示例张量
x = torch.tensor([[1, 2, 3], [4, 5, 6]], dtype=torch.float32)

print("形状:", x.shape)        # 输出: torch.Size([2, 3])
print("数据类型:", x.dtype)    # 输出: torch.float32
print("设备:", x.device)        # 输出: cpu
print("维度:", x.ndim)          # 输出: 2
print("元素个数:", x.numel())   # 输出: 6
```

#### 常见的数据类型
PyTorch 支持多种数据类型，常用的有：
- **浮点型**：`torch.float32` (默认), `torch.float64`, `torch.float16`
- **整型**：`torch.int64` (默认), `torch.int32`, `torch.int16`, `torch.int8`
- **布尔型**：`torch.bool`

---

### Tensor 的创建

####  从 Python 列表/元组创建
```python
# 从列表创建
a = torch.tensor([1, 2, 3])
print(a)  # 输出: tensor([1, 2, 3])

# 从嵌套列表创建二维张量
b = torch.tensor([[1, 2, 3], [4, 5, 6]])
print(b)
# 输出:
# tensor([[1, 2, 3],
#         [4, 5, 6]])

# 指定数据类型
c = torch.tensor([1, 2, 3], dtype=torch.float32)
print(c.dtype)  # 输出: torch.float32

# 指定设备
d = torch.tensor([1, 2, 3], device='cuda' if torch.cuda.is_available() else 'cpu')
print(d.device)  # 输出: cuda:0 (如果有GPU)
```

#### 从 NumPy 数组创建
```python
import numpy as np

np_array = np.array([1, 2, 3])

# 从 NumPy 数组创建（共享内存）
tensor1 = torch.from_numpy(np_array)
print(tensor1)  # 输出: tensor([1, 2, 3])

# 修改 NumPy 数组会影响 Tensor
np_array[0] = 100
print(tensor1)  # 输出: tensor([100, 2, 3])

# 使用 torch.tensor() 创建（不共享内存）
tensor2 = torch.tensor(np_array)
np_array[1] = 200
print(tensor2)  # 输出: tensor([100, 2, 3]) (不受影响)
```

- **如果我们使用torch.from_numpy去构造Tensor对象，将会是浅拷贝！Tensor与Numpy数组共享一片内存**
  - 这样构造的Tensor一定需要再CPU上面
- **如果我们使用构造函数，传入Numpy实参，将会是拷贝构造**
  - 同样只有CPU张量才可to_numpy转为Numpy数组

#### 常用初始化函数

```python
# 创建全 0 张量
zeros = torch.zeros(2, 3)  # 形状 (2, 3)
print(zeros)
# 输出:
# tensor([[0., 0., 0.],
#         [0., 0., 0.]])

# 创建全 1 张量
ones = torch.ones(2, 3)
print(ones)
# 输出:
# tensor([[1., 1., 1.],
#         [1., 1., 1.]])

# 创建指定值的张量
full = torch.full((2, 3), 5.0)  # 形状 (2, 3)，值为 5.0
print(full)
# 输出:
# tensor([[5., 5., 5.],
#         [5., 5., 5.]])

# 创建单位矩阵
eye = torch.eye(3)  # 3x3 单位矩阵
print(eye)
# 输出:
# tensor([[1., 0., 0.],
#         [0., 1., 0.],
#         [0., 0., 1.]])

# 创建序列张量
arange = torch.arange(0, 10, 2)  # 从 0 到 10（不包含），步长 2
print(arange)  # 输出: tensor([0, 2, 4, 6, 8])

# 创建等间距张量
linspace = torch.linspace(0, 1, 5)  # 从 0 到 1，分成 5 个等间距点
print(linspace)  # 输出: tensor([0.0000, 0.2500, 0.5000, 0.7500, 1.0000])
```

- 主要是需要记住单位向量的创建方法

#### 随机张量创建

```python
# 设置随机种子（保证结果可复现）
torch.manual_seed(42)

# 均匀分布 [0, 1)
rand = torch.rand(2, 3)
print(rand)

# 标准正态分布 (均值 0，方差 1)
randn = torch.randn(2, 3)
print(randn)

# 整数随机分布
randint = torch.randint(0, 10, (2, 3))  # 从 0 到 10（不包含）的整数
print(randint)

# 正态分布 (自定义均值和标准差)
normal = torch.normal(mean=0.0, std=1.0, size=(2, 3))
print(normal)
```

#### 像其他张量一样创建
```python
x = torch.tensor([[1, 2, 3], [4, 5, 6]])

# 创建与 x 形状相同的全 0 张量
zeros_like = torch.zeros_like(x)
print(zeros_like)

# 创建与 x 形状相同的全 1 张量
ones_like = torch.ones_like(x)
print(ones_like)

# 创建与 x 形状相同的随机张量
rand_like = torch.rand_like(x, dtype=torch.float32)  # 可以改变数据类型
print(rand_like)
```

---

### Tensor 的索引与访问

#### 基础索引
```python
x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("原始张量:")
print(x)
# 输出:
# tensor([[1, 2, 3],
#         [4, 5, 6],
#         [7, 8, 9]])

# 索引单个元素
print("\n单个元素索引:")
print(x[0, 0])  # 第 0 行第 0 列，输出: tensor(1)
print(x[1, 2])  # 第 1 行第 2 列，输出: tensor(6)

# 索引整行
print("\n整行索引:")
print(x[0])     # 第 0 行，输出: tensor([1, 2, 3])
print(x[-1])    # 最后一行，输出: tensor([7, 8, 9])

# 索引整列
print("\n整列索引:")
print(x[:, 0])  # 第 0 列，输出: tensor([1, 4, 7])
print(x[:, -1]) # 最后一列，输出: tensor([3, 6, 9])
```

#### 切片索引
```python
x = torch.tensor([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print("原始张量:")
print(x)

# 切片语法: start:end:step (不包含 end)
print("\n切片示例:")
print(x[0:2, 1:3])  # 第 0-1 行，第 1-2 列
# 输出:
# tensor([[2, 3],
#         [6, 7]])

# 省略 start 表示从开头开始
print(x[:2, 2:])    # 前 2 行，从第 2 列开始到最后
# 输出:
# tensor([[3, 4],
#         [7, 8]])

# 使用步长
print(x[::2, ::2])  # 每隔 2 行和 2 列取一个
# 输出:
# tensor([[ 1,  3],
#         [ 9, 11]])
```

- Python的实现了可迭代接口的对象都可以使用切片访问，切片的语法都类似，Tensor可以在某个维度切片
- 因为Tensor可能有很多个维度，一个一个逗号下去有点麻烦，所以可以使用`...`来表示全选前面的
- 

#### 高级索引

```python
x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]])
print("原始张量:")
print(x)

# 使用列表索引
print("\n使用列表索引:")
rows = [0, 2]
cols = [1, 2]
print(x[rows])       # 选择第 0 和第 2 行
print(x[rows, cols]) # 选择 (0,1) 和 (2,2) 位置的元素

# 使用张量索引
print("\n使用张量索引:")
row_indices = torch.tensor([0, 1, 3])
col_indices = torch.tensor([2, 1, 0])
print(x[row_indices, col_indices])  # 输出: tensor([ 3,  5, 10])
```

- 在每个维度上进行列表索引，选中对应的行
- 我们应该注意，**无论是多么高维的张量**
  - 其外层索引一定是一个元组（与其形状相同）
  - 内层索引一定是一个向量or列表，可以使用现成的或者Numpy的切片
- 可以使用省略号对象，代表元组中任意数量的`:`

#### 布尔索引

```python
x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("原始张量:")
print(x)

# 创建布尔掩码
mask = x > 5
print("\n布尔掩码:")
print(mask)
# 输出:
# tensor([[False, False, False],
#         [False, False, True],
#         [True, True, True]])

# 使用布尔掩码索引
print("\n使用布尔掩码索引:")
print(x[mask])  # 输出: tensor([6, 7, 8, 9])

# 组合条件
print("\n组合条件索引:")
print(x[(x > 3) & (x < 8)])  # 输出: tensor([4, 5, 6, 7])
print(x[(x <= 2) | (x >= 8)]) # 输出: tensor([1, 2, 8, 9])
```

- 如同Numpy一样支持用一些filter生成mask对象
- 可以用mask进行索引

#### 使用 gather 函数

```python
# gather 是一种更高级的索引方式
x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("原始张量:")
print(x)

# 沿维度 0 收集
index0 = torch.tensor([[0, 1, 2], [1, 2, 0]])
gathered0 = x.gather(0, index0)
print("\n沿维度 0 收集:")
print(gathered0)

# 沿维度 1 收集
index1 = torch.tensor([[0, 1], [1, 2], [2, 0]])
gathered1 = x.gather(1, index1)
print("\n沿维度 1 收集:")
print(gathered1)
```

#### 修改张量元素
```python
x = torch.tensor([[1, 2, 3], [4, 5, 6]])
print("原始张量:")
print(x)

# 修改单个元素
x[0, 0] = 100
print("\n修改单个元素后:")
print(x)

# 修改整行
x[1] = torch.tensor([400, 500, 600])
print("\n修改整行后:")
print(x)

# 使用切片修改
x[:, 1:] = 999
print("\n使用切片修改后:")
print(x)

# 使用布尔掩码修改
x[x > 500] = 0
print("\n使用布尔掩码修改后:")
print(x)
```

### GPU 张量与梯度存储

#### 设备管理
```python
# 检查 CUDA 是否可用
print("CUDA 可用:", torch.cuda.is_available())
print("GPU 数量:", torch.cuda.device_count())

# 获取当前设备
if torch.cuda.is_available():
    print("当前设备:", torch.cuda.current_device())
    print("设备名称:", torch.cuda.get_device_name(0))

# 设置默认设备
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print("使用设备:", device)
```

#### 在 CPU 和 GPU 之间移动张量
```python
# 创建 CPU 张量
cpu_tensor = torch.tensor([1, 2, 3])
print("CPU 张量设备:", cpu_tensor.device)

# 方法 1: 使用 .to() 方法
gpu_tensor1 = cpu_tensor.to(device)
print("GPU 张量设备 1:", gpu_tensor1.device)

# 方法 2: 使用 .cuda() 方法 (仅当 CUDA 可用时)
if torch.cuda.is_available():
    gpu_tensor2 = cpu_tensor.cuda()
    print("GPU 张量设备 2:", gpu_tensor2.device)
    
    # 移回 CPU
    cpu_tensor2 = gpu_tensor2.cpu()
    print("移回 CPU:", cpu_tensor2.device)

# 创建时直接指定设备
gpu_tensor3 = torch.tensor([1, 2, 3], device=device)
print("直接创建 GPU 张量:", gpu_tensor3.device)
```

- 可以使用这样的方式在CPU与GPU之间传递信息

#### 梯度存储的机制

**梯度存储与设备（CPU/GPU）无关，是张量本身的属性**。

```python
# 创建需要计算梯度的张量
x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
print("张量 x:", x)
print("x.requires_grad:", x.requires_grad)
print("x.grad (初始):", x.grad)  # 初始为 None

# 执行一些计算
y = x * 2 + 1
z = y.sum()
print("\n计算结果 y:", y)
print("计算结果 z:", z)

# 查看计算图
print("y.grad_fn:", y.grad_fn)
print("z.grad_fn:", z.grad_fn)

# 反向传播计算梯度
z.backward()
print("\n反向传播后 x.grad:", x.grad)  # 输出: tensor([2., 2., 2.])
```

#### GPU 张量的梯度计算
```python
if torch.cuda.is_available():
    # 在 GPU 上创建需要梯度的张量
    x_gpu = torch.tensor([1.0, 2.0, 3.0], device='cuda', requires_grad=True)
    print("GPU 张量 x_gpu:", x_gpu)
    print("x_gpu.device:", x_gpu.device)
    
    # 执行计算
    y_gpu = x_gpu ** 2
    z_gpu = y_gpu.sum()
    
    # 反向传播
    z_gpu.backward()
    print("\nGPU 张量梯度 x_gpu.grad:", x_gpu.grad)
    print("梯度设备:", x_gpu.grad.device)  # 梯度也在 GPU 上
```

- 只有标量才可以用`backward`方法进行反向传播（不然会出现维度爆炸的情况）
- 在我们对Tensor进行复合运算的时候，Torch会将所有计算流程存在一个**有向无环图**里面，执行反向传播，这个图被称为计算图
- 而在反向传播的过程中，我们会发现我们还是要面临一个向量对一个向量求导的运算（结果是一个雅可比矩阵），这里还是会遇到**雅可比矩阵的元素数量特别之大**的问题，但是在反向传播的过程中，我们其实关照的是**向量与雅可比矩阵的乘积**（因为在上游部分我们其实是知道其上游部分的梯度向量的）

$$
\bold{\bar x = \bold{\bar y}\cdot \bold J}
$$

- 上游部分再点乘一个雅可比矩阵即是这一层的梯度

- Torch**不计算完整的雅可比矩阵，只计算「雅可比矩阵乘以一个向量」的结果**—— 这就是向量 - 雅可比乘积（VJP）

- Torch的函数都是可以解析的，所以其VJP可以直接程序上进行推导，将其从一个矩阵变成一个函数（输入为上游梯度，输出为当前矩阵的VJP，也就是梯度），存在Tensor的`.grad_fn`，被称为反向传播函数
- 对于具体的张量对象来说，我们都可以把它展开为向量进行求导



#### 为什么 GPU 张量可以存储梯度？

1. **梯度是张量的属性，与设备无关**
   - 梯度存储在张量的 `.grad` 属性中
   - 无论张量在 CPU 还是 GPU 上，只要设置了 `requires_grad=True`，就能存储梯度
   - 梯度张量会与原始张量位于同一设备上

2. **GPU 的作用是加速计算，不是存储梯度**
   - GPU 主要用于加速张量的数值计算（如矩阵乘法、卷积等）
   - 梯度计算（反向传播）也可以在 GPU 上加速
   - 但梯度存储本身是张量的一个内置功能，不依赖于设备

3. **计算图的构建**
   - 当 `requires_grad=True` 时，PyTorch 会构建一个计算图
   - 计算图记录了所有操作，用于反向传播
   - 这个计算图在 CPU 和 GPU 上都可以构建

4. **内存管理**
   - CPU 张量使用系统内存（RAM）
   - GPU 张量使用显存（VRAM）
   - 梯度会与原始张量存储在同类型的内存中

```python
# 演示 CPU 和 GPU 上的梯度计算
def demonstrate_gradients(device):
    print(f"\n在 {device} 上演示:")
    
    # 创建张量
    x = torch.tensor([1.0, 2.0, 3.0], device=device, requires_grad=True)
    print(f"x 设备: {x.device}")
    
    # 前向传播
    y = x ** 2 + 2 * x + 1
    z = y.mean()
    print(f"y 设备: {y.device}")
    print(f"z 设备: {z.device}")
    
    # 反向传播
    z.backward()
    print(f"梯度: {x.grad}")
    print(f"梯度设备: {x.grad.device}")

# CPU 上演示
demonstrate_gradients('cpu')

# GPU 上演示（如果可用）
if torch.cuda.is_available():
    demonstrate_gradients('cuda')
```

#### 控制梯度计算
```python
# 创建需要梯度的张量
x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)
print("x.requires_grad:", x.requires_grad)

# 使用 torch.no_grad() 临时禁用梯度计算
with torch.no_grad():
    y = x * 2
    print("y.requires_grad (在 no_grad 中):", y.requires_grad)

# 使用 .detach() 获取不带梯度的张量
z = x.detach()
print("z.requires_grad:", z.requires_grad)

# 使用 .requires_grad_() 修改梯度状态
x.requires_grad_(False)
print("x.requires_grad (修改后):", x.requires_grad)
```

